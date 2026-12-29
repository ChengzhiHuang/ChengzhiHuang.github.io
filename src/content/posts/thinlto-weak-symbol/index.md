---
title: "一次 ThinLTO 暴露出的 Weak Symbol 选择错误"
description: "源码开启 ThinLTO 后，崩溃恢复回调为何退化为 SDK 兜底实现？从 LinkMap、反汇编到 ld64 符号冲突决议与最小复现。"
date: "2026-12-10"
dateBasis: "modified"
category: "编译与链接"
tags: ["ThinLTO", "ld64", "Weak Symbol", "Clang"]
permalink: "thinlto-weak-symbol"
author: "ChengzhiHuang"
---

> [!TLDR]
>
> 1. 宿主工程在源码开启 ThinLTO 后，崩溃恢复回调退化为 SDK 兜底实现。根因是 SDK 在头文件声明误加 `weak`，经 Clang 传染令业务覆盖也变成弱符号；在 ThinLTO 与二进制混编时，触发 `ld64` “双 weak 下 Mach-O 优于 bitcode” 规则导致业务实现被丢弃。
> 2. 详细的排查过程，`weak` 的最佳实践。
> 3. 希望大家阅读后对于大型工程的复杂性有更深的了解，对不能 AB 的改动要有足够的敬畏。

在近期一次大版本迭代中，宿主工程随着 Xcode 27.0 的适配，为了包大小优化以及后续更深入的跨模块编译优化推进，进行了不少 Build System 层面的变更，例如对于参与源码编译的 CU（Compile Unit）开启了 ThinLTO（`-flto=thin`），以及对所有 OC 的源码（除极个别白名单库）开启了 Oz（`-Oz`，原来为 `-Os`），同时我们还切换了 `clang` 和 `clang++` 到内部维护的对应编译器版本（由于本身 Xcode 升级也会切换对应 Compiler 版本，因此其实风险并未显著增加）。由于我们深知对于这种体（屎）量（山）的大型工程，任意的改动都可能出现 miscompile 或者奇妙的巧合破坏，最终导致线上出现无法止损的事故。

![技术示意图 figure-01](./images/figure-01.png)

因此对于这种不能 AB 的改动，我们都选择跟随有全量业务回归的大版本，这次选择的就是跟随 Xcode 27.0 的适配。~~感谢所有还在手工测试的 QA 爸爸们，我先给各位跪下了。~~

伴随着后续版本的阶段放量，线上没有出现明确的 miscompile 相关的问题，我一度以为已经安全了。直到一位同事在排查另一个问题时，发现有一个函数中的上报埋点，在对应版本后上报量归零了。经过一系列排除法后，只能怀疑是编译的变更导致了 weak 函数的选择错误导致的。因此问题转到了我这里继续跟进排查。

## 背景

首先这个 weak 函数还有些复杂，涉及到二进制集成与源码编译。`ExceptionGuardKit` 是稳定性团队为线上兜底准备的库，使用二进制集成的方式。而 `AppExceptionRecovery` 是在宿主工程内源码编译的。

`ExceptionGuardKit` 的编译配置始终未改变，`-Os`，未开启 LTO。

```objective-c
// ExceptionGuardKit/.../RecoverCallback/EGKExceptionGuardResultCallback.h
__attribute__((weak)) EGKPostRecoveryActionDecision
EGKDecidePostRecoveryActionByExternalPolicy(EGKCallbackContext *context);
```

```objective-c
// ExceptionGuardKit/.../RecoverCallback/EGKExceptionGuardResultCallback.c
WEAK_FUNC EGKPostRecoveryActionDecision
EGKDecidePostRecoveryActionByExternalPolicy(EGKCallbackContext *context) {
    if (context && context->guardType == EGKExceptionRecoveryKindTryCatch) {
        return EGKPostRecoveryActionDecision_ResumeApp;
    }
    return EGKPostRecoveryActionDecision_KillApp;
}
```

`AppExceptionRecovery` 的编译配置从 `-Os` 切换到了 `-Oz`，并且开启了 ThinLTO。

```objective-c
#import <ExceptionGuardKit/EGKExceptionGuardResultCallback.h>

// AppExceptionRecovery/.../AppEPRAfterExceptionRecoveryHandler.m
EGKPostRecoveryActionDecision
EGKDecidePostRecoveryActionByExternalPolicy(EGKCallbackContext *context) {
    // 完整的业务恢复决策、监控上报与观测逻辑...
}
```

原本按照设计，应该是由 `ExceptionGuardKit` 提供默认实现，而 `AppExceptionRecovery` 中进行业务定制的逻辑（上报埋点等）。原始逻辑是正常触发上报的（下文称为开启前的 v1 版本），而切换 Compile Flag 后（下文称为开启后的 v2 版本），就未能触发上报，排除上报逻辑的改动后，只能怀疑 weak 函数的决策有变化。

总结一下，两个版本的关键环境差异如下：

<table>
  <thead>
    <tr>
      <th scope="col">对比维度</th>
      <th scope="col">v1（开启前基线版本）</th>
      <th scope="col">v2（开启 ThinLTO 版本）</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>源码库编译模式</td>
      <td>原生 Mach-O，<code>-Os</code></td>
      <td>开启 ThinLTO + <code>-Oz</code></td>
    </tr>
    <tr>
      <td><code>ExceptionGuardKit</code></td>
      <td>预编译二进制 <code>.a</code>（<code>0.x</code>，非 ThinLTO）</td>
      <td>预编译二进制 <code>.a</code>（<code>0.x+1</code>，非 ThinLTO）</td>
    </tr>
    <tr>
      <td>Xcode 工具链</td>
      <td>Xcode 26.0（Xcode Clang / 定制 Swift 6.2 工具链）</td>
      <td>Xcode 27.0（定制 Clang / Swift 6.4 工具链）</td>
    </tr>
    <tr>
      <td>链接器 / 链接 Flag</td>
      <td colspan="2">基于开源 <code>ld64</code> 维护的链接器，未变更</td>
    </tr>
  </tbody>
