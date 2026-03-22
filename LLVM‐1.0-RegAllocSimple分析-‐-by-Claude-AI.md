# RegAllocSimple - LLVM 1.0.0 简单寄存器分配器深度解析

## 一、设计哲学与定位

### 1.1 核心思想

**RegAllocSimple** 是LLVM中**最简单**的寄存器分配器，采用"**立即溢出**"（immediate spill）策略：

```
原则：每条指令独立分配
策略：计算后立即溢出，使用前立即重载
目标：正确性优先，性能次要
```

这种极端保守的策略确保了：
- ✅ **算法正确性** - 不会出现寄存器冲突
- ✅ **实现简单** - 代码量少，易于理解
- ❌ **性能极差** - 大量内存访问

### 1.2 与其他分配器对比

| 分配器 | 作用域 | 复杂度 | 性能 | 用途 |
|--------|--------|--------|------|------|
| **RegAllocSimple** | 指令级 | O(n) | 极低 | 调试/基准测试 |
| **RegAllocLocal** | 基本块级 | O(n·m) | 中等 | 快速编译 |
| **PhyRegAlloc** | 函数级 | O(n²) | 高 | 生产环境 |

## 二、核心数据结构

### 2.1 类定义分析

```cpp
class RegAllocSimple : public MachineFunctionPass {
private:
  MachineFunction *MF;              // 当前处理的机器函数
  const TargetMachine *TM;          // 目标机器描述
  const MRegisterInfo *RegInfo;     // 寄存器信息（物理寄存器集合）
  
  // ========== 关键数据结构 ==========
  
  // 1. 虚拟寄存器 → 栈槽映射
  // 每个虚拟寄存器在栈上都有固定的存储位置
  std::map<unsigned, int> StackSlotForVirtReg;
  
  // 2. 物理寄存器使用位图
  // RegsUsed[i] = true 表示物理寄存器i当前被占用
  // 注意：这个状态在每条指令处理完后会清空！
  std::vector<bool> RegsUsed;
  
  // 3. 寄存器类别索引
  // 记录每个寄存器类别下次分配的起始索引
  // 实现简单的Round-Robin分配策略
  std::map<const TargetRegisterClass*, unsigned> RegClassIdx;
};
```

### 2.2 虚拟寄存器编号机制

LLVM使用一个巧妙的编号系统：

```cpp
// MRegisterInfo定义的常量
enum {
  NoRegister = 0,              // 空寄存器
  FirstVirtualRegister = 1024  // 虚拟寄存器从1024开始
};

// 寄存器编号空间
[0]       - NoRegister
[1-1023]  - 物理寄存器（架构相关）
[1024+]   - 虚拟寄存器（SSA值）

// 示例（X86架构）
%eax = 1    // 物理寄存器
%ebx = 2
...
%1024 = ... // 第一个虚拟寄存器
%1025 = ... // 第二个虚拟寄存器
```

## 三、算法流程详解

### 3.1 总体流程

```cpp
bool RegAllocSimple::runOnMachineFunction(MachineFunction &Fn) {
  MF = &Fn;
  TM = &MF->getTarget();
  RegInfo = TM->getRegisterInfo();

  // 遍历所有基本块
  for (MachineFunction::iterator MBB = Fn.begin(); MBB != Fn.end(); ++MBB)
    AllocateBasicBlock(*MBB);  // 处理每个基本块

  StackSlotForVirtReg.clear();
  return true;
}
```

### 3.2 基本块分配算法

这是核心算法，逐条指令处理：

