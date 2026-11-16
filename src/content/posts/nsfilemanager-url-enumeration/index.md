---
title: "NSFileManager 为什么应该用 URL 的方式遍历"
description: "对比 NSFileManager 的路径和 URL 遍历方式，记录循环中的 AutoreleasePool 对象堆积与本地内存测试。"
date: "2022-03-02"
dateBasis: "published"
category: "性能与稳定性"
tags: ["Foundation", "NSFileManager", "AutoreleasePool", "Instruments"]
permalink: "nsfilemanager-url-enumeration"
author: "ChengzhiHuang"
---

> [!TLDR]
>
> 请使用对应URL的API遍历文件，避免使用一次性返回 `NSArray<NSString *> *` 或 `NSArray<NSURL *> *` 的API；也请避免在主线程进行遍历。
>
> |不推荐使用👎|
> |---|
> |`-[NSFileManager enumeratorAtPath:]`|
> |`-[NSFileManager subpathsAtPath:]`|
> |`-[NSFileManager contentsOfDirectoryAtPath:error:]`|
> |推荐使用👍|
> |`-[NSFileManager enumeratorAtURL:includingPropertiesForKeys:options:errorHandler:]`|

## 前情提要

知识点：子线程中自动释放池的释放时机不确定，需要手动释放。

在上线了 AutoreleasePool 堆积监控后，发现了一例内存堆积，并进行了修复：将循环体中产生 NSFileAttributes、\_\_NSDictionaryI、\_\_NSCFString、NSURL 等对象手动释放。

## 发现堆积现象仍然存在

在修复问题后，计算磁盘占用时的线上崩溃量级确有明显降低，但还不是0，一开始也没有太在意，心想当内存处于非常高的水位时，总是会有一些崩溃出现，也就没有太在意。

同时内测渠道开启的 AutoreleasePool 检测也还能收到零星的上报。但具体堆积的数量已经少了很多。

在定期查看未降级的 Memory Graph 时发现了一个 Case，反复出现 OOM，且都有未降级的 Memory Graph，这个特征就很方便我们进行分析。原因是：单个 Case 很可能无法找到明确问题所在，且部分引用信息可能会丢失。

随意选取了一个 Dump 并进行分析。

可以看到在 `VM: Stack-com.apple.root.default-qos` 中堆积大量 NSPathStore2、NSConcreteData、`__NSCFString`。与我们的 AutoreleasePool 检测结果高度一致，NSConcreteData 的 RefSize 也很高，这就实锤了问题就是由计算磁盘消耗时引起。并且如果解决这个问题，释放出的大量内存就可以不引起用户的 OOM。

RefSize是引用内存的大小。意思就是不仅仅包括 A 对象本身，也包括 A 对象强引用的其他所有对象加起来占用的内存总大小。

同一案例中还有一些计算磁盘大小时的崩溃。

此时内存的占用已经很高，且磁盘的可用空间很小。合理推断，用户本地的文件也比较多，也符合 Memory Graph 抓取到的信息。因此判定这个问题需要重新 review。

## 再次寻找原因

调试技巧：`(lldb) expr (void)_objc_autoreleasePoolPrint()`，可以打印出当前线程对应的 AutoreleasePool 中的所有对象。

```objective-c
// 老实现代码

#pragma mark - Private Method
#pragma mark ⚠️获取当前APP磁盘占用空间，内部采用深度遍历实现，注意不要在主线程调用
- (uint64_t)currentAPPDiskSpaceUsed {
    NSFileManager *fileManager = [NSFileManager defaultManager];
    NSDictionary<NSString *, id> *attributes = [fileManager attributesOfItemAtPath:NSHomeDirectory() error:NULL];
    uint64_t totalSize = [attributes fileSize];

    for (NSString *fileName in [fileManager enumeratorAtPath:NSHomeDirectory()]) {
        @autoreleasepool {
            NSDictionary<NSString *, id> *fileAttributes = [fileManager attributesOfItemAtPath:[NSHomeDirectory() stringByAppendingPathComponent:fileName] error:NULL];
            totalSize += [fileAttributes fileSize];
        }
    }
    // (lldb) expr (void)_objc_autoreleasePoolPrint()
    // 发现 NSDirectoryEnumerator 也会添加很多 String 进 autoreleasepool 中
    // 虽然循环中的已经被释放了，但是 NSDirectoryEnumerator 所产生后的也需要及时释放
    // 不手动释放 NSDirectoryEnumerator 的话，会有大量待释放对象（本次调试记录：36394 releases pending.）
    return totalSize;
}
```