</table>

> 之所以对比的两个线上基线并非紧邻小版本，是因为中间两个小版本跳板未发版……跳板也会造成排查难度增大，但是无可奈何。

---

## 确定决策结果

### Linkmap 对比

首先，我们先从构建产物的 Linkmap 中看是否真的是 weak 函数决策错误。同时我们还可以注意到，`.o` 的顺序也是没有发生改变的，总是 `AppExceptionRecovery`（源码编译）的单元在 `libExceptionGuardKit.a`（二进制集成）的单元前。

v1（正常：业务实现胜出，SDK 兜底被 dead-strip）：

```text
# Object files:
[120] build-out/ios_arm64-opt/libs/AppExceptionRecovery/libAppExceptionRecovery.a(AppEPRAfterExceptionRecoveryHandler.o)
[280] prebuilt/ExceptionGuardKit/ios-arm64/libExceptionGuardKit.a(EGKExceptionGuardResultCallback.o)

# Symbols (LIVE):
0x0100765C  0x00000240  [120] _EGKDecidePostRecoveryActionByExternalPolicy
0x0100789C  0x00000008  [120] ___EGKDecidePostRecoveryActionByExternalPolicy_block_invoke
0x010078A4  0x00000018  [120] ___EGKDecidePostRecoveryActionByExternalPolicy_block_invoke_2
0x0150C550  0x00000004  [  0] _EGKDecidePostRecoveryActionByExternalPolicy.island.2
0x019042B0  0x00000004  [  0] _EGKDecidePostRecoveryActionByExternalPolicy.island.3

# Dead Stripped Symbols:
<<dead>>    0x00000020  [280] _EGKDecidePostRecoveryActionByExternalPolicy
```

v2（异常：SDK 兜底胜出，业务实现被 dead-strip）：

```text
# Object files:
[125] build-out/ios_arm64-opt/libs/AppExceptionRecovery/libAppExceptionRecovery.a(AppEPRAfterExceptionRecoveryHandler.o)
[285] prebuilt/ExceptionGuardKit/ios-arm64/libExceptionGuardKit.a(EGKExceptionGuardResultCallback.o)

# Symbols (LIVE):
0x010045CC  0x00000020  [285] _EGKDecidePostRecoveryActionByExternalPolicy

# Dead Stripped Symbols:
<<dead>>    0x00000114  [125] _EGKDecidePostRecoveryActionByExternalPolicy
<<dead>>    0x00000008  [125] ___EGKDecidePostRecoveryActionByExternalPolicy_block_invoke
```

结论一目了然：

- v1：存活的是 `[120]` `AppEPRAfterExceptionRecoveryHandler.o` 的业务实现（`0x240` 字节，附带 2 个 block 与 branch islands），`[280]` `ExceptionGuardKit` 的 `0x20` 字节兜底 stub 进入 `<<dead>>`。
- v2：存活的是 `[285]` `ExceptionGuardKit` 的 `0x20` 字节兜底 stub，而 `[125]` `AppEPRAfterExceptionRecoveryHandler.o` 的业务实现（`-Oz` 下编译为 `0x114` 字节）及其 block 全部变成 `<<dead>>` 被剥离。

### 汇编对比

在通过 dSYM 获得函数地址后，对对应地址进行解析，并借助 AI 辅助生成注释后可以看到：

v1（有 island 等调用）：

```asm
; _EGKDecidePostRecoveryActionCallback_internal @ 0x02188418
2188428: bl 0x02190dd0          ; EGKNotifyRecoveryStateAfterProcessingStart()
218842c: mov x0, x19
2188430: bl 0x019042b0          ; -> _EGKDecidePostRecoveryActionByExternalPolicy.island.3 -> 0x0100765c
...

; _EGKDecidePostRecoveryActionByExternalPolicy @ 0x0100765c (size 0x240, 业务实现)
100765c: sub sp, sp, #0xb0      ; 完整栈帧 + 读取恢复状态回调 + 调用 OC afterRecoveryHandler:...
1007660: stp d9, d8, [sp, #0x60]
1007664: stp x24, x23, [sp, #0x70]
...
```

v2（完全对应兜底实现）：

```asm
; _EGKDecidePostRecoveryActionByExternalPolicy @ 0x010045cc (size 0x20, SDK 兜底 stub!)
10045cc: cbz  x0, 0x10045e4     ; if (!context) goto return_kill
10045d0: ldr  x8, [x0]          ; x8 = context->guardType
10045d4: cmp  x8, #0x1          ; guardType == EGKExceptionRecoveryKindTryCatch (1)?
10045d8: b.ne 0x10045e4         ; if != 1 goto return_kill
10045dc: mov  w0, #0x3          ; return EGKPostRecoveryActionDecision_ResumeApp (3)
10045e0: ret
10045e4: mov  w0, #0x1          ; return EGKPostRecoveryActionDecision_KillApp (1)
10045e8: ret

; _EGKDecidePostRecoveryActionCallback_internal @ 0x010045ec (紧挨在兜底 stub 后面)
10045fc: bl   0x100cf90         ; EGKNotifyRecoveryStateAfterProcessingStart()
1004600: mov  x0, x19
1004604: bl   0x10045cc         ; 直接跳进上面 32 字节的 SDK 兜底 stub
```