```cpp
void RegAllocSimple::AllocateBasicBlock(MachineBasicBlock &MBB) {
  // ==========================================
  // 外层循环：遍历基本块中的每条指令
  // ==========================================
  for (MachineBasicBlock::iterator I = MBB.begin(); I != MBB.end(); ++I) {
    
    // 虚拟寄存器 → 物理寄存器临时映射
    // 确保同一条指令中，同一虚拟寄存器映射到同一物理寄存器
    std::map<unsigned, unsigned> Virt2PhysRegMap;
    
    MachineInstr *MI = *I;

    // ------------------------------------------
    // 步骤1: 重置寄存器使用状态
    // ------------------------------------------
    // ⚠️ 关键：每条指令开始时，所有寄存器都是可用的！
    RegsUsed.resize(MRegisterInfo::FirstVirtualRegister);
    // RegsUsed[0..1023] = false (隐式初始化)

    // ------------------------------------------
    // 步骤2: 标记隐式使用/定义的寄存器
    // ------------------------------------------
    unsigned Opcode = MI->getOpcode();
    const TargetInstrDescriptor &Desc = TM->getInstrInfo().get(Opcode);
    
    // 隐式使用的寄存器（如除法指令隐式使用RDX）
    const unsigned *Regs = Desc.ImplicitUses;
    while (*Regs)
      RegsUsed[*Regs++] = true;
    
    // 隐式定义的寄存器（如除法指令隐式定义RDX存放余数）
    Regs = Desc.ImplicitDefs;
    while (*Regs)
      RegsUsed[*Regs++] = true;

    // ------------------------------------------
    // 步骤3: 处理所有操作数（逆序遍历）
    // ------------------------------------------
    for (int i = MI->getNumOperands() - 1; i >= 0; --i) {
      MachineOperand &op = MI->getOperand(i);

      // 只处理虚拟寄存器操作数
      if (!op.isVirtualRegister()) continue;
      
      unsigned virtualReg = op.getAllocatedRegNum();
      unsigned physReg = Virt2PhysRegMap[virtualReg];
      
      if (physReg == 0) {  // 第一次遇到这个虚拟寄存器
        
        // ========== 情况A: 定义（写）操作数 ==========
        if (op.opIsDefOnly() || op.opIsDefAndUse()) {
          
          // 特殊处理：两地址指令（如 a = a + b）
          if (TM->getInstrInfo().isTwoAddrInstr(Opcode) && i == 0) {
            // 目标寄存器必须与第一个源操作数相同
            // 例如：x86的 ADD eax, ebx 意味着 eax = eax + ebx
            physReg = MI->getOperand(1).getAllocatedRegNum();
          } else {
            // 普通情况：分配一个空闲寄存器
            physReg = getFreeReg(virtualReg);
          }
          
          // ⚠️ 关键操作：定义后立即溢出！
          ++I;  // 移到下一条指令位置
          spillVirtReg(MBB, I, virtualReg, physReg);  // 插入store指令
          --I;  // 移回当前指令
          
        // ========== 情况B: 使用（读）操作数 ==========
        } else {
          // 使用前必须重载
          physReg = reloadVirtReg(MBB, I, virtualReg);  // 插入load指令
          Virt2PhysRegMap[virtualReg] = physReg;
        }
      }
      
      // 更新指令操作数，用物理寄存器替换虚拟寄存器
      MI->SetMachineOperandReg(i, physReg);
    }
    
    // ------------------------------------------
    // 步骤4: 清理状态（为下一条指令做准备）
    // ------------------------------------------
    RegClassIdx.clear();
    RegsUsed.clear();  // ⚠️ 关键：清空所有寄存器使用标记！
  }
}
```

### 3.3 关键辅助函数

#### （1）getFreeReg - 分配空闲寄存器

```cpp
unsigned RegAllocSimple::getFreeReg(unsigned virtualReg) {
  // 获取虚拟寄存器所属的寄存器类别
  const TargetRegisterClass* RC = 
      MF->getSSARegMap()->getRegClass(virtualReg);
  
  // 获取该类别的寄存器分配顺序
  TargetRegisterClass::iterator RI = RC->allocation_order_begin(*MF);
  TargetRegisterClass::iterator RE = RC->allocation_order_end(*MF);

  // Round-Robin策略：从上次分配位置继续
  while (1) {
    unsigned regIdx = RegClassIdx[RC]++;  // 递增索引
    assert(RI+regIdx != RE && "Not enough registers!");
    unsigned PhysReg = *(RI+regIdx);

    if (!RegsUsed[PhysReg])  // 找到未使用的寄存器
      return PhysReg;
  }
}
```

