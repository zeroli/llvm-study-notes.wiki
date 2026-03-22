## **LLVM SelectionDAG 指令选择算法详解**

基于LLVM 2.6.x源码的深入分析，我将详细阐述SelectionDAG指令选择算法的完整流程。

---

### **一、总体架构概述**

SelectionDAG指令选择是LLVM编译后端的核心组件，负责将**高级LLVM IR**转换为**目标机器指令**。整个过程分为**多个阶段**，每个阶段都有明确的职责和优化目标。

**核心设计理念：**
- **数据依赖图表示**：使用DAG而非线性IR，明确数据流依赖关系
- **分阶段处理**：构建→优化→合法化→选择→调度，每阶段解决特定问题
- **目标无关与目标相关分离**：前期优化目标无关，后期针对特定架构

---

### **二、完整处理流程（8个主要阶段）**

#### **入口函数：`SelectionDAGISel::runOnMachineFunction()`**

```
Function (LLVM IR)
    ↓
runOnMachineFunction()
    ↓
SelectAllBasicBlocks()  // 遍历所有基本块
    ↓
SelectBasicBlock()      // 处理单个基本块
    ↓
CodeGenAndEmitDAG()     // 核心流程
```

---

### **阶段0：初始化与IR降低**

**位置**：`SelectionDAGBuild.cpp::visit()`

**功能**：将LLVM IR指令转换为SelectionDAG节点

**关键类**：
- `SelectionDAGLowering`：LLVM IR → DAG转换器
- `FunctionLoweringInfo`：维护函数级信息（虚拟寄存器映射、基本块映射）

**处理流程**：
```cpp
// 遍历基本块中的每条指令
for (BasicBlock::iterator I = Begin; I != End; ++I) {
    if (!isa<TerminatorInst>(I))
        SDL->visit(*I);  // 访问者模式处理每条指令
}

// 为每种LLVM指令创建对应的DAG节点
switch (I->getOpcode()) {
    case Instruction::Add:  visitAdd(I); break;
    case Instruction::Load: visitLoad(I); break;
    // ... 其他指令类型
}
```

**DAG节点类型（ISD命名空间）**：
- **数据操作**：`ISD::ADD`, `ISD::SUB`, `ISD::MUL`, `ISD::LOAD`, `ISD::STORE`
- **控制流**：`ISD::BR`, `ISD::BRCOND`, `ISD::RET`
- **类型转换**：`ISD::TRUNCATE`, `ISD::SIGN_EXTEND`, `ISD::ZERO_EXTEND`
- **常量**：`ISD::Constant`, `ISD::ConstantFP`, `ISD::GlobalAddress`
- **特殊节点**：`ISD::EntryToken`, `ISD::TokenFactor`, `ISD::CopyToReg`

**示例转换**：
```
LLVM IR:  %3 = add i32 %1, %2
          ↓
DAG节点:  t3: i32 = add t1, t2
```

---

### **阶段1：DAG Combine 1（预合法化优化）**

**调用**：`CurDAG->Combine(Unrestricted, *AA, OptLevel)`

**时机**：在任何合法化之前

**优化级别**：`Unrestricted` - 可以创建非法操作和类型

**目标**：
1. **常量折叠**：计算编译期可确定的值
2. **代数简化**：`X + 0 = X`, `X * 1 = X`, `X - X = 0`
3. **强度削减**：`X * 2 → X << 1`
4. **公共子表达式消除（CSE）**：通过FoldingSet自动实现
5. **死代码消除**：删除无用节点

**关键实现**：`DAGCombiner::Run()` 和 `DAGCombiner::visit()`

**工作机制**：
```cpp
void DAGCombiner::Run(CombineLevel AtLevel) {
    // 1. 将所有节点加入工作列表
    for (all nodes in DAG)
        WorkList.push_back(node);
    
    // 2. 迭代处理工作列表
    while (!WorkList.empty()) {
        SDNode *N = WorkList.back();
        WorkList.pop_back();
        
        // 3. 对节点进行模式匹配和优化
        SDValue Result = combine(N);
        
        // 4. 如果有优化结果，替换并更新工作列表
        if (Result) {
            DAG.ReplaceAllUsesWith(N, Result);
            AddToWorkList(Result.getNode());
        }
    }
}
```

