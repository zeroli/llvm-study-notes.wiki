# LLDB 设计与实现深度分析

## 一、总体架构概览

LLDB 是 LLVM 项目中的调试器组件，采用**分层架构**和**插件化设计**，具有高度模块化和可扩展性。其架构可以用以下分层模型表示：

```
┌───────────────────────────────────────────────────────────┐
│                    用户接口层 (Frontends)                   │
│   CLI Driver  │  Python/Lua Scripting  │  lldb-dap (DAP)  │
└────────────────────────┬──────────────────────────────────┘
                         │ 仅使用 SB API
┌────────────────────────▼──────────────────────────────────┐
│                  公共 API 层 (SB API)                       │
│   SBDebugger, SBTarget, SBProcess, SBThread, SBFrame ...  │
└────────────────────────┬──────────────────────────────────┘
                         │ shared_ptr 包装
┌────────────────────────▼──────────────────────────────────┐
│                     核心层 (Core)                           │
│   Debugger → TargetList → Target → Process → ThreadList   │
│   Module, Breakpoint, Expression, CommandInterpreter ...  │
└──────────┬──────────────────────────────────┬─────────────┘
           │ PluginManager                    │ GDB Remote Protocol
┌──────────▼──────────────┐    ┌──────────────▼─────────────┐
│    插件层 (30+类插件)      │    │      lldb-server            │
│  Process, SymbolFile,    │    │  gdbserver 模式: 控制被调试进程│
│  ObjectFile, Platform,   │    │  platform 模式: 远程管理      │
│  ABI, TypeSystem, ...    │    └───────────────────────────────┘
└──────────────────────────┘
```

## 二、核心对象模型

LLDB 的核心对象严格镜像调试概念的层次关系：

```
Debugger (调试器实例，全局唯一或多实例)
  └── TargetList
       └── Target (被调试程序，可多个)
            ├── ModuleList → Module (可执行文件/共享库)
            │    ├── ObjectFile (二进制格式解析)
            │    └── SymbolFile (调试信息解析)
            ├── BreakpointList → Breakpoint → BreakpointLocation
            ├── WatchpointList → Watchpoint
            └── Process (正在运行的进程，0或1个)
                 ├── ThreadList → Thread
                 │    ├── ThreadPlanStack (执行控制计划栈)
                 │    └── StackFrameList → StackFrame
                 │         ├── RegisterContext (寄存器上下文)
                 │         ├── SymbolContext (符号上下文)
                 │         └── VariableList (变量列表)
                 └── Memory (进程内存管理)
```

### 关键类的继承体系

| 类 | 继承自 | 说明 |
|---|--------|------|
| **Debugger** | `enable_shared_from_this`, `UserID`, `Properties` | 顶层容器，管理 Target 列表和全局设置 |
| **Target** | `enable_shared_from_this`, `TargetProperties`, `Broadcaster`, `ExecutionContextScope`, `ModuleList::Notifier` | 程序抽象，管理模块、断点 |
| **Process** | `enable_shared_from_this`, `ProcessProperties`, `Broadcaster`, `ExecutionContextScope`, `PluginInterface` | 运行进程抽象，**本身就是插件** |
| **Thread** | `enable_shared_from_this`, `ThreadProperties`, `UserID`, `ExecutionContextScope`, `Broadcaster` | 线程抽象 |
| **Module** | 独立类 | 代表一个已加载的二进制映像 |

所有核心对象都通过 `shared_ptr` / `weak_ptr` 管理生命周期（在 lldb-forward.h 中定义了 `DebuggerSP`、`TargetSP`、`ProcessSP`、`ThreadSP` 等类型别名）。

## 三、插件系统（Plugin Architecture）

插件系统是 LLDB 最核心的设计特征之一，支持 **30+ 种插件类别**。

### 3.1 插件接口

PluginInterface.h 定义了极简的抽象基类，仅要求实现 `GetPluginName()`，所有插件类型均继承自此接口。