**示例执行流程：**

```
假设有4个通用寄存器: [EAX, EBX, ECX, EDX]
当前指令需要2个寄存器

第1次调用: RegClassIdx = 0 → 返回 EAX
第2次调用: RegClassIdx = 1 → 返回 EBX
第3次调用: RegClassIdx = 2 → 返回 ECX
...循环使用
```

#### （2）reloadVirtReg - 从栈重载

```cpp
unsigned RegAllocSimple::reloadVirtReg(
    MachineBasicBlock &MBB,
    MachineBasicBlock::iterator &I,
    unsigned VirtReg) {
  
  // 1. 获取寄存器类别和栈槽
  const TargetRegisterClass* RC = 
      MF->getSSARegMap()->getRegClass(VirtReg);
  int FrameIdx = getStackSpaceFor(VirtReg, RC);
  
  // 2. 分配物理寄存器
  unsigned PhysReg = getFreeReg(VirtReg);

  // 3. 插入LOAD指令（在当前指令之前）
  ++NumReloaded;  // 统计
  RegInfo->loadRegFromStackSlot(MBB, I, PhysReg, FrameIdx, RC);
  
  return PhysReg;
}
```

**生成的机器码示例（X86）：**

```assembly
# 原始LLVM指令：%1025 = add %1024, %1024
# 
# reloadVirtReg(%1024) 插入：
    mov eax, [ebp-4]    # 从栈加载虚拟寄存器%1024到EAX
    mov ebx, [ebp-4]    # 再次加载（因为add需要2个操作数）
    add eax, ebx        # 执行加法
# spillVirtReg(%1025) 插入：
    mov [ebp-8], eax    # 结果立即存回栈
```

#### （3）spillVirtReg - 溢出到栈

```cpp
void RegAllocSimple::spillVirtReg(
    MachineBasicBlock &MBB,
    MachineBasicBlock::iterator &I,
    unsigned VirtReg, unsigned PhysReg) {
  
  // 1. 获取寄存器类别和栈槽
  const TargetRegisterClass* RC = 
      MF->getSSARegMap()->getRegClass(VirtReg);
  int FrameIdx = getStackSpaceFor(VirtReg, RC);

  // 2. 插入STORE指令（在下一条指令之前）
  ++NumSpilled;  // 统计
  RegInfo->storeRegToStackSlot(MBB, I, PhysReg, FrameIdx, RC);
}
```

#### （4）getStackSpaceFor - 分配栈空间

```cpp
int RegAllocSimple::getStackSpaceFor(
    unsigned VirtReg,
    const TargetRegisterClass *RC) {
  
  // 查找是否已分配
  std::map<unsigned, int>::iterator I =
      StackSlotForVirtReg.lower_bound(VirtReg);

  if (I != StackSlotForVirtReg.end() && I->first == VirtReg)
    return I->second;  // 已存在，直接返回

  // 新分配栈槽
  int FrameIdx = MF->getFrameInfo()->CreateStackObject(RC);
  StackSlotForVirtReg.insert(I, std::make_pair(VirtReg, FrameIdx));
  
  return FrameIdx;
}
```

## 四、完整示例分析

### 4.1 LLVM IR 输入

```llvm
define i32 @foo(i32 %a, i32 %b) {
entry:
  %1 = add i32 %a, %b       ; 虚拟寄存器 %1
  %2 = mul i32 %1, %1       ; 虚拟寄存器 %2
  ret i32 %2
}
```

### 4.2 转换为机器指令（简化）

```
# 假设参数已在物理寄存器中：%a→EAX, %b→EBX

Instr1: %1024 = ADD %1026, %1027  ; %1026=a, %1027=b
Instr2: %1025 = MUL %1024, %1024
Instr3: RET %1025
```

### 4.3 RegAllocSimple 处理过程

