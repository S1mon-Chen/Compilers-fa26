# LEC 20 · 指令选择（二）

SE3355 编译原理 · 2026 秋　[本讲课件（59 页）](../lectures/LEC-20-Instruction-Selection-II.pptx)

上一讲用树覆盖选择指令，每个片段（tile）对应一条目标指令。换成 SSA 后，可以从使用处回溯到定义，认出同样的片段。一个定义还可能有多个使用者，这会影响选中 tile 后能删掉哪些指令。[上一讲的树覆盖与动态规划](LEC-19-Instruction-Selection-I.md)

## 一条 SSA 指令怎样翻译（p.2–5）

最直接的选择器按基本块中的顺序读取指令，查看当前的操作码、类型和操作数，发射机器操作，并记下每个 SSA 定义的结果在哪里。沿用原有的控制流图（CFG）和指令顺序，就可以逐条完成翻译。

以 `*p = (x + y) + 1` 为例。设 `x`、`y` 在 `%edi`、`%esi`，指针 `p` 在 `%rdx`。下面用具体寄存器演示，汇编采用 AT&T 的“源、目的”顺序。

| SSA 指令 | 一种 x86-64 实现 |
| --- | --- |
| `%a = add i32 %x, %y` | `movl %edi, %eax` 复制 `x`，再用 `addl %esi, %eax` 加上 `y` |
| `%b = add i32 %a, 1` | `addl $1, %eax`。这里是 `%a` 的最后一次使用，可以复用其寄存器 |
| `store i32 %b, ptr %p` | `movl %eax, (%rdx)` 写回结果 |

x86 的二操作数 `addl` 会覆盖目的操作数。第一行先复制再相加，正好说明一个 SSA 定义可以对应多条机器指令。

## 目标机器怎样实现不直接支持的 IR（p.6–19）

**合法化**（legalization）按目标机器的能力，把 IR 改写成语义等价、后续可以选择的操作。规则要同时看操作、类型和操作数。

| 限制来自哪里 | 课件中的例子 | 可用的改写 |
| --- | --- | --- |
| 类型或数据形状 | 32 位目标上的 `i64` 加法，或目标只支持 4 个元素的向量运算 | 把 `i64` 拆成两个 `i32`，把 8 元素向量分成两组，也可以把窄标量扩宽后运算 |
| 操作 | x86 没有单独的有符号取余指令。x86-32 也无法用一条指令完成两个 `i64` 的有符号除法 | `srem i32` 可用有符号除法取余数。`sdiv i64` 可改为调用 compiler-rt 或 libgcc 提供的 `__divdi3` |
| 操作数编码 | x86-64 的 `addq` 最多编码 32 位立即数，再符号扩展到 64 位，无法表示 `0x100000000` | 若 `x` 已在 `%rax`，可用 `movabsq $0x100000000, %rcx` 装入常量，再执行 `addq %rcx, %rax`。不合寻址要求的地址也可以先算进寄存器 |

**拆分 64 位加法时，进位要传给高半部。** 设 `x` 的高、低 32 位已在 `%edx`、`%eax`，`y` 的高、低 32 位在 `%ecx`、`%ebx`。x86-32 上可以分两步相加。

```asm
addl %ebx, %eax     # 低 32 位相加，产生进位标志 CF
adcl %ecx, %edx     # 高 32 位相加，再加上 CF
```

例如 `0x00000000ffffffff + 1` 的低半部变成 0，高半部因进位变成 1。两次普通的 `addl` 会丢掉从低位传来的进位。

**有符号取余使用除法的第二个结果。** 若被除数 `x` 在 `%eax`，除数 `y` 在 `%ecx`，先用 `cltd` 将 `%eax` 符号扩展到 `%edx:%eax`，再执行 `idivl %ecx`。商写入 `%eax`，`srem` 所需的余数在 `%edx`。

规则查询可以返回直接保留（Legal）、扩宽（Promote/Widen）、展开（Expand）、运行库调用（Libcall）或目标专用改写（Custom）。改写产生的新指令也要接受检查，直到所有操作都合法。选择器再比较哪些目标指令适合覆盖这些操作。

## 沿 use-def 匹配复合寻址（p.20–32）

读取一个 4 字节数组元素时，下面这段教学 SSA 用 `add` 表示基址加字节偏移。设 `%base` 和指针宽度的下标 `%i` 已在 `%rdi`、`%rsi`。

```text
%offset = shl %i, 2
%addr   = add %base, %offset
%x      = load i32, ptr %addr
```

1. 以 `load` 为**匹配根**。沿操作数 `%addr` 的 use-def 边找到定义它的 `add`，再沿 `%offset` 找到 `shl`。即使两者之间插入无关的 `sub`，这些边仍然连到同一组定义。`add` 对 `shl` 是使用者（consumer），对 `load` 又是生产者（producer）。
2. 核对**目标模式**（pattern）的条件。这个 tile 要求形状为 `load32(add(base, shl(index, 2)))`。读取宽度必须是 32 位，移位量必须是常量 2。边界输入只有 `base` 和 `index`，两者须能放进该寻址形式允许的通用寄存器。匹配器还要核对访存的地址空间。
3. 比较合法覆盖。若每条指令的代价为 1，且两个中间值都只用于这次读取，分开选 `SHL`、`ADD`、`LOAD` 的总代价为 3。复合 tile 只需下面一条指令，代价为 1，`%x` 直接对应 `%eax`。