### 3.2 PluginManager — 静态注册中心

PluginManager.h 是统一的插件注册/发现中心，每种插件类型遵循相同模式：

```cpp
// 注册工厂回调
static bool RegisterPlugin(llvm::StringRef name, llvm::StringRef desc, CreateCallback create_cb);
// 注销
static bool UnregisterPlugin(CreateCallback create_cb);
// 按索引迭代已注册插件
static CreateCallback GetXxxCreateCallbackAtIndex(uint32_t idx);
```

### 3.3 插件类别全景

| 类别 | 目录 | 功能 |
|------|------|------|
| **Process** | `Plugins/Process/` | 进程控制（gdb-remote, Linux, Windows, FreeBSD, macOS, minidump, elf-core, scripted...） |
| **SymbolFile** | `Plugins/SymbolFile/` | 调试信息解析（DWARF, PDB, NativePDB, Breakpad, CTF, Symtab, JSON） |
| **ObjectFile** | `Plugins/ObjectFile/` | 二进制格式解析（ELF, Mach-O, COFF, PECOFF, XCOFF, wasm, Minidump...） |
| **Platform** | `Plugins/Platform/` | 平台抽象（Linux, macOS, Windows, Android, FreeBSD, NetBSD, OpenBSD, QemuUser...） |
| **ABI** | `Plugins/ABI/` | 调用约定（AArch64, ARM, X86, RISCV, PowerPC, Mips, LoongArch, SystemZ, Hexagon, MSP430, ARC） |
| **DynamicLoader** | `Plugins/DynamicLoader/` | 动态库加载追踪（POSIX-DYLD, MacOSX-DYLD, Darwin-Kernel, Windows-DYLD, wasm...） |
| **TypeSystem** | `Plugins/TypeSystem/` | 类型系统（Clang — 唯一的生产级实现） |
| **LanguageRuntime** | `Plugins/LanguageRuntime/` | 语言运行时（CPP/ItaniumABI, ObjC/AppleObjCRuntime, ObjC/GNUstepObjCRuntime） |
| **Language** | `Plugins/Language/` | 语言特性（C++, ObjC, ObjC++, ClangCommon） |
| **ExpressionParser** | `Plugins/ExpressionParser/` | 表达式解析器（Clang） |
| **Disassembler** | `Plugins/Disassembler/` | 反汇编器 |
| **UnwindAssembly** | `Plugins/UnwindAssembly/` | 栈回溯 |
| **ScriptInterpreter** | `Plugins/ScriptInterpreter/` | 脚本解释器（Python, Lua） |
| **InstrumentationRuntime** | `Plugins/InstrumentationRuntime/` | 运行时检测工具（ASan, TSan, UBSan...） |
| **Trace** / **TraceExporter** | `Plugins/Trace/` | 处理器执行跟踪 |
| **StructuredData** | `Plugins/StructuredData/` | 结构化数据插件 |
| **SymbolLocator** / **SymbolVendor** | `Plugins/SymbolLocator/` | 符号查找 |
| **REPL** | `Plugins/REPL/` | 交互式执行环境 |
| **JITLoader** | `Plugins/JITLoader/` | JIT 代码加载追踪 |
| **MemoryHistory** | `Plugins/MemoryHistory/` | 内存历史追踪 |
| **OperatingSystem** | `Plugins/OperatingSystem/` | 操作系统线程模型 |
| **RegisterTypeBuilder** | `Plugins/RegisterTypeBuilder/` | 寄存器类型构建 |

### 3.4 插件生命周期管理

通过宏实现自动注册：

```cpp
LLDB_PLUGIN_DEFINE(SymbolFileDWARF)   // 生成 lldb_initialize_SymbolFileDWARF / lldb_terminate_SymbolFileDWARF
LLDB_PLUGIN_DECLARE(SymbolFileDWARF)
LLDB_PLUGIN_INITIALIZE(SymbolFileDWARF)
LLDB_PLUGIN_TERMINATE(SymbolFileDWARF)
```