在本地调试后我们发现，通过 `[fileManager enumeratorAtPath:NSHomeDirectory()]` 进行循环时，也会由 `NSDirectoryEnumerator` 产生量级极大的对象被添加进 autoreleasepool 中（App 全新安装后首次启动的记录为 `36394 releases pending.`）。

附上本地调试时打印出的信息节选。

[AutoreleasePool 调试输出节选](./attachments/autorelease-pool-excerpt.txt)

## 修复方案

那也有同学会问了，既然是循环中没有释放，那我在循环完释放不就解决了吗？那我这样修改，在循环的最外面套上 `@autoreleasepool{}` ：

```objective-c
@autoreleasepool {
     for (NSString *fileName in [fileManager enumeratorAtPath:NSHomeDirectory()]) {
        @autoreleasepool {
            NSDictionary<NSString *, id> *fileAttributes = [fileManager attributesOfItemAtPath:[NSHomeDirectory() stringByAppendingPathComponent:fileName] error:NULL];
            totalSize += [fileAttributes fileSize];
        }
    }
}
```

大家可以思考下，这样行不行？

答案是：可以，但不是完全可以。确实这样的话，解决了`子线程中自动释放池的释放时机不确定`的问题，在循环结束后释放了所有中间对象。但这样就够了吗？

即使前后手动通过 `@autoreleasepool` 控制，也仍旧会有一个内存的高峰。这个是由苹果内部控制的，我没有办法在深度遍历时，将之前的目录信息等中间变量及时释放。

因此彻底的修改方案应该是通过深度遍历，手动管理目录，不要用全目录的 NSDirectoryEnumerator，当父目录运行结束后就释放所有中间对象。如果苹果未能提供相关API，我就只能做算法练习手撸一个 DFS 了。

在实现时发现有通过URL遍历的 API，并且苹果注释中也提到了更推荐 URL 遍历，全局搜索了下确实也有很多第三方库使用了`enumeratorAtURL:` 的API。

尝试了之后发现通过URL进行遍历时，竟然几乎没有多余对象生成。那就不用手写一个深度遍历了。

还有两个细节

1. 因为我们只需要计算占用大小，所以可以在 `includingPropertiesForKeys:` 参数中指定只需要 `NSURLFileSizeKey`。

2. `NSDirectoryEnumerationProducesRelativePathURLs`可以在 iOS13 及以上开启，可以进一步减少遍历时产生的内存。

NSDirectoryEnumerationProducesRelativePathURLs causes the NSDirectoryEnumerator to always produce file path URLs relative to the directoryURL. This can reduce the size of each URL object returned during enumeration.

最终的修复代码如下：

```objective-c

- (unsigned long long)newCurrentAPPDiskSpaceUsed {
  NSFileManager *fileManager = [NSFileManager defaultManager];
  NSDictionary<NSFileAttributeKey, id> *attributes = [fileManager attributesOfItemAtPath:NSHomeDirectory() error:NULL];
  unsigned long long totalSize = [attributes fileSize];
  unsigned long long totalFileCount = 0;

  // 在这里打印当前线程的 autoreleasepool 内对象，结果在下方查看
  // (lldb) expr (void)_objc_autoreleasePoolPrint() 1

  NSDirectoryEnumerationOptions options = (NSDirectoryEnumerationOptions)0;
  if (@available (iOS 13, *)) {
    options |= NSDirectoryEnumerationProducesRelativePathURLs;
  }

  // 经实践发现通过 NSURL 去遍历，可以基本将 NSDirectoryEnumerator 遍历时产生的 autorelease 临时变量降为个位数量级
  // 也就是说内存全程平稳，不再有内存高峰，从根本上解决了问题
  @autoreleasepool {
    NSURL *homeDirectoryURL = [NSURL fileURLWithPath:NSHomeDirectory() isDirectory:YES];
    NSDirectoryEnumerator *fileEnumerator = [fileManager enumeratorAtURL:homeDirectoryURL
                         includingPropertiesForKeys:@[NSURLFileSizeKey]
                                   options:(NSDirectoryEnumerationOptions)0
                                errorHandler:NULL];

    for (NSURL *fileURL in fileEnumerator) {
      @autoreleasepool {
        NSNumber *fileSize;
        [fileURL getResourceValue:&fileSize forKey:NSURLFileSizeKey error:NULL];
        totalSize += fileSize.unsignedIntegerValue;
        totalFileCount += 1;
      }
    }
    // // 在这里打印当前线程的 autoreleasepool 内对象，结果在下方查看
    // (lldb) expr (void)_objc_autoreleasePoolPrint() 2
  }
  return totalSize;
}
```