进一步验证了结果：v2 线上二进制中，业务自定义恢复策略逻辑根本没有被链接进来，非 TryCatch 异常一律直接返回 `KillApp`。

### 排除干扰项

那是否有别的因素可能干扰了 weak 函数的选择呢？

1. 业务代码变更（排除）：对比 v1 与 v2 发布分支的 `git diff` 显示 `AppEPRAfterExceptionRecoveryHandler.m` 零改动；`ExceptionGuardKit` 从 `0.x` 升到 `0.x+1` 在 `RecoverCallback/` 目录下同样零改动。
2. `-Oz` 优化等级（排除）：实测 arm64 下 `-Os` 与 `-Oz` 均生成 `.p2align 2` 与 `.weak_definition`，`-Oz` 只改变了被丢弃业务函数的代码体积（`0x240` → `0x114`），不改变任何符号合并权重。
3. Xcode 26.0 → Xcode 27.0 升级（排除）：下文将看到，Clang 的声明属性传播与 `ld64` 的 Mach-O/LTO 合并优先级均为沿用十余年的既有规则。

通过黑盒测试，我们重新触发了关闭 `AppEPRAfterExceptionRecoveryHandler.m` 对应组件库的整体 ThinLTO 后，构建产物的 weak 函数决策恢复正常。因此其实触发错误结果的就是 ThinLTO 的改动。

---

## 根因确定

### 两个 weak 符号

其实第一眼我也十分困惑，理论上 ThinLTO 也不应该影响 weak 的决策（如果有，那也应该早就炸了），业务上写法看起来也符合一般对 weak 函数的使用……真的吗？

我们再来看下定义与业务的 import：

```objective-c
// ExceptionGuardKit/.../RecoverCallback/EGKExceptionGuardResultCallback.h
__attribute__((weak)) EGKPostRecoveryActionDecision
EGKDecidePostRecoveryActionByExternalPolicy(EGKCallbackContext *context);
```

对于 `EGKDecidePostRecoveryActionByExternalPolicy` 的 `__attribute__((weak))` 声明在了 `.h` 中，并将传递到所有 import 了这个头文件的 CU 中，因此对应同学以为自己在 `AppEPRAfterExceptionRecoveryHandler.m` 构造了一个 strong symbol，寄希望于这个 strong 符号去对 `ExceptionGuardKit` 提供的 weak symbol 进行覆盖，但实际只生成了另一个 weak symbol。

```objective-c
#import <ExceptionGuardKit/EGKExceptionGuardResultCallback.h>

// AppExceptionRecovery/.../AppEPRAfterExceptionRecoveryHandler.m
EGKPostRecoveryActionDecision
EGKDecidePostRecoveryActionByExternalPolicy(EGKCallbackContext *context) {
    // 完整的业务恢复决策、监控上报与观测逻辑...
}
```

结果就是：业务本想构造 strong symbol（`AppExceptionRecovery`）vs weak symbol（`ExceptionGuardKit`），实际上编译器产出的却是两个 weak symbol（`weak` vs `weak`）！

在 Linker 的视角，当获得了完全相同的两个符号，选择哪个应该是完全随机的，但为什么结果又是非常稳定的必现呢？即开 ThinLTO 前，从结果上看从未选错实现。

因此猜测 `ld64` 可能还有别的设计，导致了选择变成 100% 可复现。这时候我们想起了曾经排查过的另一个问题：[static initializer 的隐式依赖问题](/posts/static-initializer/)，也是在 `.o` 的输入顺序没有改动的情况下，出现了行为的异常变更。因此接下来我们在 `ld64` 中进行探索。

### Linker（`ld64`）决策现场

#### ThinLTO bitcode 中的 weak 符号如何进入 `ld64`？

当 `AppEPRAfterExceptionRecoveryHandler.m` 以 `-flto=thin` 编译时，由于头文件传染，Clang 生成的 LLVM IR 是 `define weak ...`。在链接阶段，`ld64` 通过 `lto::Parser` 解析 ThinLTO bitcode：

```cpp
// ld64/src/ld/parsers/lto_file.cpp:456-475
ld::Atom::Definition def;
ld::Atom::Combine combine = ld::Atom::combineNever;
switch ( attr & LTO_SYMBOL_DEFINITION_MASK ) {
    case LTO_SYMBOL_DEFINITION_REGULAR:
        def = ld::Atom::definitionRegular;        // 强符号 -> combineNever
        break;
    case LTO_SYMBOL_DEFINITION_WEAK:
        def = ld::Atom::definitionRegular;
        combine = ld::Atom::combineByName;        // 弱符号 -> combineByName
        break;
    ...
}
// 构造 lto::Atom 时，contentType 固定为 ld::Atom::typeLTOtemporary（见 lto_file.cpp:613）
```

因此，进入符号表前两个 atom 的关键属性对比如下：

| 参与决策的 Atom | v1（均非 LTO） | v2（源码开 ThinLTO） |
| --- | --- | --- |
| `AppExceptionRecovery`（先入表，ordinal 更小） | `combineByName`（weak），`typeCode`（非 LTO） | `combineByName`（weak），`typeLTOtemporary`（LTO） |
| `ExceptionGuardKit`（后入表，ordinal 更大） | `combineByName`（weak），`typeCode`（非 LTO） | `combineByName`（weak），`typeCode`（非 LTO） |