初始化流程：`SystemLifetimeManager` → `SystemInitializer`（Full 或 LLGS 精简版）→ 依次调用所有 `LLDB_PLUGIN_INITIALIZE`。

## 四、客户端-服务器架构

LLDB 采用**双进程调试模型**：

### 4.1 客户端：lldb Driver

位于 tools/driver/，仅依赖 SB API，不直接链接 LLDB 内部实现：

```cpp
SBDebugger::Initialize();
SBDebugger debugger = SBDebugger::Create(true);
SBCommandInterpreter interpreter = debugger.GetCommandInterpreter();
// 运行命令循环...
```

### 4.2 服务器：`lldb-server`

位于 tools/lldb-server/，有两种运行模式：

- **`lldb-server gdbserver`** — GDB 远程协议 stub，直接控制被调试进程（launch/attach/ptrace/read-write memory/step/continue）
- **`lldb-server platform`** — 平台服务器，提供远程文件传输、进程管理、部署

服务器使用 `SystemInitializerLLGS` 仅初始化最小插件集（ObjectFile、指令模拟器等）。

### 4.3 GDB Remote Protocol 通信层

`ProcessGDBRemote` 是客户端侧的核心 `Process` 插件实现，通信架构分层：

```
GDBRemoteCommunication          ← 传输层（原始报文收发、校验和）
  ├── GDBRemoteCommunicationClient  ← 客户端协议逻辑
  │    发送: g/G(寄存器), m/M(内存), vCont(继续/单步),
  │          z/Z(断点/观察点), qThreadInfo...
  └── GDBRemoteCommunicationServer  ← 服务端协议逻辑
       ├── ...ServerLLGS    ← 本地/Linux 调试服务
       └── ...ServerPlatform ← 远程平台管理
```

`ProcessGDBRemote` 实现了完整的进程生命周期：`DoLaunch`、`DoAttachToProcessWithID`、`DoResume`、`DoHalt`、`DoDestroy`、`DoReadMemory`/`DoWriteMemory`、断点/观察点管理、trace 支持、fork/vfork/exec 处理。

## 五、公共 API 层 (SB API)

include/lldb/API/ 中定义了 LLDB 的稳定公共 C++ API，是 **Scripting Bridge** 的缩写。

### 设计特点

- 所有类以 `SB` 前缀命名（约 80+ 个 SB 类）
- **不透明包装器**：内部持有指向核心类的 `shared_ptr` 或 `unique_ptr`
- 以 `LLDB_API` 导出，用于共享库
- lldb CLI 本身完全通过 SB API 工作，证明了 API 的完备性
- 通过 SWIG 生成 Python/Lua 绑定

### 核心 SB 类对应关系

| SB API | 内部类 | 功能 |
|--------|--------|------|
| `SBDebugger` | `Debugger` | 入口点，创建/管理调试器 |
| `SBTarget` | `Target` | 被调试程序 |
| `SBProcess` | `Process` | 运行进程 |
| `SBThread` | `Thread` | 线程 |
| `SBFrame` | `StackFrame` | 栈帧 |
| `SBBreakpoint` | `Breakpoint` | 断点 |
| `SBValue` | `ValueObject` | 变量/表达式值 |
| `SBModule` | `Module` | 二进制模块 |
| `SBCommandInterpreter` | `CommandInterpreter` | 命令解释器 |
| `SBExpressionOptions` | 内部选项类 | 表达式求值选项 |

## 六、表达式求值系统

表达式求值是 LLDB 最复杂的子系统之一，深度集成了 Clang 编译器：

### 6.1 求值流水线