```text
// (lldb) expr (void)_objc_autoreleasePoolPrint() 1

(lldb) expr (void)_objc_autoreleasePoolPrint()
################
AUTORELEASE POOLS for thread [已省略]
14 releases pending.
PAGE (hot) (cold)
################ POOL
__NSCFString
NSPathStore2
__NSDictionaryI
__NSCFString
NSPathStore2
__NSCFString
NSPathStore2
NSFileAttributes
NSURL
__NSArrayI
__NSDictionaryI
################
```

```text
// (lldb) expr (void)_objc_autoreleasePoolPrint() 2


(lldb) expr (void)_objc_autoreleasePoolPrint()
################
AUTORELEASE POOLS for thread [已省略]
18 releases pending.
PAGE (hot) (cold)
################ POOL
__NSCFString
NSPathStore2
__NSDictionaryI
__NSCFString
NSPathStore2
__NSCFString
NSPathStore2
NSFileAttributes
NSURL
__NSArrayI
__NSDictionaryI
################ POOL
__NSCFString
NSPathStore2
################
```

我们发现循环结束后，仅仅是增加了4个对象，完全符合预期，也就不会存在内存峰值了。

我们在苹果官方的文档里可以找到一些[介绍\>\>\>](https://developer.apple.com/documentation/foundation/filemanager)。这里介绍到 NSURL 更适合表示文件地址，因为URL中保留了更多的信息，可以不用像 String 一样每次都重新生成 `NSString、NSPathStore2 、NSConcreteData` 等对象。

![Apple 的 FileManager 文档](./images/figure-08.png)

## 内存趋势验证

2023.07.14 Update：其实是口径统计不同，不同工具对于统计的内存区域略有区别，这个 Case 的话，是 Instrument 的统计更准。

首先我们通过 Memory Graph进行验证，注意原方案的代码是在循环外包了一层AutoReleasePool的，预期是在循环整体结束后看到内存回落。

```objective-c
@autoreleasepool {
     for (NSString *fileName in [fileManager enumeratorAtPath:NSHomeDirectory()]) {
        @autoreleasepool {
            NSDictionary<NSString *, id> *fileAttributes = [fileManager attributesOfItemAtPath:[NSHomeDirectory() stringByAppendingPathComponent:fileName] error:NULL];
            totalSize += [fileAttributes fileSize];
        }
    }
}
```

![原方案本地调试的内存曲线](./images/figure-09.png)

![原方案开始计算前的调试记录](./images/figure-10.png)

![原方案开始计算后的调试记录](./images/figure-11.png)

上方是原方案的具体信息，~~内存其实没有降下来。~~ 第二张是开始计算前，第三张是开始计算后。波峰上涨30MB。

* [x] 内存为啥会涨上去30MB，结束后却没有下降？但一定是跟原本的方案强相关，memory graph已经导出，但没发现问题对象是哪些。

* [x] 这里怀疑内存没有降回去可能跟 zombie 有关，需要关闭zombie再测试一下。经过验证，关闭zombie功能后也依旧不下降，与zombie无关。

无奈之下选择更换工具，通过Instrument查看，对后台到前台的阶段打标记 Mark Generation。Instrument的简单教程：[Instruments Tutorial with Swift: Getting Started](https://www.kodeco.com/16126261-instruments-tutorial-with-swift-getting-started)

![Instruments 记录的路径遍历内存曲线](./images/figure-12.png)

通过Instrument查看（都是Debug包），期间波峰也是30MB，但是是计算结束后也就释放了。因此判断是Memory Graph在debug下判断内存可能有差异。

使用修复后的方案进行测试。

![改用 URL 遍历后的本地内存曲线](./images/figure-13.png)

![Instruments 记录的 URL 遍历内存曲线](./images/figure-14.png)

通过Memory Graph与Instrument查看都十分平稳，未出现波峰。

## 收益评估

上面的 Case 模拟的是 App 全新安装后的场景，本地缓存几乎为零的情况下，就会有30MB的一个波峰，如果本地剪辑的视频片段或者缓存视频很多，确实是可能出现非常大的峰值。上了这个优化之后预期降低内存峰值30MB+。

## 结论

1. 这个问题历史也修过一次，当时仅把循环体中产生的临时变量及时释放了，但忽略了通过 String 遍历时 NSDirectoryEnumerator 本身也会有大量对象产生，且随着循环的次数增多，无法及时释放。通过 URL 进行遍历则没有这种问题。

2. NSFileManager 推荐使用 NSURL 的遍历方式，禁止 NSString 的方式以避免大内存。

3. Memory Graph的行为不一致的原因还待查。当Memory Graph不置信时可以通过 Instrument 中的工具校验。