入表的顺序简单理解就是 Linkmap 里的 `.o` 的顺序。

#### 符号表同名冲突裁决 `NameCollisionResolution::pickBetweenRegularAtoms()`

当后入表的 atom（`newAtom`，对应 `_atomA`）与已在符号表中的同名 atom（`existingAtom`，对应 `_atomB`）碰撞时，`SymbolTable::addByName` 调用 `NameCollisionResolution::pickBetweenRegularAtoms()`：

```cpp
// ld64/src/ld/SymbolTable.cpp:243-286
void pickBetweenRegularAtoms() {
    if ( _atomA.combine() == ld::Atom::combineByName ) {
        if ( _atomB.combine() == ld::Atom::combineByName ) {
            // <rdar://problem/9183821> always choose mach-o over llvm bit code, otherwise LTO may eliminate the llvm atom
            const bool aIsLTO = (_atomA.contentType() == ld::Atom::typeLTOtemporary);
            const bool bIsLTO = (_atomB.contentType() == ld::Atom::typeLTOtemporary);
            // <rdar://problem/9183821> always choose mach-o over llvm bit code, otherwise LTO may eliminate the llvm atom
            if ( aIsLTO != bIsLTO ) {
                pickAOrB(!aIsLTO);
            }
            else {
                // both weak, prefer non-auto-hide one
                if ( _atomA.autoHide() != _atomB.autoHide() ) {
                    pickAOrB(!_atomA.autoHide());
                }
                else if ( _atomA.autoHide() && _atomB.autoHide() ) {
                    pickGreaterAlignment();
                }
                else {
                    // neither auto-hide, check visibility
                    if ( _atomA.scope() != _atomB.scope() ) {
                        pickAOrB(_atomA.scope() == ld::Atom::scopeGlobal);
                    }
                    else {
                        // both have same visibility, use one with greater alignment
                        pickGreaterAlignment();
                    }
                }
            }
        }
        else {
            pickAtomB(); // B 是强符号，A 是弱符号 -> 无条件选强符号 B
        }
    }
    else {
        if ( _atomB.combine() == ld::Atom::combineByName ) {
            pickAtomA(); // A 是强符号，B 是弱符号 -> 无条件选强符号 A
        }
        ...
    }
}
```

其中 `pickGreaterAlignment()` 定义如下（`SymbolTable.cpp:239-241`）：

```cpp
void pickGreaterAlignment() {
    pickAOrB(_atomA.alignment().trailingZeros() > _atomB.alignment().trailingZeros());
}
```

我们把整个决策树画成流程图：

![技术示意图 figure-02](./images/figure-02.png)

对照流程图，我们来看分别命中了什么条件：

1. 如果业务覆盖方是真正的强符号（`combineNever`）：走 277 / 283 行，绝对胜出，根本不会进入 `<rdar://problem/9183821>` 分支。
2. v1 为什么“看起来正常”：双方都是原生 Mach-O weak（`aIsLTO == bIsLTO == false`），`autoHide` 与 `scope` 一致，最终落到 `pickGreaterAlignment()`。arm64 函数默认 4 字节对齐（`trailingZeros() == 2`），`2 > 2` 为 `false`，于是保留先入表的 `_atomB`（`existingAtom`）。因为链接顺序上 `[120]`（`AppExceptionRecovery`）排在 `[280]`（`ExceptionGuardKit`）之前，v1 只是靠链接顺序掩盖了这颗定时炸弹。
3. v2 为什么必现反转：`[125]`（`AppExceptionRecovery`）是 ThinLTO bitcode（`bIsLTO = true`），`[285]`（`ExceptionGuardKit`）是原生 Mach-O（`aIsLTO = false`）。虽然 `[125]` 依然先入表，但当 `[285]` 到达时，命中 `<rdar://problem/9183821>`：`pickAOrB(!aIsLTO)` → `!false == true` → 强制踢掉 ThinLTO 的弱符号（`markCoalescedAway`），换入原生 Mach-O 的 32 字节兜底 stub。

> **为什么 Apple ld64 要写 `<rdar://problem/9183821>` 这条规则？** 注释已经说得很直白：`always choose mach-o over llvm bit code, otherwise LTO may eliminate the llvm atom`。对于 C++ 模板实例化、`inline` 函数等正常的等价弱符号（`linkonce_odr` / `weak`），如果 `ld64` 选了 LTO bitcode 版本并丢弃了 Mach-O 版本，后续 LLVM LTO 优化阶段可能将该函数内联并彻底消除，导致外部原生 Mach-O 调用方找不到符号实体。因此 `ld64` 在“双 weak 冲突”时优先选择已经落盘的原生 Mach-O 是有意且合理的设计。

---

## 最小 demo 复现