```
用户输入表达式 "x + y->member"
        │
        ▼
   ClangUserExpression
   ├── 将表达式包装为函数体
   ├── 设置隐式变量 ($0, $__lldb_result)
   └── 调用 ClangExpressionParser
        │
        ▼
   ClangExpressionParser (驱动 Clang)
   ├── 解析源码 → Clang AST
   ├── ClangExpressionDeclMap (桥接 LLDB 符号表 → Clang AST)
   │    └── ClangASTSource / ClangASTImporter
   │         (实现 ExternalASTSource 接口，从调试信息懒加载类型/声明)
   ├── ASTResultSynthesizer (捕获结果并合成结果变量)
   └── CodeGen → LLVM IR
        │
        ▼
   IRForTarget (后处理 IR)
   ├── 解析符号引用
   ├── 替换全局变量访问为目标内存读取
   └── IRDynamicChecks (插入运行时安全检查)
        │
        ▼
   ┌────┴────┐
   │ 简单？   │
   ├─YES→ IRInterpreter (直接解释 IR，无需 JIT)
   └─NO──→ IRExecutionUnit (JIT 编译 → 在目标进程中执行)
            └── Materializer (在调试器和目标进程间传递变量/寄存器/结果)
```

### 6.2 关键组件

- **`ClangExpressionDeclMap`** — 最关键的桥梁，将 LLDB 符号表中的变量/函数/类型注入到 Clang AST 上下文中
- **`IRInterpreter`** — 对于简单表达式，直接解释 LLVM IR，避免 JIT 开销
- **`Materializer`** — 处理表达式执行期间调试器与目标进程之间的数据编排
- **`FunctionCaller`** — 在目标进程中调用函数（也用于内部 `malloc`/`mmap` 调用）
- **`ClangPersistentVariables`** — 跨求值管理持久结果变量（`$0`, `$1`, ...）
- **`CppModuleConfiguration`** — 支持在表达式中导入 C++ 标准库模块头文件

## 七、DWARF 调试信息解析

Plugins/SymbolFile/DWARF/ 包含约 30 个源文件，是最大的插件之一：

### 7.1 核心类

- **`SymbolFileDWARF`** — 主入口，解析编译单元、函数、行表、宏、类型、变量
- **`DWARFDebugInfo`** → `DWARFUnit` → `DWARFCompileUnit` / `DWARFTypeUnit` — 编译单元层次
- **`DWARFDIE`** / `DWARFBaseDIE` / `DWARFDebugInfoEntry` / `DIERef` — DIE 表示层次
- **`DWARFASTParserClang`** — 将 DWARF DIE 转换为 Clang AST 类型，连接调试信息到类型系统

### 7.2 索引策略（三种实现）

| 索引器 | 加速表 | 场景 |
|--------|--------|------|
| `AppleDWARFIndex` | `.apple_names` / `.apple_types` | Apple 平台 |
| `DebugNamesDWARFIndex` | `.debug_names` (DWARF 5) | 现代 DWARF 5 |
| `ManualDWARFIndex` | 无（线性扫描） | 回退方案 |

### 7.3 Split DWARF 支持

- **`SymbolFileDWARFDwo`** — 处理 `.dwo` 分离调试信息文件
- **`SymbolFileDWARFDebugMap`** — Apple 风格的 Debug Map（dsym 链接）

## 八、ThreadPlan — 执行控制系统

`ThreadPlan` 是 LLDB 最精巧的设计之一，采用**计划栈（Plan Stack）**架构控制线程执行：

### 8.1 计划栈模型

```
Thread 计划栈 (从上到下):
┌─────────────────────────┐  ← 当前计划 (驱动执行)
│ ThreadPlanStepOver       │
├─────────────────────────┤
│ ThreadPlanStepInRange    │
├─────────────────────────┤
│ ThreadPlanBase           │  ← 基础计划 (永远存在)
└─────────────────────────┘
```

### 8.2 停止处理协议

当进程停止时，从栈顶依次询问：

1. **`PlanExplainsStop()`** — 当前计划是否理解停止原因？
2. **`ShouldStop()`** — 如果理解，是否应该向用户报告停止？
3. **`MischiefManaged()`** — 如果停止，计划是否已完成并应被弹出？
4. 如果当前计划不理解停止原因，向上查询栈中的下一个计划