```asm
movl (%rdi,%rsi,4), %eax
```

**Maximal Munch** 在根部优先选覆盖节点最多的 tile。**树上的动态规划**比较每个候选自身的代价与边界子树的最低代价之和。本例两种策略都会选复合寻址。实际目标还可按延迟、吞吐量等衡量代价。若 SSA 中多个使用者共享同一定义，直接对各棵子树求和就可能重复计入同一次计算。

x86 这样的复杂指令集（CISC）提供丰富的寻址形式，一条机器指令在处理器内部还可能分解成多个微操作。课件以 IBM 801（1975）、Berkeley RISC（1980）和 Stanford MIPS（1981）说明精简指令集（RISC）对规则指令和流水线的重视。ARM、RISC-V 通常以独立的 load/store 访存，也有跨指令匹配的机会，例如在浮点语义允许融合时，用一条融合乘加（FMA）覆盖乘法和加法。

## 合并以后，哪些指令可以移动或删除（p.33–38）

**访存位置会改变读到的值。** 在上例的 `shl` 和 `add` 之间插入一条指令。如果它是独立的纯整数减法，交换它与这次数组读取的顺序通常是安全的。如果它是一条 `store`，就要检查地址。

```text
%offset = shl %i, 2
store i32 1, ptr %p
%addr   = add %base, %offset
%x      = load i32, ptr %addr
```

若 `%p == %addr`，原程序读到刚写入的 1。把复合 `movl` 提到 `store` 之前，就可能读到旧值。仍然可以折叠地址计算，只要把 `movl` 放在原来 `load` 的位置。普通 SSA 值边看不出这条内存依赖。重排还要检查访问范围是否可能重叠（别名分析），考虑 volatile 访存、原子操作的顺序要求，以及调用可能产生的读写和其他副作用。

**另一个使用者可能还需要移位结果。** 假设 `%offset` 还参与一次普通加法，且其结果 `%y` 在后面有用。图中箭头从定义指向使用处。

```mermaid
flowchart LR
    shift["%offset = shl %i, 2"] --> addr["%addr = add %base, %offset"]
    addr --> read["%x = load %addr"]
    shift --> other["%y = add %offset, %j"]
```

复合 `movl` 直接接受原始下标，把移位结果用于内部寻址，只将读到的值写进 `%eax`。因此 `%addr` 的单独计算可以消失，另一条加法仍需要 `shl` 提供 `%offset`。判断一个纯 producer 能否删除，要检查它的**所有使用处**。遇到有副作用的操作，还要确保替代指令保留同样的效果。

**跨基本块要检查执行路径。** 若前驱块计算 `%offset` 后分支到 `left` 或 `right`，只有 `left` 执行 `load`。把复合读取提到分支前，会让走 `right` 的路径也访问内存。块内选择器可以在合法时把纯移位下沉或复制到 `left`，再就地匹配。另一种情形是 A 无条件跳到 B，A 只有这一个后继，B 也只有这一个前驱，这时可先合并基本块，再按块内规则选择。

## LLVM 怎样记录目标约束（p.39–50）