> 说明 1：Xcode 27.1 自带的默认链接器已切换为 `ld-prime`（`ld-27037.1`），并且移除了 `-ld_classic`（传该参数会被直接忽略）。因此本 Demo 通过 `build_ld64.sh` 编译苹果官方开源仓库 [ld64](https://github.com/apple-oss-distributions/ld64/tree/main)（`ld64-957.1`）作为链接器还原复现环境；为方便直接验证，压缩包内的 `build/ld64/ld` 与 `build/obj/` 已附带开源 `ld64` 预编译产物（遵循包内 `APPLE_LICENSE`）。
>
> 说明 2：本章节的 Demo 构建与对比借助 AI 辅助工具完成，我已复核结论置信。

完整可运行的复现工程与预编译 `.o` / `.a` 下载：[weak-thinlto-demo.zip](./attachments/weak-thinlto-demo.zip)

Demo 位于 `weak-thinlto-demo/src/`，仅 6 个极简文件：

- `sdk_policy_bad.h`：模拟 `EGKExceptionGuardResultCallback.h`，错误地在头文件声明加了 `__attribute__((weak))`。

```c
typedef enum { RECOVERY_KIND_TRY_CATCH = 1, RECOVERY_KIND_MACH_CRASH = 2 } RecoveryKind;
typedef enum { ACTION_KILL_APP = 1, ACTION_RESUME_APP = 3 } RecoveryAction;

/* BUG: __attribute__((weak)) 写在了公开头文件声明上 */
__attribute__((weak)) RecoveryAction decide_policy(int kind);
RecoveryAction run_recovery(int kind);
```

- `sdk_policy_good.h`：正确写法，头文件仅普通声明，去掉 `__attribute__((weak))`。

```c
RecoveryAction decide_policy(int kind);
RecoveryAction run_recovery(int kind);
```

- `sdk_callback.c`：模拟预编译二进制库 `ExceptionGuardKit`，`-Os` 非 ThinLTO 编译并打包进 `libsdk.a`。

```c
#include "sdk_policy_good.h"

volatile int g_last_recovery_action = 0;

/* 仅在默认兜底定义处标注 weak：TryCatch 返回 RESUME(3)，Mach Crash 返回 KILL(1) */
__attribute__((weak)) RecoveryAction decide_policy(int kind) {
    if (kind == RECOVERY_KIND_TRY_CATCH) {
        return ACTION_RESUME_APP;
    }
    return ACTION_KILL_APP;
}

RecoveryAction run_recovery(int kind) {
    RecoveryAction action = decide_policy(kind);
    g_last_recovery_action = (int)action;
    return action;
}
```

- `biz_override_bad.c`：模拟 `AppExceptionRecovery`，引入 `sdk_policy_bad.h`，定义处没有写 `weak`，希望强覆盖让 `MACH_CRASH` 返回 `RESUME(3)`。

```c
#include <stdio.h>
#include "sdk_policy_bad.h"

RecoveryAction decide_policy(int kind) {
    printf("[BIZ OVERRIDE] decide_policy(kind=%d) -> custom policy -> RESUME\n", kind);
    if (kind == RECOVERY_KIND_TRY_CATCH || kind == RECOVERY_KIND_MACH_CRASH) {
        return ACTION_RESUME_APP;
    }
    return ACTION_KILL_APP;
}
```

- `biz_override_good.c`：与 `biz_override_bad.c` 完全一致，仅第 2 行改为 `#include "sdk_policy_good.h"`。
- `main.c`：调用 `run_recovery(RECOVERY_KIND_MACH_CRASH)`，打印返回值与最终命中的实现。

### 5 组对照实验与运行结果

使用 `./build.sh && ./analyze.sh` 一键编译运行 5 组 macOS arm64 可执行文件（统一使用开源 `ld64`、`-Wl,-force_load` 模拟静态库全量加载、`-Wl,-dead_strip`、`-Wl,-map`）：

| 实验用例 | 头文件 | 业务库编译模式 | 链接顺序 | 实测运行输出 | 胜出方 |
| --- | --- | --- | --- | --- | --- |
| Case A（复现 v1） | `bad.h`（带 `weak`） | `-Os` 非 ThinLTO | `libbiz` 在前，`libsdk` 在后 | `returned 3 (RESUME_APP -> Biz Override WON)` | 业务实现（靠顺序侥幸命中） |
| Case A'（v1 逆序） | `bad.h`（带 `weak`） | `-Os` 非 ThinLTO | `libsdk` 在前，`libbiz` 在后 | `returned 1 (KILL_APP -> SDK Fallback WON)` | SDK 兜底（顺序一变立刻失效！） |
| Case B（复现 v2） | `bad.h`（带 `weak`） | `-Oz -flto=thin` | `libbiz` 在前，`libsdk` 在后 | `returned 1 (KILL_APP -> SDK Fallback WON)` | SDK 兜底（100% 复现反转 Bug） |
| Case C（修复验证） | `good.h`（无 `weak`） | `-Oz -flto=thin` | `libbiz` 在前，`libsdk` 在后 | `returned 3 (RESUME_APP -> Biz Override WON)` | 业务实现 |
| Case C'（修复逆序） | `good.h`（无 `weak`） | `-Oz -flto=thin` | `libsdk` 在前，`libbiz` 在后 | `returned 3 (RESUME_APP -> Biz Override WON)` | 业务实现（无视顺序与 ThinLTO） |

终端运行原始日志节选（`out/SUMMARY.txt`）：

```text
--- ./build/bin/caseA_v1_nolto_biz_first ---
[BIZ OVERRIDE] decide_policy(kind=2) -> custom policy -> RESUME
[RESULT] run_recovery(MACH_CRASH=2) returned 3 (RESUME_APP -> Biz Override WON)

--- ./build/bin/caseA2_nolto_sdk_first ---
[RESULT] run_recovery(MACH_CRASH=2) returned 1 (KILL_APP -> SDK Fallback WON)

--- ./build/bin/caseB_v2_thinlto_bug ---
[RESULT] run_recovery(MACH_CRASH=2) returned 1 (KILL_APP -> SDK Fallback WON)

--- ./build/bin/caseC_thinlto_fixed_biz_first ---
[BIZ OVERRIDE] decide_policy(kind=2) -> custom policy -> RESUME
[RESULT] run_recovery(MACH_CRASH=2) returned 3 (RESUME_APP -> Biz Override WON)

--- ./build/bin/caseC2_thinlto_fixed_sdk_first ---
[BIZ OVERRIDE] decide_policy(kind=2) -> custom policy -> RESUME
[RESULT] run_recovery(MACH_CRASH=2) returned 3 (RESUME_APP -> Biz Override WON)
```

### `.o` 文件格式、符号表与编译器输出（ASM / LLVM IR）对比

通过 `file`、`xcrun nm -m`、`xcrun llvm-nm` 以及 `-S` / `-S -emit-llvm` 对比 4 个目标文件：

| 目标文件 | `file` 输出 | `xcrun nm -m`（关键行） | `xcrun llvm-nm` | 编译器输出关键特征 |
| --- | --- | --- | --- | --- |
| `sdk_callback.o` | Mach-O 64-bit object arm64 | `(__TEXT,__text) weak external _decide_policy` | `T _decide_policy`（注） | `.weak_definition _decide_policy` + `.p2align 2` |
| `biz_override_bad_nolto.o` | Mach-O 64-bit object arm64 | `(__TEXT,__text) weak external _decide_policy` | `T _decide_policy`（注） | `.weak_definition _decide_policy` + `.p2align 2` |
| `biz_override_bad_thinlto.o` | LLVM bitcode, wrapper | `(LTO,CODE) weak external _decide_policy` | `W _decide_policy` | `define weak i32 @decide_policy(...)` |
| `biz_override_good_thinlto.o` | LLVM bitcode, wrapper | `(LTO,CODE) external _decide_policy` | `T _decide_policy` | `define noundef range(i32 1, 4) i32 @decide_policy(...)` |

> 注意上表中 `xcrun llvm-nm` 在面对 Mach-O `.o` 文件时，默认 BSD 格式会把 `N_WEAK_DEF` 也打印成大写的 `T`（看不出是弱符号！），而在 bitcode `.o` 上才打印 `W`。**在 macOS/iOS 排查弱符号问题，务必使用 `xcrun nm -m`**，它会同时对 Mach-O 和 LTO bitcode 清晰标注 `weak external` vs `external`。

再看编译器产出的原始汇编（`.s`）与 ThinLTO IR（`.ll`）实测对比：

1. **非 LTO 下，虽然 `biz_override_bad.c` 一字没写 `weak`，汇编里仍被悄悄插入了 `.weak_definition _decide_policy`：**

```asm
; out/sdk_callback.s (Mach-O, -Os, 兜底实现)
        .globl        _decide_policy
        .weak_definition        _decide_policy     ; <--- 预期的弱定义
        .p2align        2
_decide_policy:
        cmp        w0, #1
        mov        w8, #3
        csinc        w0, w8, wzr, eq
        ret

; out/biz_override_bad_nolto.s (Mach-O, -Os, 业务覆盖方被头文件传染!)
        .globl        _decide_policy
        .weak_definition        _decide_policy     ; <--- 意外被传染成了弱定义！对齐同为 .p2align 2
        .p2align        2
_decide_policy:
        sub        sp, sp, #48
        ...
```

2. **ThinLTO 下，仅头文件相差一个 `__attribute__((weak))`，LLVM IR 直接决定强弱生死：**

```text
; out/biz_override_bad_thinlto.ll (引入 sdk_policy_bad.h -> 弱定义)
define weak i32 @decide_policy(i32 noundef %0) local_unnamed_addr #0 {

; out/biz_override_good_thinlto.ll (引入 sdk_policy_good.h -> 强定义，且编译器还能做更激进的 range 推导！)
define noundef range(i32 1, 4) i32 @decide_policy(i32 noundef %0) local_unnamed_addr #0 {
```

### LinkMap 对比：复刻 v1 与 v2 形态

对比 Case A、Case B 与 Case C 的 LinkMap 关键节选（`out/*.linkmap`）：

```text
--- Case A (复现 v1：双 Mach-O weak，[2] biz 在前，[3] sdk 在后) ---
[  2] build/obj/libbiz_bad_nolto.a(biz_override_bad_nolto.o)
[  3] build/obj/libsdk.a(sdk_callback.o)
# Symbols:
0x100003E80        0x00000044        [  2] _decide_policy
0x100003EC4        0x0000001C        [  3] _run_recovery
0x100003EE0        0x0000000C        [  2] _decide_policy.stub
0x100004000        0x00000008        [  2] non-lazy-pointer-to-local: _decide_policy
# Dead Stripped Symbols:
<<dead>>         0x00000010        [  3] _decide_policy

--- Case B (复现 v2：[2] ThinLTO weak 在前，[3] Mach-O weak 在后 -> 反转！) ---
[  2] build/obj/libbiz_bad_thinlto.a(biz_override_bad_thinlto.o)
[  3] build/obj/libsdk.a(sdk_callback.o)
# Symbols:
0x100003EF4        0x00000010        [  3] _decide_policy
0x100003F04        0x0000001C        [  3] _run_recovery
0x100003F20        0x0000000C        [  3] _decide_policy.stub
0x100004000        0x00000008        [  2] non-lazy-pointer-to-local: _decide_policy
# Dead Stripped Symbols:
<<dead>>         0x00000044        [  2] _decide_policy

--- Case C (修复：[2] ThinLTO STRONG 在前，[3] Mach-O weak 在后 -> 业务稳定胜出！) ---
[  2] build/obj/libbiz_good_thinlto.a(biz_override_good_thinlto.o)
[  3] build/obj/libsdk.a(sdk_callback.o)
# Symbols:
0x100003E90        0x0000001C        [  3] _run_recovery
0x100003EAC        0x00000044        [  2] _decide_policy
# Dead Stripped Symbols:
<<dead>>         0x00000010        [  3] _decide_policy
```

Case B 完整复刻了线上 v2 版本的 LinkMap 形态：

- `[2]`（源码 ThinLTO）排在 `[3]`（二进制 Mach-O）前面；
- 最终 LIVE 的却是 `[3]` 的小体积兜底函数（`0x10` 字节）；
- `[2]` 的业务实现在 pre-LTO 阶段就被 `coalescedAway`。

### 最终可执行文件 ARM64 汇编对比（附赠一个意外发现）

用 `xcrun otool -tv` 与 `xcrun objdump --macho -d --section=__TEXT,__stubs` 对比 Case A、Case B、Case C 的最终可执行文件：

Case A：v1 形态，虽然命中业务实现，但最终导出符号仍是 `weak external`。

```asm
; nm -m: 0000000100003e80 (__TEXT,__text) weak external _decide_policy
_decide_policy:                           ; 业务实现（0x44 字节，含 printf + custom 逻辑）
0000000100003e80        sub        sp, sp, #0x30
...
0000000100003e98        adr        x0, #210 ; literal pool for: "[BIZ OVERRIDE] decide_policy(kind=%d) -> custom policy -> RESUME\n"
0000000100003ea0        bl        0x100003eec ; symbol stub for: _printf
...
0000000100003ec0        ret

_run_recovery:
0000000100003ec4        stp        x29, x30, [sp, #-0x10]!
0000000100003ec8        mov        x29, sp
0000000100003ecc        bl        0x100003ee0 ; symbol stub for: _decide_policy   <-- 间接走 stub！
0000000100003ed0        adrp        x8, 5 ; 0x100008000
0000000100003ed4        str        w0, [x8]
0000000100003ed8        ldp        x29, x30, [sp], #0x10
0000000100003edc        ret

; (__TEXT,__stubs)
100003ee0:        adrp        x16, 1 ; 0x100004000
100003ee4:        ldr        x16, [x16] ; literal pool symbol address: _decide_policy  <-- 额外 GOT 槽位
100003ee8:        br        x16
```

Case B：v2 Bug 形态，函数体直接退化成 16 字节 SDK 兜底 stub。

```asm
; nm -m: 0000000100003ef4 (__TEXT,__text) weak external _decide_policy
_decide_policy:                           ; SDK 兜底实现（仅 4 条指令 / 0x10 字节！）
0000000100003ef4        cmp        w0, #0x1
0000000100003ef8        mov        w8, #0x3
0000000100003efc        csinc        w0, w8, wzr, eq
0000000100003f00        ret

_run_recovery:
0000000100003f04        stp        x29, x30, [sp, #-0x10]!
0000000100003f08        mov        x29, sp
0000000100003f0c        bl        0x100003f20 ; symbol stub for: _decide_policy   <-- 指向 0x100003ef4 兜底实现
0000000100003f10        adrp        x8, 5 ; 0x100008000
0000000100003f14        str        w0, [x8]
0000000100003f18        ldp        x29, x30, [sp], #0x10
0000000100003f1c        ret
```

Case C：正确形态，真正的强符号。

```asm
; nm -m: 0000000100003eac (__TEXT,__text) external _decide_policy   <-- 不再是 weak！
_run_recovery:
0000000100003e90        stp        x29, x30, [sp, #-0x10]!
0000000100003e94        mov        x29, sp
0000000100003e98        bl        _decide_policy                              <-- 直接 PC-relative bl，零 stub 开销！
0000000100003e9c        adrp        x8, 5 ; 0x100008000
0000000100003ea0        str        w0, [x8]
0000000100003ea4        ldp        x29, x30, [sp], #0x10
0000000100003ea8        ret

_decide_policy:                           ; 业务实现（0x44 字节）
0000000100003eac        sub        sp, sp, #0x30
...

; (__TEXT,__stubs) 中不再有 _decide_policy.stub，只剩 _printf：
100003ef0:        adrp        x16, 1 ; 0x100004000
100003ef4:        ldr        x16, [x16] ; literal pool symbol address: _printf
100003ef8:        br        x16
```

这里有一个额外的隐藏收获：

- 在 Case A（错误写法）中，即便链接顺序碰巧选对了业务实现，因为存活的 `_decide_policy` 仍然是 `weak external`（全局弱定义），若未通过 `-exported_symbols_list` 降级为 hidden，链接器就必须为其合成 `_decide_policy.stub`（`__TEXT,__stubs`）+ GOT 指针（`__DATA_CONST,__got`）并交给 `dyld` 做运行期弱符号合并（weak-def coalescing），徒增包体积与启动/调用开销。
- 在 Case C（正确写法）中，最终胜出的是真正的强符号 `external`，`_run_recovery` 直接 `bl _decide_policy`，零 stub、零 GOT 间接寻址、零 dyld weak-bind 开销，在编译器层面还能解锁更强的过程间分析（例如 IR 中额外推导出的 `noundef range(i32 1, 4)`）。

---

## weak 写法的最佳实践

### 容易混淆的两种 `weak`

在 Apple Clang / Mach-O 体系中，函数上的 `weak` 实际分为完全不同的两种语义：

| 机制 | 属性写法 | Mach-O 符号属性 | 典型用途 | 写在哪里？ |
| --- | --- | --- | --- | --- |
| 弱定义（Weak Definition） | `__attribute__((weak))` | `N_WEAK_DEF`（`weak external`） | SDK 提供默认兜底实现，允许宿主用强符号覆写 | 只写在默认兜底实现的 `.c`/`.m`/`.cpp` 定义处。<br/>除非你很清楚你在做什么，不然尽量不要写在 `.h` 中。 |
| 弱引用（Weak Import） | `__attribute__((weak_import))` | `N_WEAK_REF`（`weak external (undefined)`） | 可选依赖某个外部动态库或可能不存在的符号，运行期通过 `if (fn != NULL)` 判空调用 | 写在调用方可见的声明处（通常与 `-U` / weak framework 配合） |

这次出现这个 Case 的主要问题，就是把提供默认实现的 `weak_definition` 错误地按 `weak_import` 的写法放进了公开头文件声明中，导致所有 `#import` 该头文件的覆写方都被传染成 `N_WEAK_DEF`。

### `weak_definition` 覆写模式的最佳实践

如果业务场景确需使用“SDK 默认兜底 + 宿主覆写”的链接期弱符号模式，建议遵守以下 3 个步骤：

1. 公开头文件 `.h` 保持纯粹声明，严禁出现 `__attribute__((weak))` / `WEAK_FUNC`：

```c
// 正确：公开头文件 SDKCallback.h
#ifdef __cplusplus
extern "C" {
#endif

RecoveryAction SDKDecideExternalPolicy(CallbackContext *ctx);

#ifdef __cplusplus
}
#endif
```

2. 仅在 SDK 内部默认兜底实现的 `.c` / `.m` 定义处标注 `__attribute__((weak))`：

```c
// 正确：SDK 内部实现 SDKCallback.c（仅有这一处 weak）
#include "SDKCallback.h"

__attribute__((weak))
RecoveryAction SDKDecideExternalPolicy(CallbackContext *ctx) {
    // 默认兜底逻辑
    return ACTION_KILL_APP;
}
```

3. 业务覆写方正常定义强符号（且保证全工程至多只有 1 份强定义）：

```objective-c
// 正确：业务覆盖方 HostPolicyHandler.m
#import <MySDK/SDKCallback.h>

RecoveryAction SDKDecideExternalPolicy(CallbackContext *ctx) {
    // 产出强符号（combineNever），无论是否开启 ThinLTO、无论链接顺序如何，绝对胜出；
    // 如果业务侧不小心写了 2 份强实现，链接器会立刻报 duplicate symbol，避免静默错乱。
    return ...;
}
```

### 额外提醒：警惕 Clang Modules（`-fmodules`）的隐式传染陷阱

> 不了解 Clang Modules 的同学，推荐阅读 LLVM 官方文档 [Modules — Clang Documentation](https://clang.llvm.org/docs/Modules.html)。

在开启了 Clang Modules（例如 `enable_modules = True`）的 iOS 大型工程中，如果底层二进制 SDK 的公开头文件已经带了 `__attribute__((weak))`，认为“把 `.m` 里那一行 `#import <SDK/WeakFunc.h>` 删掉”就能绕过去是一个错误的结论。

- 因为开启 `-fmodules` 后，只要同一个 `.m` 文件里还 `#import` 了该 SDK 的**任意其他公开头文件**（如 `<ExceptionGuardKit/EGKCrashReportAnalyzer.h>`），Clang 就会加载整个 `ExceptionGuardKit` Clang Module（包含 umbrella 下的所有公开头文件），`__attribute__((weak))` 声明依然可见，业务定义依然会被传染成 `weak`！
- 正确做法：
  - 根治：修改 SDK 公开头文件去掉 `__attribute__((weak))`，重新发布二进制版本并升级依赖。
  - 临时处理（如果暂来不及发 SDK 二进制）：将覆写入口函数单独抽离到一个完全不 `#import` 该 SDK 任何头文件的薄 `.c`/`.m` 编译单元中（仅通过前向声明或 `void *` 转发给内部实现函数），确保该 TU 产出真正的强符号；待 SDK 新版本落地后再移除该桥接文件。

### 架构选型建议：什么时候该用链接期 `weak`，什么时候不该用？

| 场景 | 推荐方案 | 原因 |
| --- | --- | --- |
| 普通业务解耦 / 组件扩展点 / 插件回调 | **显式注册（函数指针注册表 / Protocol / 依赖注入 DI 框架）** | 依赖与覆盖关系在代码层面显式可追踪，不依赖链接器隐式合并规则，且天然支持多模块拆分与动态库边界 |
| 极早期启动（`+load` / premain 前）或 async-signal-safe 崩溃捕获与恢复路径（如 `ExceptionGuardKit`） | 允许使用链接期 `weak_definition` 静态注入 | 崩溃信号处理上下文不能安全加锁、分配内存或依赖复杂 OC/Swift 运行时状态，静态符号直调最安全，但必须严格遵守“强覆弱”的规范 |

### 一些前置拦截规则

一般来说，我们会推荐不要在 header 中使用 `__attribute__((weak))` 或展开为 `__attribute__((weak))` 的宏（如 `WEAK_FUNC`），但考虑到现有静态检查平台的规则实在太多，并且也有概率业务是真的有这个诉求，因此暂时还是未选择将其固化成为一条阻塞（P0）的静态检查规则（待讨论）。

最终选择的方案是在发版卡口中新增：跨源码/二进制符号翻转告警。即对比基线与当前版本 LinkMap，一旦发现某非 ObjC 元数据的 C/ObjC 符号从源码构建产物目录翻转为预编译二进制目录，且源码侧出现同名 `<<dead>>`，则触发告警通知开发人员进行人工复核。