### 8.3 具体计划实现

| 计划类 | 功能 |
|--------|------|
| `ThreadPlanBase` | 基础计划，始终在栈底 |
| `ThreadPlanStepInRange` | 单步步入（step in） |
| `ThreadPlanStepOverRange` | 单步跨越（step over） |
| `ThreadPlanStepOut` | 步出当前函数（step out） |
| `ThreadPlanStepInstruction` | 指令级单步 |
| `ThreadPlanStepThrough` | 步过 thunk/trampoline |
| `ThreadPlanStepUntil` | 运行到指定位置 |
| `ThreadPlanRunToAddress` | 运行到指定地址 |
| `ThreadPlanStepOverBreakpoint` | 跨过断点 |
| `ThreadPlanCallFunction` | 在目标进程中调用函数 |
| `ThreadPlanCallUserExpression` | 调用用户表达式 |
| `ThreadPlanSingleThreadTimeout` | 单线程超时控制 |

### 8.4 关键特性

- **Controlling Plans** — 可标记为"控制性"计划，在子计划导致的停止中存活（例如 step-over 期间命中断点）
- **Staleness Detection** — `IsPlanStale()` 检测不再相关的计划（如已步出原始范围）
- **Thread State Checkpoint** — 保存/恢复线程状态，用于调试器内部函数调用

## 九、断点子系统

### 9.1 架构

```
Breakpoint (用户设置的逻辑断点)
  ├── SearchFilter (在哪里搜索: 所有模块 / 特定模块 / 特定编译单元)
  ├── BreakpointResolver (如何解析: 按名称 / 按文件行号 / 按正则 / 按地址 / 脚本化)
  └── BreakpointLocationList
       └── BreakpointLocation (具体的物理断点位置)
            └── BreakpointSite (进程级断点站点，可能被多个 Location 共享)
```

### 9.2 设计要点

- **策略模式**：`SearchFilter` + `BreakpointResolver` 组合提供灵活的断点定位
- **逻辑/物理分离**：`Breakpoint` 是逻辑概念，可以有多个 `BreakpointLocation`（如内联函数、模板实例化）
- **选项层叠**：断点级和位置级都可以设置选项（enabled、condition、ignore count、callback），断点级优先
- **Resolver 类型**：`BreakpointResolverName`（按符号名）、`BreakpointResolverFileLine`（按源文件行）、`BreakpointResolverFileRegex`（按正则）、`BreakpointResolverAddress`（按地址）、`BreakpointResolverScripted`（脚本化）

## 十、命令解释器

### 10.1 架构

```
CommandInterpreter (中央调度器, ~3659 行)
  ├── 注册所有内置命令
  ├── 解析命令名（含别名和缩写）
  ├── 分派执行
  └── 处理 .lldbinit 脚本

CommandObject (所有命令的基类)
  ├── 定义选项解析、参数验证、补全、执行接口
  └── ~30 个命令实现文件

Options / OptionValue* (20+ 变体)
  OptionValueArch, OptionValueFileSpec, OptionValueFormat,
  OptionValueLanguage, OptionValueRegex, OptionValueUUID ...

CommandAlias — 用户定义的命令别名（支持参数替换）
```

### 10.2 命令覆盖

breakpoint, watchpoint, process, thread, frame, target, memory, register, source, expression, disassemble, settings, platform, log, type (formatters), language, plugin, scripting, stats, trace, GUI, DWIMPrint（智能打印）

## 十一、数据格式化器

source/DataFormatters/ 提供可定制的值显示：

### 三维格式化

| 维度 | 类 | 说明 |
|------|---|------|
| **Format** | `TypeFormat` | 原始格式（hex/decimal/binary/char...） |
| **Summary** | `TypeSummary` | 单行摘要字符串 |
| **Synthetic** | `TypeSynthetic` | 合成子元素（如展示 `std::vector` 的元素） |

### 内置格式化器