LLVM 的 SelectionDAG 和 GlobalISel 都要处理合法化、执行顺序、寄存器约束和大量目标规则。GlobalISel 的 `IRTranslator` 把 LLVM IR 译成通用机器级 IR（Generic MIR，简称 gMIR）。其中 `G_` 开头的操作码表示目标无关操作。[LLVM 的 GlobalISel 核心流水线](https://llvm.org/docs/GlobalISel/Pipeline.html)

### 合法化规则要查哪些信息（p.41、46）

同一条加法是否受支持，还取决于**元素类型、数据形状和目标扩展**。在课件的 AArch64 示意表中，4 个 `i32` 元素的定长向量在基础配置下需要拆成标量，开启 NEON 后可以直接运算。可伸缩的 `<vscale x 4 x i32>` 则在启用 SVE 的一列才合法。

`LegalizerInfo` 给出适用于当前操作的动作，`Legalizer` 执行改写并继续检查。例如某目标要求把 `s8` 加法扩宽到 `s32`，可按下列步骤得到原来的 8 位结果。

```text
%a32:_(s32) = G_ANYEXT %a
%b32:_(s32) = G_ANYEXT %b
%sum:_(s32) = G_ADD %a32, %b32
%r:_(s8)    = G_TRUNC %sum
```

原操作只保留和的低 8 位。扩展时填入高 24 位的内容不会影响低 8 位，所以这里用 `G_ANYEXT` 即可。[LLVM 的 Legalizer](https://llvm.org/docs/GlobalISel/Legalizer.html)

### 值依赖以外的顺序存在哪里（p.42、47）

在 gMIR 中，`MachineBasicBlock` 中的指令位置记录当前程序顺序。访存指令上的 `MachineMemOperand`（MMO）描述访问的内存位置、大小及 volatile、原子顺序等属性，为判断重排是否合法提供信息。

机器状态也会产生依赖。例如 `cmpl %ecx, %eax` 隐式写入 EFLAGS，随后的条件跳转 `jl` 隐式读取其中的标志位。在两者之间插入另一条改写这些标志的指令，可能改变分支结果。`MachineInstr` 用隐式定义和使用（implicit def/use）表示这种依赖。前面 `addl` 与 `adcl` 之间的进位也是一例。

### 寄存器的类型、bank 和 class 怎样衔接（p.43、48）

| 阶段 | 同一个虚拟寄存器 `%2` 获得的约束 |
| --- | --- |
| 通用操作 `%2:_(s32) = G_ADD %0, %1` | `s32` 表示 32 位标量 |
| RegBankSelect 后为 `%2:gpr(s32)` | 选定通用寄存器组（register bank），仍可使用其中多种寄存器类别 |
| InstructionSelect 后为 `%2:gpr32 = ADDWrr %0, %1` | AArch64 的这条寄存器加法要求目的和两个源操作数都属于 `GPR32` 类别（register class） |

此时 `%2` 仍是虚拟寄存器。后续的寄存器分配才从满足类别约束的物理寄存器中作出选择。[LLVM 的 RegBankSelect](https://llvm.org/docs/GlobalISel/RegBankSelect.html)

### TableGen 怎样生成匹配器（p.44、49–50）

目标描述用声明式规则写出模式、类型、编码条件和目标指令模板。**构建 LLVM 时**，TableGen 生成匹配器，多条规则可以共享相同的检查。**编译用户程序时**，选择器在经过合法化和 bank 选择的 MIR 上运行这个匹配器。[LLVM 的 InstructionSelect](https://llvm.org/docs/GlobalISel/InstructionSelect.html)

以课件的简化规则为例，从 `G_LOAD` 沿地址定义找到 `G_PTR_ADD`，再沿偏移定义找到 `G_SHL(index, 2)`。读取类型为 `i32`、目标支持比例因子 4 且满足折叠条件时，可生成 `MOV32rm`，基址和下标取自模式边界，比例为 4，位移为 0。这就是前面的 `movl (%rdi,%rsi,4), %eax` 在选择器中的来历。

## SelectionDAG 与 GlobalISel 为什么并存（p.51–59）

| 比较项 | SelectionDAG | GlobalISel |
| --- | --- | --- |
| 选择前的表示 | 为每个基本块建立专用的有向无环图 | 整个函数使用 gMIR，与选完指令后的 MIR 共用 `MachineFunction`、`MachineBasicBlock`、`MachineInstr` 和虚拟寄存器 |
| 依赖与顺序 | value edge 表示值依赖，chain 表示访存与副作用的先后，glue 将调度时需要紧密绑定的节点连在一起 | 指令序列保留当前顺序，另有 def-use、MMO 和隐式操作数记录依赖 |
| 主要步骤 | 建图，合法化类型和操作，在图上匹配目标指令，最后调度并发射有序的 `MachineInstr` | `IRTranslator → Legalizer → RegBankSelect → InstructionSelect`，在同一份 MIR 上逐步补齐目标约束 |
| 编译开销与维护 | 匹配器和许多目标后端已经成熟。建图、转回 MIR 有固定开销，在 `-O0` 尤为明显。追求编译速度的 FastISel 有独立的实现 | 快速模式和优化模式可共用核心流水线，按优化级别选配 Combiner。各目标需要提供对应的合法化、bank 和选择规则 |

**DAG Combine** 在类型或操作合法化前后都可以运行。它能删去 `add(x, 0)`，也能在合适的目标上把 `mul(x, 2)` 改成 `shl(x, 1)`。保留 `add(base, shl(index, 2))` 这样的形状，后续就有机会匹配复合寻址。[LLVM 的 SelectionDAG 选择流程](https://llvm.org/docs/CodeGenerator.html#selectiondag-instruction-selection-process)

**全函数粒度的收益**可以从跨 bank 复制看出来。假设前驱块定义 `%v`，热分支有多个使用处需要浮点或向量寄存器，冷分支只在一处需要通用寄存器。把 `%v` 放在浮点或向量 bank，热路径可以直接使用，冷路径只需一次复制。放在通用 bank，复制成本就落在频繁执行的路径上。即使最终选中的 tile 位于单个块内，全函数表示仍能为这种决策提供其他块的使用信息。两套框架的支持程度取决于目标平台。[LLVM 对 GlobalISel 设计动机的说明](https://llvm.org/docs/GlobalISel/#introduction)

**自测。** 若把数组例子的 `shl %i, 2` 改为 `shl %i, 3`，仍然读取 `i32`，汇编哪里要改？原来要求常量 2 的规则会匹配失败。x86 有比例因子 8 的寻址形式，因此相应规则可选 `movl (%rdi,%rsi,8), %eax`。比例因子决定相邻下标间隔多少字节，`movl` 仍然只读取 4 字节。