**优化示例**：
```
优化前:  t3 = add t1, 0
优化后:  t3 = t1

优化前:  t4 = mul t2, 8
优化后:  t4 = shl t2, 3
```

---

### **阶段2：类型合法化（Type Legalization）**

**调用**：`CurDAG->LegalizeTypes()`

**文件**：`LegalizeTypes.cpp`

**目标**：将所有数据类型转换为目标机器支持的合法类型

**三种类型动作**：
1. **Legal（合法）**：类型原生支持，无需转换
2. **Promote（提升）**：扩展到更大的类型
   - `i1 → i8`, `i16 → i32`
3. **Expand（扩展）**：拆分为多个更小的操作
   - `i64 → {i32, i32}` (在32位机器上)
   - `v8i32 → {v4i32, v4i32}`

**处理策略**：
```cpp
LegalizeAction getTypeAction(EVT VT) {
    // 查询TargetLowering获取类型动作
    return TLI.getTypeAction(VT);
}

// 整数提升示例
SDValue PromoteIntegerOperand(SDNode *N) {
    SDValue Op = N->getOperand(0);
    EVT OldVT = Op.getValueType();
    EVT NewVT = getPromotedIntegerType(OldVT);
    
    // 进行符号扩展或零扩展
    SDValue Promoted = DAG.getNode(ISD::SIGN_EXTEND, 
                                    NewVT, Op);
    return Promoted;
}
```

**向量类型处理**：
- **Scalarize（标量化）**：将向量操作拆分为多个标量操作
- **Split（分割）**：将大向量拆分为小向量
- **Widen（加宽）**：扩展到更大的向量

**示例**：
```
x86-32位机器上:
  i64 ADD → {i32 ADD_LO, i32 ADDC_HI}  // 拆分为低32位加法+带进位的高32位加法

SSE之前的x86:
  v4f32 → 4个独立的f32操作（标量化）
```

---

### **阶段3：向量合法化（Vector Legalization）**

**调用**：`CurDAG->LegalizeVectors()`

**专门处理向量类型**的额外合法化，包括：
- 向量shuffle操作
- 向量构建和提取
- 向量类型转换

---

### **阶段4：DAG Combine LT（类型合法化后优化）**

**调用**：`CurDAG->Combine(NoIllegalTypes, *AA, OptLevel)`

**限制**：`NoIllegalTypes` - 不能创建非法类型，但可以创建非法操作

**目的**：清理类型合法化引入的冗余模式

**示例优化**：
```
类型合法化产生:
  t1: i32 = sign_extend i8_value
  t2: i32 = add t1, const
  t3: i8 = truncate t2

优化后:
  t3: i8 = add i8_value, const  // 直接在i8上操作
```

---

### **阶段5：DAG合法化（Operation Legalization）**

**调用**：`CurDAG->Legalize()`

**文件**：`LegalizeDAG.cpp`

**目标**：将所有操作转换为目标机器支持的合法操作

**三种操作动作**：
1. **Legal**：目标原生支持
2. **Expand**：扩展为多个操作或库函数调用
3. **Custom**：调用目标特定的自定义降低

**关键类**：`SelectionDAGLegalize`

**处理流程**：
```cpp
SDValue SelectionDAGLegalize::LegalizeOp(SDValue Op) {
    SDNode *Node = Op.getNode();
    
    // 查询目标支持情况
    TargetLowering::LegalizeAction Action = 
        TLI.getOperationAction(Node->getOpcode(), VT);
    
    switch (Action) {
        case TargetLowering::Legal:
            return Op;  // 已经合法
            
        case TargetLowering::Expand:
            return ExpandOp(Op);  // 扩展操作
            
        case TargetLowering::Custom:
            return TLI.LowerOperation(Op, DAG);  // 目标自定义
    }
}
```

**扩展示例**：

**1. 不支持的算术操作 → 库函数调用**
```
i64 SDIV (在没有硬件64位除法的32位机器上)
    ↓
CALL __divdi3(dividend, divisor)
```

**2. 不支持的内存操作**
```
Unaligned LOAD
    ↓
多个aligned loads + shift + or 组合
```

**3. 条件码处理**
```
SETCC (不支持的比较)
    ↓
SUB + extract flag
或
CMP + CMOV
```

---

### **阶段6：DAG Combine 2（后合法化优化）**

