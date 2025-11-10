# .NET Runtime Internals & Architecture Guide
## A First Principles Approach for Experienced Developers

**Author**: Created for a 7+ year .NET developer
**Approach**: Top-down, starting from "dotnet build" and going deeper
**Philosophy**: Build understanding from basic terms to complex architectural patterns

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [The Big Picture: What Happens When You Press "Build & Run"](#the-big-picture)
3. [Part 1: The Build Process](#part-1-the-build-process)
4. [Part 2: The Execution Flow](#part-2-the-execution-flow)
5. [Part 3: Core Subsystems Deep Dive](#part-3-core-subsystems-deep-dive)
6. [Part 4: Advanced Concepts](#part-4-advanced-concepts)
7. [Appendix: Key Files Reference](#appendix-key-files-reference)

---

## Executive Summary

The .NET Runtime (CoreCLR) is a **complete, high-level virtual machine** designed to support multiple programming languages with:

- **Garbage Collection**: Automatic memory management
- **Type Safety**: Memory safety enforced at runtime
- **JIT Compilation**: Converting IL to native code on-demand
- **Multi-threading**: Thread-safe execution with GC coordination
- **Cross-platform**: Runs on Windows, Linux, macOS

**Primary Goal**: Make programming easy while maintaining performance and safety.

**Key Principle**: The CLR lives in its own "managed world" where it controls execution at a very fine level.

---

## The Big Picture: What Happens When You Press "Build & Run"

When you execute `dotnet build` and `dotnet run MyApp.dll`, here's the 10,000-foot view:

```
┌─────────────────────────────────────────────────────────────┐
│ 1. BUILD PHASE                                              │
│    - Compile C# → IL (Intermediate Language)               │
│    - Generate metadata (types, methods, fields)            │
│    - Produce .dll/.exe files                               │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. HOST STARTUP                                             │
│    - Native host (dotnet.exe) starts                        │
│    - Loads hostfxr.dll (framework resolver)                │
│    - Loads hostpolicy.dll (runtime policy)                 │
│    - Loads libcoreclr.so/.dll (THE RUNTIME)                │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. RUNTIME INITIALIZATION                                   │
│    - Start Execution Engine (EE)                           │
│    - Initialize GC, Threading, Type System                 │
│    - Load System.Private.CoreLib.dll                       │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. MANAGED EXECUTION                                        │
│    - Load your MyApp.dll                                   │
│    - Find Main() entry point                               │
│    - JIT compile methods as needed                         │
│    - Execute your code                                     │
└─────────────────────────────────────────────────────────────┘
```

**Now let's go deeper into each phase...**

---

## Part 1: The Build Process

### 1.1 Overview

When you run `dotnet build`, the .NET SDK orchestrates a multi-stage compilation:

**Build Entry Point**: `/home/user/runtime/eng/build.sh` (or `build.cmd` on Windows)

### 1.2 Compilation Stages

#### Stage 1: Native Runtime Compilation (CoreCLR)

**Location**: `src/coreclr/`
**Build System**: CMake
**Configuration**: `src/coreclr/CMakeLists.txt`

```bash
# What gets compiled:
src/coreclr/vm/          # Execution Engine (C++)
src/coreclr/gc/          # Garbage Collector (C++)
src/coreclr/jit/         # JIT Compiler (C++)
src/coreclr/dlls/mscoree/# Runtime exports

# Output:
artifacts/bin/coreclr/libcoreclr.so (Linux)
artifacts/bin/coreclr/coreclr.dll   (Windows)
```

**Key Functions Exported**:
- `coreclr_initialize()` - Initializes the runtime
- `coreclr_execute_assembly()` - Runs managed code
- `coreclr_shutdown()` - Shuts down the runtime

#### Stage 2: Native Host Compilation

**Location**: `src/native/corehost/`

The host is the native executable that bootstraps the runtime. It consists of four components:

```
1. apphost.exe/dotnet.exe
   └─ Entry point for applications
   └─ File: src/native/corehost/corehost.cpp::main()

2. hostfxr.dll (Framework Resolver)
   └─ Resolves which framework version to use
   └─ File: src/native/corehost/fxr/hostfxr.cpp

3. hostpolicy.dll (Runtime Policy)
   └─ Determines runtime configuration
   └─ Loads CoreCLR
   └─ File: src/native/corehost/hostpolicy/hostpolicy.cpp

4. libcoreclr.so/.dll (The Runtime)
   └─ The actual CLR implementation
```

#### Stage 3: Managed Libraries

**Location**: `src/libraries/`

```
System.Private.CoreLib/   # Core runtime types (Object, String, Int32)
System.Collections/       # Lists, Dictionaries, etc.
System.Net.Http/         # HTTP client
... hundreds more
```

#### Stage 4: Your Application

```csharp
// YourApp.cs
class Program {
    static void Main(string[] args) {
        Console.WriteLine("Hello World");
    }
}
```

**Compiled to**:

```
YourApp.dll
  ├─ IL Code (intermediate language)
  ├─ Metadata (type definitions)
  └─ Manifest (assembly references)
```

### 1.3 Build Artifacts

```
artifacts/
├── bin/
│   ├── coreclr/          # Runtime binaries
│   ├── libraries/        # Framework libraries
│   └── YourApp/          # Your compiled app
├── obj/                  # Build intermediates
└── packages/             # NuGet packages
```

---

## Part 2: The Execution Flow

When you run `dotnet YourApp.dll`, here's the **complete execution flow** with file references.

### 2.1 Native Host Entry Point

**File**: `src/native/corehost/corehost.cpp:310`

```cpp
int wmain(int argc, wchar_t* argv[]) {
    // argv[0] = "dotnet"
    // argv[1] = "YourApp.dll"

    trace::setup();
    return exe_start(argc, argv);
}
```

**What happens**:
1. Validates the executable path
2. Determines execution mode (apphost vs dotnet CLI)
3. Extracts application path from arguments

### 2.2 Framework Resolver (hostfxr)

**File**: `src/native/corehost/fxr/hostfxr.cpp:52`

```cpp
int hostfxr_main_startupinfo(
    int argc,
    const char** argv,
    const char* host_path,      // /usr/bin/dotnet
    const char* dotnet_root,    // /usr/lib/dotnet
    const char* app_path        // /path/to/YourApp.dll
) {
    // 1. Parse runtime config (YourApp.runtimeconfig.json)
    // 2. Resolve framework version
    // 3. Call into hostpolicy
    return fx_muxer_t::execute(...);
}
```

**Runtime Config Example** (`YourApp.runtimeconfig.json`):
```json
{
  "runtimeOptions": {
    "tfm": "net8.0",
    "framework": {
      "name": "Microsoft.NETCore.App",
      "version": "8.0.0"
    },
    "configProperties": {
      "System.GC.Server": true
    }
  }
}
```

### 2.3 Host Policy - Loading CoreCLR

**File**: `src/native/corehost/hostpolicy/hostpolicy.cpp:410`

```cpp
int corehost_main(int argc, const char** argv) {
    // STEP 1: Initialize arguments
    corehost_main_init(g_init, argc, argv, "corehost_main");

    // STEP 2: Create hostpolicy context
    // - Read .deps.json (dependency manifest)
    // - Build assembly probe paths
    // - Set up configuration properties
    create_hostpolicy_context(g_init, argc, argv, true);

    // STEP 3: Load libcoreclr.so/.dll
    create_coreclr();

    // STEP 4: Execute managed assembly
    return run_app(args.app_argc, args.app_argv);
}
```

**Configuration Properties Passed to CoreCLR**:
```
TRUSTED_PLATFORM_ASSEMBLIES      = /path/to/System.Runtime.dll;...
NATIVE_DLL_SEARCH_DIRECTORIES    = /usr/lib/dotnet/shared/...
APP_PATHS                        = /path/to/YourApp/
APP_NI_PATHS                     = (ReadyToRun paths)
PLATFORM_RESOURCE_ROOTS          = (Satellite assembly paths)
```

### 2.4 CoreCLR Initialization

**File**: `src/coreclr/dlls/mscoree/exports.cpp:233`

```cpp
int coreclr_initialize(
    const char* exePath,
    const char* appDomainFriendlyName,
    int propertyCount,
    const char** propertyKeys,
    const char** propertyValues,
    void** hostHandle,
    unsigned int* domainId
) {
    // 1. Platform Abstraction Layer initialization
    PAL_InitializeCoreCLR(exePath, g_coreclr_embedded);

    // 2. Initialize configuration knobs
    Configuration::InitializeConfigurationKnobs(
        propertyCount, keys, values
    );

    // 3. Create runtime host
    ICLRRuntimeHost4* host;
    CorHost2::CreateObject(&host);

    // 4. Start the Execution Engine
    host->Start();  // ← This calls EEStartup()

    // 5. Create AppDomain
    host->CreateAppDomainWithManager(...);

    return S_OK;
}
```

### 2.5 Execution Engine Startup

**File**: `src/coreclr/vm/ceemain.cpp:591`

This is the **most critical function** - it initializes the entire runtime!

```cpp
void EEStartupHelper() {
    // Set initialization flag
    g_fEEInit = true;

    // ═══════════════════════════════════════════════════════
    // PHASE 1: INFRASTRUCTURE & LOGGING (Lines 611-751)
    // ═══════════════════════════════════════════════════════

    GetSystemInfo(&g_SystemInfo);        // CPU info
    SString::Startup();                  // String utilities
    EEConfig::Setup();                   // Configuration

    // Initialize diagnostics
    EventPipe::Initialize();             // EventPipe tracing
    DiagnosticServer::Initialize();      // Diagnostic ports
    PerfMap::Initialize();               // Linux perf support

    // ═══════════════════════════════════════════════════════
    // PHASE 2: MEMORY & CODE MANAGEMENT (Lines 652-812)
    // ═══════════════════════════════════════════════════════

    ExecutableAllocator::StaticInitialize(FatalErrorHandler);
    UnwindInfoTable::Initialize();       // Stack unwinding
    StubManager::InitializeStubManagers(); // Method stubs
    PEImage::Startup();                  // PE file handling

    // JIT infrastructure
    JITInlineTrackingMap::StaticInitialize();
    CodeVersionManager::StaticInitialize();
    TieredCompilationManager::StaticInitialize();
    CallCountingManager::StaticInitialize();
    MethodTable::InitMethodDataCache();
    JitHost::Init();

    // ═══════════════════════════════════════════════════════
    // PHASE 3: GARBAGE COLLECTOR (Lines 812-948)
    // ═══════════════════════════════════════════════════════

    InitializeGarbageCollector();        // Create GC instance
    GCHandleUtilities::GetGCHandleManager()->Initialize();
    g_pGCHeap->Initialize();             // Heap setup
    SetGarbageCollectorFullyInitialized();

    // ═══════════════════════════════════════════════════════
    // PHASE 4: THREADING & DOMAINS (Lines 694-827)
    // ═══════════════════════════════════════════════════════

    InitThreadManager();                 // Thread infrastructure
    VirtualCallStubManager::InitStatic(); // Interface dispatch
    SystemDomain::Attach();              // System domain
    COMDelegate::Init();                 // Delegate support

    // ═══════════════════════════════════════════════════════
    // PHASE 5: JIT & DEBUGGING (Lines 831-874)
    // ═══════════════════════════════════════════════════════

    ExecutionManager::Init();            // Code manager
    InitializeDebugger();                // Debugger support
    ProfilingAPIUtility::InitializeProfiling();
    FinalizerThread::FinalizerThreadCreate();
    InitPreStubManager();                // Lazy JIT stubs

    // ═══════════════════════════════════════════════════════
    // PHASE 6: RUNTIME ENVIRONMENT (Lines 880-937)
    // ═══════════════════════════════════════════════════════

    InitJITAllocationHelpers();          // GC allocators
    InitJITWriteBarrierHelpers();        // Write barriers
    SyncBlockCache::Start();             // Object locking
    InitializeExceptionHandling();       // Exception filter

    SetupThread();                       // Create first thread

    // ═══════════════════════════════════════════════════════
    // PHASE 7: LOAD CORE LIBRARY (Lines 964-983)
    // ═══════════════════════════════════════════════════════

    Assembly::Initialize();
    SystemDomain::System()->Init();      // Load System.Private.CoreLib
    SystemDomain::System()->DefaultDomain()->LoadSystemAssemblies();
    SystemDomain::System()->DefaultDomain()->SetupSharedStatics();
    InitializeThreadStaticData();

    // Runtime is now ready!
    g_fEEStarted = TRUE;
}
```

**Timeline**: This entire initialization takes **~50-200ms** on a modern system.

### 2.6 Managed Code Execution

**File**: `src/coreclr/dlls/mscoree/exports.cpp:466`

```cpp
int coreclr_execute_assembly(
    void* hostHandle,
    unsigned int domainId,
    int argc,
    const char** argv,
    const char* managedAssemblyPath,  // "YourApp.dll"
    unsigned int* exitCode
) {
    // 1. Load assembly into AppDomain
    Assembly* pAssembly = LoadAssembly(managedAssemblyPath);

    // 2. Find entry point (Main method)
    MethodDesc* pMeth = pAssembly->GetEntryPoint();

    // 3. Create String[] args
    PTRARRAYREF args = CreateStringArray(argc, argv);

    // 4. Invoke Main(args)
    // ↓↓↓ YOUR CODE STARTS EXECUTING HERE! ↓↓↓
    pMeth->Invoke(args, &exitCode);

    return S_OK;
}
```

---

## Part 3: Core Subsystems Deep Dive

Now that we understand the startup flow, let's dive deep into each core subsystem.

### 3.1 Type System - Runtime Type Representation

The type system is how the runtime represents your C# types (classes, structs, interfaces) at runtime.

#### 3.1.1 The Three-Level Type Representation

```
┌─────────────────────────────────────────────────────────────┐
│                    YOUR C# CODE                             │
├─────────────────────────────────────────────────────────────┤
│ class Person {                                              │
│     private string name;                                    │
│     public int age;                                         │
│     public void SayHello() { ... }                         │
│ }                                                           │
└─────────────────────────────────────────────────────────────┘
                          │
                          ▼ COMPILED TO
┌─────────────────────────────────────────────────────────────┐
│                  RUNTIME REPRESENTATION                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────────────────────────────┐                 │
│  │    MethodTable (Hot Data)           │ ← Per instance   │
│  ├──────────────────────────────────────┤                 │
│  │ - Virtual method table (vtable)     │                 │
│  │ - Interface dispatch map            │                 │
│  │ - GC info (which fields are refs)   │                 │
│  │ - Instance size                     │                 │
│  │ - Flags (IsValueType, IsSealed)     │                 │
│  │ - Pointer to EEClass ────────────┐  │                 │
│  └──────────────────────────────────│──┘                 │
│                                      │                     │
│  ┌──────────────────────────────────▼──┐                 │
│  │    EEClass (Cold Data)              │ ← Shared        │
│  ├─────────────────────────────────────┤                 │
│  │ - Class attributes                  │                 │
│  │ - Field descriptors list            │                 │
│  │ - Method chunks (linked list)       │                 │
│  │ - Layout information                │                 │
│  │ - COM interop data                  │                 │
│  └─────────────────────────────────────┘                 │
│                                                             │
│  ┌─────────────────────────────────────┐                 │
│  │    MethodDesc (Method Data)         │ ← Per method    │
│  ├─────────────────────────────────────┤                 │
│  │ - Method token (metadata)           │                 │
│  │ - Flags (virtual, static, etc)      │                 │
│  │ - Code address (JIT compiled)       │                 │
│  │ - Method classification             │                 │
│  └─────────────────────────────────────┘                 │
│                                                             │
│  ┌─────────────────────────────────────┐                 │
│  │    FieldDesc (Field Data)           │ ← Per field     │
│  ├─────────────────────────────────────┤                 │
│  │ - Field token (metadata)            │                 │
│  │ - Offset in instance                │                 │
│  │ - Field type                        │                 │
│  │ - Flags (static, literal, etc)      │                 │
│  └─────────────────────────────────────┘                 │
└─────────────────────────────────────────────────────────────┘
```

#### 3.1.2 MethodTable Details

**File**: `src/coreclr/vm/methodtable.h`

```cpp
class MethodTable {
    // ════════════════════════════════════════════════
    // HEADER (First few fields)
    // ════════════════════════════════════════════════
    WORD    m_wFlags;           // Type flags
    WORD    m_wNumInterfaces;   // Number of interfaces
    DWORD   m_BaseSize;         // Instance size in bytes

    // ════════════════════════════════════════════════
    // VTABLE (Variable length)
    // ════════════════════════════════════════════════
    // Array of method slots for virtual dispatch
    MethodDesc* m_Vtable[...];

    // ════════════════════════════════════════════════
    // INTERFACE MAP
    // ════════════════════════════════════════════════
    // How this type implements interfaces
    InterfaceInfo m_InterfaceMap[m_wNumInterfaces];

    // ════════════════════════════════════════════════
    // GENERICS INFO (for List<T>)
    // ════════════════════════════════════════════════
    TypeHandle m_GenericArgs[...];
};
```

**Key Point**: Every object on the heap has a pointer to its MethodTable as the first field!

```
┌─────────────────────────────┐
│  Person object on heap      │
├─────────────────────────────┤
│ → MethodTable* (8 bytes)    │ ← Points to Person's MethodTable
│   name field (8 bytes)      │ ← Reference to string
│   age field (4 bytes)       │ ← Int32 value
│   (padding 4 bytes)         │
└─────────────────────────────┘
Total: 24 bytes
```

#### 3.1.3 Generic Types

For generics like `List<T>`, the runtime creates **separate MethodTables** for each instantiation:

```
List<int>     → MethodTable for List<int>    (optimized for value types)
List<string>  → MethodTable for List<string> (uses GC references)
List<Person>  → MethodTable for List<Person> (shares code with List<string>)
```

**Reference Type Sharing**: `List<string>` and `List<Person>` share the same native code because all reference types are the same size (pointer).

**File**: `src/coreclr/vm/generics.cpp`

### 3.2 JIT Compilation - Converting IL to Native Code

When a method is called for the first time, it needs to be compiled from IL to native code. This is the JIT compiler's job.

#### 3.2.1 JIT Compilation Phases

**File**: `src/coreclr/jit/compphases.h`

```
┌─────────────────────────────────────────────────────────────┐
│                    IL BYTECODE (Input)                      │
├─────────────────────────────────────────────────────────────┤
│ ldarg.0                                                     │
│ ldstr "Hello"                                               │
│ call Console.WriteLine                                      │
│ ret                                                         │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ PHASE 1: IMPORT & PARSE                                     │
├─────────────────────────────────────────────────────────────┤
│ - Read IL bytecode                                          │
│ - Build Abstract Syntax Tree (GenTree nodes)               │
│ - Resolve tokens (types, methods, fields)                  │
│ - Inline small methods                                      │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ PHASE 2: OPTIMIZATION (SSA Form)                           │
├─────────────────────────────────────────────────────────────┤
│ - Build Static Single Assignment (SSA)                     │
│ - Value numbering (eliminate redundant calculations)       │
│ - Constant folding (evaluate constants at compile time)    │
│ - Dead code elimination                                     │
│ - Loop optimizations                                        │
│ - Assertion propagation                                     │
│ - Bounds check elimination                                  │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ PHASE 3: LOWERING                                           │
├─────────────────────────────────────────────────────────────┤
│ - Decompose high-level operations                          │
│ - Platform-specific transformations                         │
│ - Insert GC write barriers                                  │
│ - Handle calling conventions                                │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ PHASE 4: REGISTER ALLOCATION                                │
├─────────────────────────────────────────────────────────────┤
│ - Linear scan register allocator                           │
│ - Assign variables to registers                            │
│ - Insert spills/reloads when needed                        │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ PHASE 5: CODE GENERATION                                    │
├─────────────────────────────────────────────────────────────┤
│ - Emit native instructions (x64, ARM64, etc.)              │
│ - Generate GC info tables                                   │
│ - Generate exception handling tables                        │
│ - Generate debug info                                       │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                NATIVE CODE (Output)                         │
├─────────────────────────────────────────────────────────────┤
│ mov rcx, [rbp-8]      ; Load 'this'                        │
│ lea rdx, [Hello]      ; Load string                        │
│ call Console.WriteLine ; Call method                        │
│ ret                    ; Return                             │
└─────────────────────────────────────────────────────────────┘
```

**Compilation Time**:
- Simple method: ~100-500 microseconds
- Complex method with optimization: ~1-10 milliseconds

#### 3.2.2 Tiered Compilation

To balance startup time and throughput, .NET uses **Tiered Compilation**.

**File**: `src/coreclr/vm/tieredcompilation.h`

```
┌─────────────────────────────────────────────────────────────┐
│ METHOD FIRST CALLED                                         │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ TIER 0 (Quick JIT)                                          │
├─────────────────────────────────────────────────────────────┤
│ - Minimal optimization                                      │
│ - Fast compilation (~100µs)                                 │
│ - Insert call counters                                      │
│ - Collect branch statistics                                 │
│                                                             │
│ Method runs with Tier 0 code...                            │
│ Call counter: 1... 2... 3... 30!                           │
└──────────────────────┬──────────────────────────────────────┘
                       │ Threshold reached
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ BACKGROUND RECOMPILATION                                    │
├─────────────────────────────────────────────────────────────┤
│ - Queue method for Tier 1 compilation                      │
│ - Background thread picks up work                          │
│ - App keeps running with Tier 0 code                       │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ TIER 1 (Optimized JIT)                                      │
├─────────────────────────────────────────────────────────────┤
│ - Full optimization pipeline                                │
│ - Use collected profile data                               │
│ - Devirtualization based on observed types                 │
│ - Guarded devirtualization                                  │
│ - Slower compilation (~1-10ms)                              │
│                                                             │
│ When ready: Patch method entry point → Tier 1 code         │
└─────────────────────────────────────────────────────────────┘
```

**Example**:
```csharp
public void ProcessData(IProcessor processor) {
    processor.Process();  // Virtual call
}
```

- **Tier 0**: Always uses virtual dispatch
- **Tier 1**: If 99% of calls use `FastProcessor`, generate:
  ```asm
  ; Guarded devirtualization
  cmp [rcx], FastProcessor::MethodTable
  jne SlowPath
  call FastProcessor::Process  ; Direct call!
  jmp Done
SlowPath:
  call [rcx+vtable_offset]     ; Virtual call
Done:
  ```

#### 3.2.3 On Stack Replacement (OSR)

**Problem**: Long-running method stuck in Tier 0 (e.g., tight loop)

**Solution**: Replace Tier 0 code with Tier 1 **while method is still executing**

**File**: `src/coreclr/vm/osr.cpp`

```csharp
public long Calculate() {
    long sum = 0;
    for (int i = 0; i < 1_000_000_000; i++) {  // ← Loop runs for seconds
        sum += i;
    }
    return sum;
}
```

**OSR Process**:
1. Tier 0 code inserted with patchpoints in loops
2. After N iterations, trigger OSR
3. Runtime creates new stack frame with Tier 1 code
4. Transfers local variables to new frame
5. Continues execution in Tier 1

### 3.3 Garbage Collection - Automatic Memory Management

The GC is responsible for automatically freeing memory that's no longer in use.

**File**: `docs/design/coreclr/botr/garbage-collection.md`

#### 3.3.1 Generational GC

**Key Insight**: Most objects die young ("generational hypothesis")

```
┌─────────────────────────────────────────────────────────────┐
│                    GC HEAP LAYOUT                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────────────────────────────┐                 │
│  │ Gen 0 (Youngest, < 1MB typically)    │                 │
│  │ - New allocations go here            │                 │
│  │ - Collected VERY frequently          │                 │
│  │ - Collection takes ~1ms              │                 │
│  └──────────────────────────────────────┘                 │
│         │ Survivors promoted ↓                             │
│  ┌──────────────────────────────────────┐                 │
│  │ Gen 1 (Middle-age, ~10MB)            │                 │
│  │ - Survived 1 collection              │                 │
│  │ - Collected less frequently          │                 │
│  │ - Collection takes ~5ms              │                 │
│  └──────────────────────────────────────┘                 │
│         │ Survivors promoted ↓                             │
│  ┌──────────────────────────────────────┐                 │
│  │ Gen 2 (Old objects, GBs)             │                 │
│  │ - Survived multiple collections      │                 │
│  │ - Collected rarely                   │                 │
│  │ - Collection takes ~50-500ms         │                 │
│  └──────────────────────────────────────┘                 │
│                                                             │
│  ┌──────────────────────────────────────┐                 │
│  │ Large Object Heap (LOH)              │                 │
│  │ - Objects >= 85,000 bytes            │                 │
│  │ - Not compacted (just swept)         │                 │
│  └──────────────────────────────────────┘                 │
└─────────────────────────────────────────────────────────────┘
```

#### 3.3.2 GC Modes

**Workstation GC** (default for client apps):
- Single GC thread
- Optimized for low latency
- Smaller heap segments

**Server GC** (default for server apps):
- Multiple GC threads (one per CPU)
- Optimized for throughput
- Larger heap segments
- Better for multi-core servers

**Configuration**:
```json
{
  "configProperties": {
    "System.GC.Server": true,
    "System.GC.Concurrent": true
  }
}
```

#### 3.3.3 GC Collection Process

**File**: `src/coreclr/gc/gc.cpp`

```
┌─────────────────────────────────────────────────────────────┐
│ PHASE 1: SUSPENSION                                         │
├─────────────────────────────────────────────────────────────┤
│ - Suspend all managed threads                              │
│ - Threads must reach GC-safe points                        │
│ - Takes ~0.1-1ms                                           │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ PHASE 2: MARK                                               │
├─────────────────────────────────────────────────────────────┤
│ 1. Start from GC ROOTS:                                    │
│    - Stack variables                                        │
│    - Static fields                                          │
│    - GC handles                                             │
│    - Finalizer queue                                        │
│                                                             │
│ 2. Mark object as "live"                                   │
│ 3. Recursively mark all objects it references              │
│                                                             │
│ Example:                                                    │
│   Stack → Person → name (string) → char[]                  │
│     ✓      ✓         ✓              ✓                      │
│   All marked as live                                        │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ PHASE 3: PLAN                                               │
├─────────────────────────────────────────────────────────────┤
│ - Decide which objects to compact                          │
│ - Calculate new addresses                                   │
│ - Determine relocation offsets                             │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ PHASE 4: RELOCATE                                           │
├─────────────────────────────────────────────────────────────┤
│ - Update all pointers to moved objects                     │
│ - Fix references in stacks, statics, objects               │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ PHASE 5: COMPACT                                            │
├─────────────────────────────────────────────────────────────┤
│ - Move objects to their new locations                      │
│ - Free space at end of generation                          │
│                                                             │
│ Before:  [Obj1][DEAD][Obj2][DEAD][DEAD][Obj3]             │
│ After:   [Obj1][Obj2][Obj3][-----FREE SPACE-----]         │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│ PHASE 6: RESUME                                             │
├─────────────────────────────────────────────────────────────┤
│ - Resume all managed threads                               │
│ - Continue execution                                        │
└─────────────────────────────────────────────────────────────┘
```

#### 3.3.4 Write Barriers

**Problem**: Gen 2 object references Gen 0 object. If we only collect Gen 0, how do we know about this reference?

**Solution**: Card Table + Write Barriers

**File**: `src/coreclr/gc/gc.cpp:2500` (WriteBarrier helpers)

```
Every time you write a reference field:
    obj.field = value;

The JIT inserts a write barrier:
    obj.field = value;
    if (IsObjInEphemeralSegment(value)) {
        SetCardTable(obj);  // Mark card as "dirty"
    }
```

**Card Table**:
- Byte array dividing heap into 4KB cards
- Each byte: 0 = clean, 1 = dirty (has cross-gen reference)
- During Gen 0 GC, scan all dirty cards for roots

### 3.4 Threading & GC Coordination

The threading system must coordinate with GC to prevent "GC holes" (dangling pointers).

**File**: `src/coreclr/vm/threads.h`

#### 3.4.1 Cooperative vs Preemptive Mode

Every managed thread is in one of two modes:

```
┌─────────────────────────────────────────────────────────────┐
│ COOPERATIVE MODE (m_fPreemptiveGCDisabled = 1)             │
├─────────────────────────────────────────────────────────────┤
│ Thread is running managed code                             │
│ Thread CANNOT be suspended arbitrarily                     │
│ Thread must reach GC-safe point to allow GC                │
│                                                             │
│ GC-safe points:                                             │
│ - Method calls                                              │
│ - Backward branches (loops)                                 │
│ - Return from methods                                       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ PREEMPTIVE MODE (m_fPreemptiveGCDisabled = 0)              │
├─────────────────────────────────────────────────────────────┤
│ Thread is running unmanaged code (P/Invoke, native)       │
│ Thread CAN be suspended anytime                            │
│ Thread must NOT access GC objects                          │
│                                                             │
│ When entering managed code:                                 │
│ - Check if GC is pending                                    │
│ - If yes, wait for GC to complete                          │
│ - Switch to cooperative mode                                │
└─────────────────────────────────────────────────────────────┘
```

**Example**:
```csharp
public void DoWork() {
    // ← In COOPERATIVE mode
    string s = "Hello";

    // ← Calling native code
    NativeLib.DoSomething();
    // Before call: switch to PREEMPTIVE mode
    // After call: switch back to COOPERATIVE mode

    Console.WriteLine(s);  // ← In COOPERATIVE mode
}
```

#### 3.4.2 Suspending the Runtime for GC

**File**: `src/coreclr/vm/threadsuspend.cpp`

```
Thread 1: Needs memory, triggers GC
│
├─ Set g_TrapReturningThreads flag
│
├─ FOR EACH managed thread:
│  │
│  ├─ If thread in PREEMPTIVE mode:
│  │  └─ Already safe, no action needed
│  │
│  └─ If thread in COOPERATIVE mode:
│     ├─ Set suspension request
│     └─ Wait for thread to reach GC-safe point
│
└─ When all threads safe:
   └─ Perform GC
   └─ Clear g_TrapReturningThreads
   └─ Resume all threads
```

### 3.5 Assembly Loading

**File**: `src/coreclr/vm/assembly.cpp`

#### 3.5.1 Assembly Structure

```
┌─────────────────────────────────────────────────────────────┐
│ ASSEMBLY (Deployment Unit)                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌────────────────────────────────────┐                    │
│  │ PEAssembly (Physical File)         │                    │
│  │ - PE image in memory                │                    │
│  │ - Metadata tables                   │                    │
│  │ - IL bytecode                       │                    │
│  └────────────────────────────────────┘                    │
│           │                                                  │
│           ▼                                                  │
│  ┌────────────────────────────────────┐                    │
│  │ Module (Logical Unit)              │                    │
│  │ - Type definitions                  │                    │
│  │ - Method bodies                     │                    │
│  │ - Resources                         │                    │
│  └────────────────────────────────────┘                    │
│           │                                                  │
│           ▼                                                  │
│  ┌────────────────────────────────────┐                    │
│  │ ClassLoader                        │                    │
│  │ - Loads types on demand             │                    │
│  │ - Builds MethodTable/EEClass        │                    │
│  └────────────────────────────────────┘                    │
└─────────────────────────────────────────────────────────────┘
```

#### 3.5.2 Assembly Identity

**File**: `src/coreclr/binder/inc/assemblyname.hpp`

```
Assembly Identity = {
    SimpleName:      "System.Collections"
    Version:         4.0.0.0
    Culture:         neutral
    PublicKeyToken:  b77a5c561934e089
    Architecture:    x64
}
```

**Strong Name**: Assemblies can be signed with a public key to ensure authenticity.

#### 3.5.3 Loading Process

```
1. Application requests type:
   Type t = typeof(List<int>);

2. Runtime checks if assembly loaded:
   - Search AssemblyLoadContext
   - If not found, trigger load

3. Assembly Binding:
   - Check TRUSTED_PLATFORM_ASSEMBLIES first (framework)
   - Check application directory
   - Check probing paths
   - Check NuGet package cache

4. Load PE Image:
   - Memory-map file
   - Validate PE format
   - Check digital signature if strong-named

5. Create Module:
   - Parse metadata
   - Validate IL integrity
   - Build type table

6. Type Loading (on-demand):
   - When List<int> needed:
     - ClassLoader::LoadTypeHandleFor()
     - MethodTableBuilder::BuildMethodTableThrowing()
     - Create MethodTable + EEClass
     - JIT compile methods as called
```

---

## Part 4: Advanced Concepts

### 4.1 Exception Handling

**File**: `src/coreclr/vm/exceptionhandling.cpp`

```csharp
try {
    DoSomething();
}
catch (InvalidOperationException ex) {
    Handle(ex);
}
finally {
    Cleanup();
}
```

**Runtime Implementation**:

1. **Exception Tables**: Each method has exception handling clauses in metadata
   ```
   Method: DoWork
   Try Block: IL_0000 to IL_0020
   Catch (InvalidOperationException): IL_0021 to IL_0030
   Finally: IL_0031 to IL_0040
   ```

2. **Throwing Exception**:
   ```cpp
   // throw new InvalidOperationException()
   - Allocate exception object
   - Call DispatchManagedException()
   - Unwind stack looking for handlers
   ```

3. **Stack Unwinding**:
   ```
   Current frame → Check for handler
                   No? → Unwind to caller
   Caller frame  → Check for handler
                   No? → Unwind to caller
   ...
   Main frame    → Check for handler
                   No? → Unhandled exception
   ```

4. **Two-Pass Exception Handling**:
   - **Pass 1**: Search for handler (don't execute finally)
   - **Pass 2**: Execute finally blocks, run catch handler

### 4.2 Interop (P/Invoke)

**File**: `src/coreclr/vm/dllimport.cpp`

```csharp
[DllImport("kernel32.dll")]
static extern bool GetComputerName(
    StringBuilder buffer,
    ref int size
);
```

**What happens**:

1. **Compile Time**:
   - Mark method with mcPInvoke classification
   - Store DLL name and function name in metadata

2. **First Call**:
   - Load native DLL (LoadLibrary/dlopen)
   - Resolve function address (GetProcAddress/dlsym)
   - Generate marshaling stub

3. **Marshaling Stub**:
   ```
   - Switch to preemptive mode (allow GC)
   - Convert StringBuilder → char*
   - Call native function
   - Convert char* → StringBuilder
   - Switch to cooperative mode
   - Return
   ```

4. **Marshaling Rules**:
   ```
   C# Type          → Native Type
   ────────────────────────────────
   int              → int32_t
   string           → LPWSTR (allocated/copied)
   StringBuilder    → LPWSTR (in-place)
   bool             → BOOL (4 bytes)
   byte[]           → pinned pointer
   ```

### 4.3 Delegates & Events

**File**: `src/coreclr/vm/comdelegate.cpp`

```csharp
delegate void MyDelegate(string message);

MyDelegate del = Console.WriteLine;
del("Hello");
```

**Runtime Implementation**:

```
System.MulticastDelegate instance:
├─ _target: object (or null for static)
├─ _methodPtr: native code pointer
├─ _invocationList: Delegate[] (for multicast)
└─ MethodBase: reflection info
```

**Invocation**:
```
del.Invoke("Hello")
  ↓
1. Check if multicast (_invocationList != null)
   - Yes: Iterate and invoke each delegate
   - No: Direct call

2. Call _methodPtr:
   if (_target != null)
       _methodPtr(_target, "Hello")  // Instance method
   else
       _methodPtr("Hello")            // Static method
```

### 4.4 Reflection

**File**: `src/coreclr/vm/reflectioninvocation.cpp`

```csharp
Type t = typeof(Person);
MethodInfo method = t.GetMethod("SayHello");
Person p = new Person();
method.Invoke(p, null);
```

**Under the hood**:

1. **Type.GetMethod()**:
   - Search MethodTable for method
   - Create RuntimeMethodInfo wrapper
   - Cache in reflection cache

2. **MethodInfo.Invoke()**:
   ```
   Option 1: Interpreted invocation (slow)
   - Marshal arguments
   - Call interpreter
   - Marshal return value

   Option 2: Dynamic stub (fast)
   - Generate native stub via Reflection.Emit
   - Cache stub for future calls
   - Direct call through stub
   ```

### 4.5 Async/Await

```csharp
public async Task<string> DownloadAsync(string url) {
    HttpClient client = new();
    string result = await client.GetStringAsync(url);
    return result;
}
```

**Compiler Transformation** (state machine):

```csharp
[CompilerGenerated]
struct <DownloadAsync>d__1 : IAsyncStateMachine {
    int <>1__state;
    AsyncTaskMethodBuilder<string> <>t__builder;
    string url;
    HttpClient <client>5__1;
    TaskAwaiter<string> <>u__1;

    void MoveNext() {
        switch (<>1__state) {
            case 0:  // Initial state
                <client>5__1 = new HttpClient();
                <>u__1 = <client>5__1.GetStringAsync(url).GetAwaiter();
                if (!<>u__1.IsCompleted) {
                    <>1__state = 1;
                    <>t__builder.AwaitUnsafeOnCompleted(ref <>u__1, ref this);
                    return;
                }
                goto case 1;

            case 1:  // Resume after await
                string result = <>u__1.GetResult();
                <>1__state = -2;
                <>t__builder.SetResult(result);
                break;
        }
    }
}
```

**Runtime Execution**:
1. Call `DownloadAsync()` → Creates state machine → Returns Task
2. Start executing state machine
3. Hit `await` → Task not complete → Register continuation → Return
4. When task completes → Thread pool thread calls `MoveNext()` → Resume

---

## Appendix: Key Files Reference

### Build System
| File | Purpose |
|------|---------|
| `/home/user/runtime/eng/build.sh` | Main build orchestrator |
| `/home/user/runtime/src/coreclr/CMakeLists.txt` | CoreCLR CMake config |

### Host System
| File | Purpose |
|------|---------|
| `src/native/corehost/corehost.cpp` | Native host entry point |
| `src/native/corehost/fxr/hostfxr.cpp` | Framework resolver |
| `src/native/corehost/hostpolicy/hostpolicy.cpp` | Runtime policy & loader |

### Runtime Initialization
| File | Purpose |
|------|---------|
| `src/coreclr/dlls/mscoree/exports.cpp` | CoreCLR exported functions |
| `src/coreclr/vm/ceemain.cpp` | Execution engine startup |
| `src/coreclr/vm/corhost.cpp` | Runtime host interface |

### Type System
| File | Purpose |
|------|---------|
| `src/coreclr/vm/methodtable.h` | Hot type data structure |
| `src/coreclr/vm/class.h` | Cold type data (EEClass) |
| `src/coreclr/vm/method.hpp` | Method descriptor |
| `src/coreclr/vm/field.h` | Field descriptor |

### JIT Compiler
| File | Purpose |
|------|---------|
| `src/coreclr/jit/compiler.h` | Main JIT compiler |
| `src/coreclr/jit/compphases.h` | Compilation phases |
| `src/coreclr/vm/tieredcompilation.h` | Tiered compilation manager |

### Garbage Collection
| File | Purpose |
|------|---------|
| `src/coreclr/gc/gc.cpp` | GC implementation (1.9MB!) |
| `src/coreclr/gc/gcinterface.h` | GC-to-EE interface |
| `docs/design/coreclr/botr/garbage-collection.md` | GC design doc |

### Threading
| File | Purpose |
|------|---------|
| `src/coreclr/vm/threads.h` | Thread management |
| `src/coreclr/vm/threadsuspend.cpp` | GC suspension logic |

### Assembly Loading
| File | Purpose |
|------|---------|
| `src/coreclr/vm/assembly.cpp` | Assembly lifecycle |
| `src/coreclr/vm/ceeload.cpp` | Module loading |
| `src/coreclr/binder/` | Assembly binding |

### Documentation
| File | Purpose |
|------|---------|
| `docs/design/coreclr/botr/intro-to-clr.md` | CLR introduction |
| `docs/design/coreclr/botr/type-system.md` | Type system design |
| `docs/design/coreclr/botr/ryujit-overview.md` | JIT overview |

---

## Next Steps: How to Use This Guide

1. **Start Experimenting**:
   - Set breakpoints in `ceemain.cpp::EEStartupHelper()`
   - Watch the runtime initialize

2. **Read the BOTR**:
   - Book of the Runtime: `docs/design/coreclr/botr/`
   - Start with `intro-to-clr.md`

3. **Explore Source**:
   - Pick a subsystem (GC, JIT, Type System)
   - Read the header files first
   - Then dive into implementation

4. **Build & Debug**:
   ```bash
   ./build.sh -subset clr -c Debug
   ```

5. **Contribute**:
   - Find an issue on GitHub
   - Make a change
   - Submit a PR

---

## Conclusion

The .NET Runtime is a sophisticated piece of engineering with:

- **~2 million lines of C++ code** (CoreCLR)
- **Decades of optimization** for performance
- **Support for dozens of architectures**
- **Compatibility with millions of applications**

Understanding its internals makes you a better .NET developer. You'll:
- Write more performant code
- Understand GC behavior
- Debug deeper issues
- Appreciate the abstraction

**Remember**: The runtime's goal is to **make programming easy**. Every complex mechanism exists to provide a simple, safe, and fast experience for developers.

Happy exploring!