- **C++ libc++**：vector, map, list, string, optional, variant, tuple, span, queue, unordered_map, atomic, initializer_list, coroutines, bitset, valarray...
- **C++ libstdc++**：基本容器、tuple、unique_pointer
- **ObjC Foundation**：NSArray, NSDictionary, NSSet, NSString, NSError, NSException, NSIndexPath, CoreFoundation, CoreMedia

## 十二、脚本与绑定

### 12.1 SWIG 绑定

bindings/ 通过 SWIG 为所有 ~80+ SB API 类生成语言绑定：

- **Python** — 主要脚本语言，含 typemaps、安全类型转换、Pythonic 扩展（`__iter__`、`__len__`、`__str__`、属性访问器）
- **Lua** — 并行的 Lua 绑定支持
- ~130 个 `.i` 接口文档文件提供每个 SB 类的文档字符串和扩展方法

### 12.2 脚本集成

- `ScriptInterpreter` 抽象接口
- `embedded_interpreter.py` 作为嵌入式 Python 桥接
- 支持脚本化断点回调、命令、类型格式化器、线程计划

## 十三、核心设计模式总结

| 设计模式 | 应用场景 |
|----------|---------|
| **工厂 + 注册表** | `PluginManager` 对所有可扩展组件使用工厂回调 |
| **观察者 / Broadcaster-Listener** | Target, Process, Thread 继承 `Broadcaster`，通过 `Listener`/`Event` 传递事件 |
| **共享所有权** | 普遍使用 `shared_ptr`/`weak_ptr`（`TargetSP`, `ProcessSP` 等） |
| **属性系统** | `Properties`/`UserSettingsController` 继承链提供 Debugger → Target → Process → Thread 层级化设置 |
| **门面模式** | SB API 层包装复杂内部实现 |
| **责任链** | 断点选项级联（断点级 → 位置级），ThreadPlan 栈查询 |
| **策略模式** | 断点的 `SearchFilter` + `BreakpointResolver` 可插拔策略 |
| **状态机** | `StateType` 枚举驱动 Process 生命周期（Invalid → Connected → Launching → Stopped → Running → Exited） |
| **延迟求值** | `StackFrame` 使用标志位延迟解析（`RESOLVED_FRAME_CODE_ADDR`、`RESOLVED_VARIABLES` 等） |
| **计划栈** | `ThreadPlan` 栈式架构实现复杂的执行控制逻辑 |

## 十四、TypeSystem — 类型系统

`TypeSystemClang`（Plugins/TypeSystem/Clang/）是唯一的生产级类型系统实现，包装 Clang 的 `ASTContext`，负责：

- 表示 C/C++/ObjC 类型
- 桥接 DWARF 类型信息（通过 `DWARFASTParserClang`）到表达式求值
- 使调试器能够以完整保真度理解和操作程序类型

## 十五、工具生态

| 工具 | 位置 | 功能 |
|------|------|------|
| lldb | tools/driver/ | CLI 调试器前端 |
| `lldb-server` | tools/lldb-server/ | 调试服务器（gdbserver + platform） |
| `lldb-dap` | tools/lldb-dap/ | Debug Adapter Protocol 服务器（VS Code 集成） |
| `debugserver` | tools/debugserver/ | macOS 专用调试服务器 |
| `lldb-test` | tools/lldb-test/ | 测试工具 |
| `lldb-instr` | tools/lldb-instr/ | 插桩工具 |
| `lldb-fuzzer` | tools/lldb-fuzzer/ | 模糊测试 |

---

**总结**：LLDB 的设计体现了高度工程化的现代调试器架构——通过 **插件系统** 实现跨平台/跨语言/跨架构的可扩展性，通过 **SB API** 层实现稳定的外部接口，通过 **客户端-服务器模型** 实现本地/远程调试统一，通过 **Clang 深度集成** 提供强大的表达式求值，通过 **ThreadPlan 计划栈** 实现精确的执行控制。整个系统约有数十万行 C++ 代码，是 LLVM 生态中最复杂的子项目之一。