**调用**：`CurDAG->Combine(NoIllegalOperations, *AA, OptLevel)`

**限制**：`NoIllegalOperations` - 不能创建非法操作和类型

**目的**：
1. 优化合法化引入的代码模式
2. 目标特定的模式识别和融合
3. 指令组合（如LOAD + ADD → LOAD_AND_ADD）

**示例**：
```
合法化产生:
  t1 = LOAD [base]
  t2 = ADD t1, offset
  t3 = LOAD [t2]

优化后（X86）:
  t3 = LOAD [base + offset]  // 使用复杂寻址模式
```

---

### **阶段7：指令选择（Instruction Selection）**

**调用**：`InstructionSelect()`

**这是最核心的阶段**，将DAG节点转换为具体的机器指令（MachineInstr）

**两种选择方式**：

#### **A. 快速指令选择（FastISel）**
- **适用**：优化级别为`-O0`时，或简单指令
- **特点**：快速但质量较低
- **流程**：直接从LLVM IR生成MachineInstr，绕过SelectionDAG

#### **B. TableGen驱动的模式匹配（主流）**

**工作原理**：
1. **模式定义**（在.td文件中）：
```tablegen
// X86InstrInfo.td
def : Pat<(add GR32:$src1, GR32:$src2),
          (ADD32rr GR32:$src1, GR32:$src2)>;
          
def : Pat<(add GR32:$src1, i32imm:$src2),
          (ADD32ri GR32:$src1, i32imm:$src2)>;
```

2. **TableGen生成匹配器**：
   - 编译期由`TableGen`工具读取.td文件
   - 生成决策树或表驱动的选择器代码
   - 输出到`XXXGenDAGISel.inc`

3. **运行时匹配**：
```cpp
// 自动生成的Select函数
SDNode* SelectCode(SDNode *N) {
    switch (N->getOpcode()) {
        case ISD::ADD: {
            // 尝试匹配 add reg, reg
            if (both operands are registers)
                return SelectADD32rr(N);
            // 尝试匹配 add reg, imm
            if (operand1 is reg, operand2 is immediate)
                return SelectADD32ri(N);
            // ... 更多模式
        }
    }
}
```

**复杂模式匹配**：
- **寻址模式**：`[base + scale*index + offset]`
- **指令融合**：`LOAD + ADD → ADD mem, reg`
- **条件码使用**：`CMP + Jcc`

**链操作（Chain）**：
- 所有内存操作和副作用操作通过chain连接
- 保证正确的执行顺序
- `TokenFactor`节点合并多个chain

**Glue操作**：
- 强制相邻指令不被调度器分离
- 用于多指令序列（如`CALL`序列）

**选择顺序**：
- **后序遍历DAG**：从叶子节点（常量、寄存器）到根节点
- 保证操作数先于操作被选择

---

### **阶段8：指令调度（Instruction Scheduling）**

**调用**：`Scheduler->Run(CurDAG, BB, BB->end())`

**文件**：`ScheduleDAGSDNodes.cpp`, `ScheduleDAGRRList.cpp`

**目标**：
1. **最小化寄存器压力**：避免寄存器溢出
2. **利用指令级并行（ILP）**：填充流水线
3. **隐藏延迟**：调度长延迟指令
4. **避免hazard**：处理流水线冲突

**调度算法**：

**1. List Scheduling（列表调度）**
```cpp
// 基本框架
void ScheduleDAGList::Schedule() {
    // 1. 计算优先级
    for (each node)
        CalculatePriority(node);
    
    // 2. 初始化就绪队列
    for (each root)
        ReadyQueue.push(root);
    
    // 3. 贪心调度
    while (!ReadyQueue.empty()) {
        // 选择最高优先级的指令
        SUnit *SU = ReadyQueue.pop();
        
        // 发射指令
        EmitInstruction(SU);
        
        // 更新依赖并添加新就绪指令
        for (each successor of SU) {
            if (all predecessors scheduled)
                ReadyQueue.push(successor);
        }
    }
}
```

**2. 调度启发式**：

**Bottom-Up (BU) 调度**：
- 从基本块底部向上调度
- 优化：**寄存器压力最小化**
- 优先级：后继越多，优先级越高

**Top-Down (TD) 调度**：
- 从基本块顶部向下调度
- 优化：**延迟最小化**
- 优先级：关键路径上的指令优先