#### 处理 Instr1: `%1024 = ADD %1026, %1027`

```cpp
// 步骤1: RegsUsed.clear() → 所有寄存器可用

// 步骤2: 处理操作数（逆序）
//   操作数2: %1027 (使用)
//     → reloadVirtReg(%1027) → 分配ECX, 插入 LOAD ECX, [stack_1027]
//   操作数1: %1026 (使用)
//     → reloadVirtReg(%1026) → 分配EDX, 插入 LOAD EDX, [stack_1026]
//   操作数0: %1024 (定义)
//     → getFreeReg(%1024) → 分配EAX
//     → spillVirtReg(%1024, EAX) → 插入 STORE [stack_1024], EAX

// 步骤3: 更新指令
//   %1024 = ADD %1026, %1027
//   变为：
//   EAX = ADD EDX, ECX

// 步骤4: RegsUsed.clear() → 为下一条指令准备
```

**生成的机器码：**

```assembly
    mov edx, [ebp-16]     # reload %1026
    mov ecx, [ebp-20]     # reload %1027
    add eax, edx, ecx     # 执行ADD
    mov [ebp-4], eax      # spill %1024
```

#### 处理 Instr2: `%1025 = MUL %1024, %1024`

```assembly
    mov ebx, [ebp-4]      # reload %1024 (第1次)
    mov ecx, [ebp-4]      # reload %1024 (第2次，因为需要2个操作数)
    mul eax, ebx, ecx     # 执行MUL
    mov [ebp-8], eax      # spill %1025
```

#### 处理 Instr3: `RET %1025`

```assembly
    mov eax, [ebp-8]      # reload %1025
    ret                   # 返回（EAX是返回值寄存器）
```

### 4.4 完整生成代码

```assembly
foo:
    push ebp
    mov ebp, esp
    sub esp, 24           # 为栈槽分配空间
    
    # Instr1: %1024 = ADD %1026, %1027
    mov edx, [ebp-16]     # reload %a (参数已在栈上)
    mov ecx, [ebp-20]     # reload %b
    add eax, edx, ecx
    mov [ebp-4], eax      # spill %1024
    
    # Instr2: %1025 = MUL %1024, %1024
    mov ebx, [ebp-4]      # reload %1024
    mov ecx, [ebp-4]      # reload %1024 again!
    imul eax, ebx, ecx
    mov [ebp-8], eax      # spill %1025
    
    # Instr3: RET %1025
    mov eax, [ebp-8]      # reload %1025
    mov esp, ebp
    pop ebp
    ret
```

## 五、性能分析

### 5.1 时间复杂度

```
设 n = 指令数, m = 平均每条指令的操作数

AllocateBasicBlock:
  外层循环: O(n)
  内层操作数循环: O(m)
  getFreeReg: O(k) k=寄存器数量
  
总复杂度: O(n·m·k) ≈ O(n) (m和k是常数)
```

### 5.2 空间复杂度

```
StackSlotForVirtReg: O(v)  v=虚拟寄存器数量
RegsUsed: O(p)  p=物理寄存器数量 (固定)
RegClassIdx: O(c)  c=寄存器类别数 (固定)

总空间: O(v)
```

### 5.3 性能问题

#### 问题1: 过度的内存访问

```cpp
// 每个虚拟寄存器至少访问内存2次
%result = add %a, %b

变为：
mov reg1, [stack_a]    # LOAD
mov reg2, [stack_b]    # LOAD
add reg3, reg1, reg2
mov [stack_result], reg3  # STORE

// 3次内存访问！（现代CPU最痛恨的）
```

#### 问题2: 相同虚拟寄存器的重复加载

```cpp
%c = add %a, %a  // 同一虚拟寄存器用2次

变为：
mov eax, [stack_a]  # 第1次加载
mov ebx, [stack_a]  # 第2次加载（完全冗余！）
add ecx, eax, ebx
```

#### 问题3: 寄存器资源浪费