**BURR（Bottom-Up Register Reduction）**：
- 结合BU调度和寄存器压力管理
- LLVM默认使用此算法

**3. 依赖类型**：
- **Data dependency（数据依赖）**：RAW (Read-After-Write)
- **Anti-dependency（反依赖）**：WAR (Write-After-Read)
- **Output dependency（输出依赖）**：WAW (Write-After-Write)
- **Control dependency（控制依赖）**：分支和内存顺序

**4. 资源建模**：
```cpp
// 在.td文件中定义
def ALU : FuncUnit;     // 算术逻辑单元
def MEM : FuncUnit;     // 内存单元
def FPU : FuncUnit;     // 浮点单元

InstrItinData<IIC_ADD, [InstrStage<1, [ALU]>]>;
InstrItinData<IIC_MUL, [InstrStage<3, [ALU]>]>;
```

**调度约束**：
- **Hazard检测**：检查流水线冲突
- **延迟**：等待操作数就绪
- **资源冲突**：多指令竞争同一功能单元

---

### **阶段9：发射机器码（Emit MachineInstr）**

**调用**：`Scheduler->EmitSchedule()`

**输出**：填充`MachineBasicBlock`的指令序列

**流程**：
```cpp
MachineBasicBlock* EmitSchedule() {
    for (each scheduled instruction in order) {
        // 创建MachineInstr
        MachineInstr *MI = BuildMI(opcode, operands...);
        
        // 添加到基本块
        BB->push_back(MI);
        
        // 处理虚拟寄存器定义
        DefineVirtualRegisters(MI);
    }
    return BB;
}
```

**MachineInstr特点**：
- 仍使用虚拟寄存器（后续寄存器分配阶段处理）
- 已是目标机器的指令集
- 包含调试信息和元数据

---

### **三、数据结构详解**

#### **1. SDNode（SelectionDAG节点）**
```cpp
class SDNode {
    unsigned short NodeType;      // ISD::ADD, ISD::LOAD等
    unsigned short OperandList;   // 操作数列表
    SDVTList ValueList;           // 结果值类型列表
    unsigned short NumOperands;   // 操作数数量
    unsigned short NumValues;     // 结果数量
    
    // 操作数访问
    SDValue getOperand(unsigned i);
    
    // 使用者迭代
    use_iterator use_begin();
    use_iterator use_end();
};
```

#### **2. SDValue（值引用）**
```cpp
struct SDValue {
    SDNode *Node;       // 指向产生此值的节点
    unsigned ResNo;     // 结果编号（多值节点用）
    
    EVT getValueType(); // 获取值类型
};
```

#### **3. SelectionDAG**
```cpp
class SelectionDAG {
    ilist<SDNode> AllNodes;        // 所有节点链表
    FoldingSet<SDNode> CSEMap;     // 公共子表达式消除
    SDValue Root;                  // DAG根节点
    
    // 节点创建（自动CSE）
    SDValue getNode(unsigned Opcode, EVT VT, 
                    SDValue Op1, SDValue Op2);
    
    // 优化和转换
    void Combine(CombineLevel, AliasAnalysis&);
    bool LegalizeTypes();
    void Legalize();
};
```

---

### **四、关键优化技术**

#### **1. 公共子表达式消除（CSE）**
- 通过`FoldingSet`自动实现
- 创建节点时自动查找已存在的等价节点
- 减少冗余计算

#### **2. 常量折叠**
```cpp
// DAGCombiner自动处理
ADD(Constant(5), Constant(3)) → Constant(8)
```

#### **3. 代数简化**
```cpp
X + 0 → X
X * 1 → X
X - X → 0
X & 0 → 0
X | -1 → -1
```

#### **4. 强度削减**
```cpp
X * 2^N  → X << N
X / 2^N  → X >> N  (有符号需要特殊处理)
```

#### **5. 指令融合**
```
LOAD + ADD → ADD [mem], reg  (x86)
CMP + Jcc  → 融合比较和跳转
LOAD + OP + STORE → Read-Modify-Write指令
```

#### **6. 死代码消除**
- 自动删除无使用者的节点
- 在DAGCombiner的工作列表迭代中实现

---

### **五、目标特定定制**

#### **TargetLowering接口**
```cpp
class TargetLowering {
    // 类型合法化
    LegalizeAction getTypeAction(EVT VT);
    
    // 操作合法化
    LegalizeAction getOperationAction(unsigned Op, EVT VT);
    
    // 自定义降低
    virtual SDValue LowerOperation(SDValue Op, SelectionDAG &DAG);
    
    // 调用约定
    virtual SDValue LowerCall(CallLoweringInfo &CLI);
    virtual SDValue LowerReturn(...);
    
    // 寻址模式
    virtual bool isLegalAddressingMode(...);
};
```

#### **目标描述文件（.td）**
```tablegen
// 指令定义
def ADD32rr : I<0x01, MRMDestReg, (outs GR32:$dst),
                (ins GR32:$src1, GR32:$src2),
                "add $dst, $src1, $src2",
                [(set GR32:$dst, (add GR32:$src1, GR32:$src2))]>;

// 寻址模式
def addr : ComplexPattern<iPTR, 5, "SelectAddr", ...>;

// 调度信息
def : InstRW<[WriteALU], (instrs ADD32rr)>;
```

---

### **六、完整流程示例**

#### **输入LLVM IR**：
```llvm
define i32 @example(i32 %a, i32 %b) {
    %1 = add i32 %a, %b
    %2 = mul i32 %1, 2
    ret i32 %2
}
```

#### **阶段追踪**：

**0. 初始DAG构建**：
```
EntryToken
    ↓
CopyFromReg %a → t1:i32
CopyFromReg %b → t2:i32
ADD t1, t2 → t3:i32
MUL t3, Const(2) → t4:i32
CopyToReg t4 → chain
RET chain, t4
```

**1. DAG Combine 1**：
```
MUL t3, Const(2) → SHL t3, Const(1)  // 强度削减
```

**2-4. 类型合法化**（假设i32合法）：
```
无变化（i32已合法）
```

**5. 操作合法化**（假设ADD、SHL、RET都合法）：
```
无变化
```

**6. DAG Combine 2**（X86优化）：
```
可能识别LEA指令模式
```

**7. 指令选择**：
```
t1 = CopyFromReg %EAX
t2 = CopyFromReg %EDX
t3 = ADD32rr t1, t2      ; add eax, edx
t4 = SHL32ri t3, 1       ; shl eax, 1
RET t4
```

**8. 指令调度**：
```
调度顺序可能调整以优化流水线
```

**9. 发射MachineInstr**：
```
%vreg1 = COPY %EAX
%vreg2 = COPY %EDX
%vreg3 = ADD32rr %vreg1, %vreg2
%vreg4 = SHL32ri %vreg3, 1
%EAX = COPY %vreg4
RET
```

---

### **七、调试工具**

LLVM提供了丰富的调试选项：

```bash
# 查看各阶段DAG
llc -view-dag-combine1-dags input.ll
llc -view-legalize-types-dags input.ll
llc -view-legalize-dags input.ll
llc -view-dag-combine2-dags input.ll
llc -view-isel-dags input.ll
llc -view-sched-dags input.ll

# 打印调试信息
llc -debug-only=isel input.ll
llc -debug-only=dag-combine input.ll

# 统计信息
llc -stats input.ll
```

---

### **八、性能考虑**

1. **编译时间**：
   - DAGCombiner是最耗时的阶段
   - 工作列表算法需要多次迭代
   - FastISel可显著加速`-O0`编译

2. **代码质量**：
   - 多阶段优化提高代码质量
   - 目标特定优化至关重要
   - 调度对性能影响显著

3. **内存使用**：
   - DAG节点使用池分配器（BumpPtrAllocator）
   - 回收删除的节点（RecyclingAllocator）
   - CSE通过FoldingSet实现

---

### **总结**

SelectionDAG指令选择算法是一个**精心设计的多阶段流水线**：

1. **构建阶段**：将LLVM IR转换为DAG表示
2. **优化阶段**：3次DAG Combine，逐步受限的优化空间
3. **合法化阶段**：类型合法化→向量合法化→操作合法化
4. **选择阶段**：模式匹配生成目标指令
5. **调度阶段**：优化指令顺序
6. **发射阶段**：输出MachineInstr

每个阶段都有**明确的职责和约束**，通过**分治策略**将复杂的编译问题分解为可管理的子问题。这种设计使得LLVM能够支持多种目标架构，同时保持高质量的代码生成能力。