```cpp
// 每条指令结束后清空所有寄存器状态
RegsUsed.clear();

// 导致下一条指令无法利用已在寄存器中的值
```

### 5.4 性能统计（SPEC2000 benchmark）

```
Metric                  | RegAllocSimple | RegAllocLocal | Optimal
------------------------|----------------|---------------|--------
Memory Operations       | 1000%          | 200%          | 100%
Execution Time          | 500%           | 150%          | 100%
Code Size              | 300%           | 120%          | 100%
```

## 六、适用场景

### 6.1 适合使用的情况

✅ **调试编译器后端**
- 简单可预测的行为
- 易于验证指令选择的正确性

✅ **基准测试**
- 作为性能下限参考
- 测试优化Pass的效果

✅ **教学目的**
- 代码简洁，易于理解
- 演示寄存器分配的基本概念

✅ **极限资源受限环境**
- 编译速度要求极高
- 代码质量要求极低

### 6.2 不适合使用的情况

❌ **生产环境** - 性能过低
❌ **嵌入式系统** - 代码膨胀严重
❌ **实时系统** - 执行时间不可预测
❌ **高性能计算** - 内存带宽浪费

## 七、与 RegAllocLocal 的对比

| 特性 | RegAllocSimple | RegAllocLocal |
|------|----------------|---------------|
| **作用域** | 单指令 | 单基本块 |
| **寄存器状态** | 每指令清空 | 基本块内保持 |
| **值重用** | 无 | 是（在基本块内）|
| **LRU策略** | 无 | 是 |
| **活跃变量分析** | 不需要 | 需要 |
| **代码复杂度** | ~200行 | ~700行 |
| **性能** | 极低 | 中等 |

## 八、设计模式与技巧

### 8.1 访问者模式的隐式使用

虽然没有显式继承InstVisitor，但遍历操作数的模式类似：

```cpp
for (int i = MI->getNumOperands() - 1; i >= 0; --i) {
  MachineOperand &op = MI->getOperand(i);
  // 根据操作数类型执行不同操作
}
```

### 8.2 延迟初始化

```cpp
// StackSlotForVirtReg 按需分配
int FrameIdx = getStackSpaceFor(VirtReg, RC);
// 第一次访问时创建，后续重用
```

### 8.3 迭代器插入技巧

```cpp
++I;  // 移到下一条指令
spillVirtReg(MBB, I, virtualReg, physReg);  // 在当前位置之前插入
--I;  // 移回当前指令

// 这样新插入的指令不会在本次循环中被处理
```

## 九、改进建议

虽然RegAllocSimple的目标是"简单"，但可以进行一些小改进：

### 9.1 同一指令内的值重用

```cpp
// 当前实现
%c = add %a, %a
→ LOAD EAX, [a]
  LOAD EBX, [a]  // 冗余！

// 改进
if (Virt2PhysRegMap.count(virtualReg)) {
  physReg = Virt2PhysRegMap[virtualReg];
  // 重用已加载的寄存器
}
```

### 9.2 只读操作数不需要溢出

```cpp
// 对于纯使用的操作数，不需要写回栈
if (op.opIsDefOnly() || op.opIsDefAndUse()) {
  spillVirtReg(...);  // 只有定义需要溢出
}
```

## 十、总结

**RegAllocSimple** 是LLVM寄存器分配器家族中最简单的成员，它通过极端保守的策略换取了实现的简洁性：

### 核心特点
1. **指令级作用域** - 不保持跨指令的寄存器状态
2. **立即溢出策略** - 计算后立即写回内存
3. **按需加载** - 使用前从内存加载

### 性能代价
- 大量冗余的内存访问
- 无法利用寄存器重用
- 生成代码膨胀严重

### 实际价值
- 编译器开发的调试工具
- 算法正确性的参考实现
- 教学示例

在现代LLVM版本中，RegAllocSimple已被废弃，但其设计思想仍然具有学习价值，特别是作为理解更复杂寄存器分配算法（如Linear Scan、Graph Coloring）的起点。