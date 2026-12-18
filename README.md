# Engineering Roadmaps and Samples

Free samples of my paid study material, plus the full engineering roadmaps that map what to study, in which order, and why. The roadmaps are free and complete as maps. The paid material adds the explanation of the internal mechanism, executable labs, measured benchmarks, exercises with answer keys, and guided projects.

## Free samples

Download the first pages and judge the material before buying anything.

* **Roadmap Premium, Module 1: JVM Internals and Concurrency** (sample, 7 of 29 pages): bytecode and JIT, the Java Memory Model, happens-before, volatile, monitors, CAS, false sharing, and Virtual Threads pinning, with executable Java 21 labs and measured benchmarks.
  [Download the free sample (PDF)](samples/amostra-modulo-01-jvm-internals.pdf)
  * Full Module 1, JVM Internals and Concurrency (R$ 29.90): [Buy on Kiwify](https://kiwify.app/3ob3HLV)
  * Module 2, GC and Memory (R$ 29.90): [Buy on Kiwify](https://kiwify.app/Ps4uojC)
  * Module 3, Observability and Performance (R$ 29.90): [Buy on Kiwify](https://kiwify.app/CiJ8Qby)
  * JVM core bundle, all three modules plus the 8 to 12 week study track and lab code (R$ 59.90): [Buy on Kiwify](https://kiwify.app/zL8mZee)
* **equals and hashCode in Java** (sample, 7 of 28 pages): identity versus equality, the equals and hashCode contracts, and HashMap internals.
  [Download the free sample (PDF)](samples/amostra-java-equals-hashcode.pdf) · [Full booklet](https://kiwify.app/9MXGv8J)
* **Pointers in C** (sample, 6 of 20 pages): memory as an array of bytes, addresses, pointer arithmetic, and the classic mistakes.
  [Download the free sample (PDF)](samples/amostra-c-ponteiros.pdf) · [Full booklet](https://kiwify.app/xSaTUiA)
* Both booklets together: [Micro-booklets bundle](https://kiwify.app/alpmgrc)

The samples are in Brazilian Portuguese, like the full material.

---

# Systems & JVM Engineering Roadmap

A structured roadmap for progressing from low-level JVM knowledge into systems programming, runtime engineering, high-performance networking, compiler construction, observability, and distributed systems.

The goal is not merely to learn how to use these technologies, but to understand **why they work, how they are implemented, how they fail, and how to measure them**.

---

# Index

* [0. Foundations](#0-foundations)
* [1. JVM Internals, Runtime & Concurrency](#1-jvm-internals-runtime--concurrency)
* [2. JVM Memory Management & Garbage Collection](#2-jvm-memory-management--garbage-collection)
* [3. JVM Compilation, Bytecode & Class Loading](#3-jvm-compilation-bytecode--class-loading)
* [4. JVM Observability & Performance Engineering](#4-jvm-observability--performance-engineering)
* [5. Linux Systems Programming](#5-linux-systems-programming)
* [6. Linux Kernel, Memory & Process Internals](#6-linux-kernel-memory--process-internals)
* [7. High-Performance Networking](#7-high-performance-networking)
* [8. eBPF, XDP & Kernel Observability](#8-ebpf-xdp--kernel-observability)
* [9. Compilers, Parsers & Language Engineering](#9-compilers-parsers--language-engineering)
* [10. LLVM, JITs & Native Code Generation](#10-llvm-jits--native-code-generation)
* [11. Build Systems & Tooling Engineering](#11-build-systems--tooling-engineering)
* [12. Distributed Systems](#12-distributed-systems)
* [13. Storage Engines & Data Systems](#13-storage-engines--data-systems)
* [14. High-Throughput Server Architecture](#14-high-throughput-server-architecture)
* [15. Performance Methodology](#15-performance-methodology)
* [16. Security, Isolation & Runtime Boundaries](#16-security-isolation--runtime-boundaries)
* [17. Research & Academic Material](#17-research--academic-material)
* [18. Practical Projects](#18-practical-projects)
* [19. Progressive Roadmap](#19-progressive-roadmap)
* [20. Reference Library](#20-reference-library)

---

# 0. Foundations

Before going deep into the JVM or Linux kernel, the following concepts should be understood at the machine level.

## Core Topics

### Computer Architecture

* CPU pipelines
* Superscalar execution
* Out-of-order execution
* Instruction-level parallelism
* Branch prediction
* Speculative execution
* CPU caches
* Cache coherence
* MESI and related protocols
* NUMA
* Memory barriers
* Atomic instructions
* SIMD
* TLBs
* Page tables
* Virtual memory
* Interrupts
* DMA
* Memory-mapped I/O

### Low-Level Programming

* C
* C++
* Assembly
* ABI
* Calling conventions
* Stack frames
* Register allocation
* ELF
* Linkers
* Dynamic linking
* Symbol tables
* DWARF
* Position-independent code
* Shared libraries
* Static linking

### Essential References

* [Computer Systems: A Programmer's Perspective](https://csapp.cs.cmu.edu/)
* [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
* [Intel Software Developer Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
* [AMD64 Architecture Programmer's Manual](https://www.amd.com/en/support/tech-docs)
* [Linux man-pages](https://man7.org/linux/man-pages/)
* [The Linux Programming Interface](https://man7.org/tlpi/)

---

# 1. JVM Internals, Runtime & Concurrency

The JVM should be treated as a runtime system, not simply as the implementation behind the Java language.

## Core Topics

### JVM Architecture

* Class loading
* Linking
* Verification
* Resolution
* Initialization
* Runtime data areas
* Heap
* Java stacks
* PC registers
* Native method stacks
* Method area
* Runtime constant pool
* Frames
* Operand stacks
* Local variable arrays

### Java Memory Model

* Happens-before
* Program order
* Synchronization order
* Data races
* Visibility
* Safe publication
* Final field semantics
* `volatile`
* Atomic operations
* CAS
* Memory ordering
* Acquire/release semantics
* Sequential consistency
* False sharing
* Cache-line contention

Study:

* `synchronized`
* `volatile`
* `VarHandle`
* `AtomicInteger`
* `AtomicLong`
* `AtomicReference`
* `Unsafe`

### Concurrency

* Platform threads
* Thread pools
* ForkJoinPool
* Work stealing
* Lock-free algorithms
* Wait-free algorithms
* MPMC queues
* SPSC queues
* Ring buffers
* Semaphores
* Latches
* Barriers
* Condition variables
* Thread parking

### Project Loom

* Virtual Threads
* Continuations
* Mount/unmount
* Carrier threads
* Scheduler
* Pinning
* Blocking I/O
* Structured concurrency
* Scoped values

### Native Interoperability and Off-Heap Memory

Study both the legacy and modern approaches:

* JNI
* `java.lang.foreign`
* Foreign Function & Memory API
* JEP 454
* `Arena`
* `MemorySegment`
* `MemoryLayout`
* `ValueLayout`
* `Linker`
* `SymbolLookup`
* Native function descriptors
* Downcalls
* Upcalls
* Native memory lifetime
* Confined, shared, and automatic arenas
* Bounds checking
* Temporal safety
* Alignment
* Native ABI compatibility
* Interoperability with C libraries
* Off-heap buffers
* Native allocation and deallocation

The FFM API is the modern Java 21+ approach for calling native functions and managing foreign memory, while JNI remains important for existing libraries, VM integrations, and cases requiring lower-level control.

Primary references:

* [Project Loom](https://wiki.openjdk.org/display/loom/Main)
* [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444)
* [JEP 454 — Foreign Function & Memory API](https://openjdk.org/jeps/454)
* [Structured Concurrency](https://openjdk.org/jeps/505)
* [OpenJDK JEP Index](https://openjdk.org/jeps/0)

---

# 2. JVM Memory Management & Garbage Collection

Understand GC as a set of algorithms operating on a managed heap rather than as a "background cleanup thread".

## Memory Fundamentals

* Object headers
* Object layout
* Alignment
* Compressed OOPs
* Compressed class pointers
* TLABs
* Allocation paths
* Escape analysis
* Scalar replacement
* Object promotion
* Heap regions
* Remembered sets
* Card tables
* Write barriers
* Read barriers
* Load barriers
* Store barriers
* Direct buffers
* Native memory associated with Java objects
* Cleaner-based resource reclamation
* Explicit off-heap lifetime management

## Garbage Collectors

### Serial GC

Understand:

* Mark
* Sweep
* Compact
* Generational collection

### Parallel GC

Study:

* Throughput optimization
* Parallel young collection
* Old generation collection

### G1

Study:

* Regions
* Eden
* Survivor
* Old regions
* Humongous regions
* Card tables
* Remembered sets
* Concurrent marking
* Mixed collections
* Evacuation
* Pause prediction
* IHOP

Reference:

* [G1 GC documentation](https://www.oracle.com/java/technologies/g1gc.html)

### ZGC

Study:

* Concurrent collection
* Colored pointers
* Load barriers
* Store barriers
* Relocation
* Remapping
* Generational ZGC
* Remembered sets
* Allocation stalls

References:

* [JEP 439 — Generational ZGC](https://openjdk.org/jeps/439)
* [HotSpot GC Tuning Guide](https://docs.oracle.com/en/java/javase/25/gctuning/)

### Shenandoah

Study:

* Concurrent evacuation
* Brooks pointers
* Load reference barriers
* SATB
* Generational Shenandoah
* Degenerated collections
* Full collections

Reference:

* [JEP 404 — Generational Shenandoah](https://openjdk.org/jeps/404)

## GC Diagnostics

* GC logs
* Unified logging
* Allocation rate
* Promotion rate
* Live-set size
* GC CPU overhead
* Pause distributions
* Allocation stalls
* Safepoints
* Safepoint bias
* Direct buffer usage
* Cleaner activity
* Native memory pressure
* Heap usage versus process resident memory

---

# 3. JVM Compilation, Bytecode & Class Loading

This section connects Java source code to machine instructions.

## Class Files

Study:

* Magic number
* Version
* Constant pool
* Access flags
* Fields
* Methods
* Attributes
* StackMapTable
* Bootstrap methods
* `invokedynamic`
* Method handles
* Method types

Reference:

* [Java Virtual Machine Specification](https://docs.oracle.com/javase/specs/jvms/se21/html/)

## Bytecode

Learn every major category:

* Load/store
* Constants
* Arithmetic
* Conversion
* Comparison
* Branching
* Method invocation
* Object creation
* Field access
* Array operations
* Synchronization
* Exception handling

Tools:

* `javap`
* ASM
* Byte Buddy
* JFR
* `jcmd`
* `jstack`
* `jmap`

References:

* [ASM](https://asm.ow2.io/)
* [Byte Buddy](https://github.com/raphw/byte-buddy)

## Class Loading

Study:

* Bootstrap ClassLoader
* Platform ClassLoader
* Application ClassLoader
* Custom ClassLoaders
* Parent delegation
* Class identity
* Linkage errors
* Class unloading
* Metaspace
* Hidden classes
* Dynamic class generation

Advanced:

* Agents
* `java.lang.instrument`
* JVMTI
* JDWP
* JDI

---

# 4. JVM Observability & Performance Engineering

A systems engineer should be able to explain a performance problem using measurements rather than intuition.

## JVM Diagnostics

* `jcmd`
* `jstack`
* `jmap`
* `jinfo`
* `jstat`
* `jhsdb`
* JFR
* JMC
* Async-profiler
* Native Memory Tracking
* `-XX:NativeMemoryTracking=summary`
* `-XX:NativeMemoryTracking=detail`
* `jcmd <pid> VM.native_memory summary`
* `jcmd <pid> VM.native_memory detail`
* `jcmd <pid> VM.native_memory baseline`
* `jcmd <pid> VM.native_memory summary.diff`

### Native Memory Tracking

Study NMT as a first-class diagnostic tool for memory outside the Java heap.

Analyze:

* Java Heap
* Class
* Thread
* Code
* GC
* Compiler
* Internal
* Symbol
* Native Memory Tracking
* Arena Chunk
* Module
* Metaspace
* Shared class space
* Serviceability
* Unknown native allocations

Understand:

* NMT startup configuration
* Summary versus detail mode
* Baselines and diffs
* NMT overhead
* NMT limitations
* Memory committed versus reserved
* Correlation with RSS
* Correlation with `/proc/<pid>/smaps`
* Correlation with `/proc/<pid>/status`
* Correlation with cgroup memory metrics
* Why NMT does not replace native heap profilers
* Why JNI, direct buffers, and third-party native libraries may require additional tooling

Example workflow:

```text
Start JVM with NMT
        ↓
Capture baseline
        ↓
Run workload
        ↓
Capture summary.diff
        ↓
Compare with RSS and smaps
        ↓
Profile native allocations
        ↓
Identify ownership and lifetime
```

### Java Flight Recorder

Study:

* Allocation events
* CPU samples
* Lock contention
* Thread activity
* GC
* Safepoints
* I/O
* Exceptions
* JVM configuration
* Custom events
* Native memory-related events
* Direct buffer activity
* JNI and native call boundaries where observable

Reference:

* [JDK Flight Recorder](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/module-summary.html)

## Profiling

Learn the difference between:

* CPU profiling
* Allocation profiling
* Wall-clock profiling
* Lock profiling
* Off-CPU profiling
* Async profiling
* Sampling
* Instrumentation
* Native heap profiling
* Allocation stack traces
* Leak detection
* RSS analysis
* Virtual memory analysis

Tools and techniques:

* `perf`
* `heaptrack`
* Valgrind Massif
* AddressSanitizer
* LeakSanitizer
* `mtrace`
* `malloc_info`
* `mallinfo2`
* `LD_PRELOAD` allocation interposition
* eBPF allocation tracing
* `/proc/<pid>/maps`
* `/proc/<pid>/smaps`
* `/proc/<pid>/smaps_rollup`

## Performance Metrics

Always reason about:

* Throughput
* Latency
* P50
* P90
* P95
* P99
* P99.9
* Tail latency
* CPU utilization
* Memory bandwidth
* Allocation rate
* GC pressure
* Native allocation rate
* Resident set size
* Virtual memory size
* Committed memory
* Reserved memory
* Context switching
* Syscalls

---

# 5. Linux Systems Programming

## Process Management

* `fork`
* `execve`
* `wait`
* `clone`
* `clone3`
* `pidfd`
* Signals
* Process groups
* Sessions
* Daemons

## File Descriptors

Understand:

* File descriptors
* Open file descriptions
* `dup`
* `dup2`
* `fcntl`
* Pipes
* FIFOs
* `eventfd`
* `timerfd`
* `signalfd`

## I/O

* Blocking I/O
* Non-blocking I/O
* `select`
* `poll`
* `epoll`
* Edge-triggered vs level-triggered
* `io_uring`
* `splice`
* `sendfile`
* `mmap`

Reference:

* [epoll(7)](https://man7.org/linux/man-pages/man7/epoll.7.html)
* [epoll_ctl(2)](https://man7.org/linux/man-pages/man2/epoll_ctl.2.html)
* [The Linux Programming Interface](https://man7.org/tlpi/)

---

# 6. Linux Kernel, Memory & Process Internals

## Virtual Memory

Study:

* Page tables
* Page faults
* Demand paging
* Copy-on-write
* `mmap`
* Anonymous mappings
* File-backed mappings
* Huge pages
* Transparent Huge Pages
* TLB
* NUMA
* Memory reclaim
* Page cache
* Swap
* Memory overcommit
* `madvise`
* `mlock`
* `mprotect`
* Guard pages
* Memory accounting
* RSS versus virtual size
* Private dirty pages
* Shared clean pages
* Anonymous memory
* File-backed memory

## Native Memory Allocators

Understand how native allocators affect JVM and process memory behavior.

### glibc ptmalloc

Study:

* Arenas
* Per-thread arenas
* Bins
* Fastbins
* Tcache
* Top chunk
* `brk`
* `mmap`
* Fragmentation
* Trimming
* `mallopt`
* `malloc_info`
* `mallinfo2`
* Thread contention
* RSS retention

### jemalloc

Study:

* Arenas
* Size classes
* Runs
* Extents
* Thread caches
* Decay
* Purging
* Fragmentation
* Profiling
* `mallctl`
* Heap profiling
* Background purging

### mimalloc

Study:

* Per-thread heaps
* Segments
* Pages
* Free lists
* Abandoned pages
* Secure mode
* Statistics
* Huge pages
* Fragmentation behavior

### Allocator Comparison

Compare jemalloc, mimalloc, and glibc ptmalloc using:

* Allocation throughput
* Free throughput
* Multithreaded scalability
* Fragmentation
* RSS retention
* Virtual memory reservation
* Tail latency
* Small-object behavior
* Large-object behavior
* Cross-thread frees
* NUMA behavior
* Memory reclamation
* Profiling support

Use controlled experiments with:

* Native C/C++ programs
* JNI libraries
* Java direct buffers
* FFM `Arena` and `MemorySegment`
* `LD_PRELOAD`
* Container memory limits
* cgroup memory pressure

Important distinction:

* NMT reports JVM-tracked native categories.
* Native allocators manage process memory underneath libraries and runtimes.
* `/proc`, allocator profilers, eBPF, and native heap tools are required to explain all off-heap growth.
* A process can show stable Java heap usage while RSS grows because of direct buffers, JNI allocations, allocator fragmentation, thread stacks, code cache, mapped files, or native libraries.

## Kernel Scheduling

Study:

* Scheduler
* Run queues
* Context switching
* CFS
* Real-time scheduling
* CPU affinity
* NUMA affinity
* Priority inversion
* Wakeups
* Scheduler latency

## IPC

* Shared memory
* Unix domain sockets
* Pipes
* FIFOs
* `eventfd`
* POSIX IPC
* Futexes

## Namespaces

Study:

* PID namespaces
* Network namespaces
* Mount namespaces
* User namespaces
* IPC namespaces
* UTS namespaces
* Cgroup namespaces

## Cgroups

Learn:

* CPU limits
* Memory limits
* I/O controls
* CPU accounting
* Pressure Stall Information
* Resource isolation
* OOM behavior
* Memory events
* `memory.current`
* `memory.stat`
* `memory.events`

## Kernel Tracing

* ftrace
* tracepoints
* kprobes
* uprobes
* perf
* tracefs
* sched events
* allocator-related probes
* page-fault tracing
* reclaim tracing
* mmap and munmap tracing

Reference:

* [Linux ftrace documentation](https://docs.kernel.org/trace/ftrace.html)

---

# 7. High-Performance Networking

## Networking Fundamentals

Understand the complete path:

```text
Application
    ↓
Socket API
    ↓
System Call
    ↓
Socket Layer
    ↓
TCP/UDP
    ↓
IP
    ↓
qdisc
    ↓
NIC driver
    ↓
DMA
    ↓
NIC
```

## TCP

Study:

* Three-way handshake
* Congestion control
* Slow start
* RTT
* RTO
* Retransmission
* SACK
* Window scaling
* Receive buffers
* Send buffers
* Connection queues
* SYN backlog
* Accept queue
* TIME_WAIT
* Keepalive
* TCP segmentation offload

## UDP

Study:

* Datagram semantics
* Packet loss
* Jitter
* Ordering
* Application-level retransmission
* Congestion control
* Multicast

## Socket Performance

* `SO_REUSEPORT`
* `TCP_NODELAY`
* `SO_RCVBUF`
* `SO_SNDBUF`
* `TCP_CORK`
* `MSG_ZEROCOPY`
* `sendfile`
* `splice`

## HTTP

Understand the implementation consequences of:

* HTTP/1.1
* HTTP/2
* HTTP/3
* QUIC
* Header compression
* Multiplexing
* Flow control
* Connection reuse
* Backpressure

---

# 8. eBPF, XDP & Kernel Observability

eBPF should be studied as a programmable execution and observability layer inside Linux.

## eBPF Fundamentals

* BPF bytecode
* Verifier
* Maps
* Helpers
* Tail calls
* Program types
* CO-RE
* BTF
* libbpf
* BPF skeletons
* Ring buffers
* Perf buffers
* BPF timers
* Per-CPU maps
* Map pinning

Reference:

* [eBPF Documentation](https://docs.ebpf.io/)

## Attach Points

Study:

* Tracepoints
* Kprobes
* Uprobes
* Raw tracepoints
* TC
* XDP
* cgroup hooks
* LSM
* Socket filters

## XDP

Learn:

* Driver mode
* Generic mode
* Native XDP
* Packet parsing
* Redirect
* AF_XDP
* Load balancing
* DDoS mitigation
* Packet filtering
* XDP metadata
* XDP redirect maps
* `cpumap`
* `devmap`
* `xskmap`

## AF_XDP / XSK Zero-Copy

Study AF_XDP as the userspace packet-processing path that connects XDP with high-rate packet handling.

Understand:

* AF_XDP sockets
* XSK
* UMEM
* UMEM frame layout
* UMEM chunks
* Fill ring
* Completion ring
* RX ring
* TX ring
* Producer and consumer indices
* Descriptor ownership
* Frame recycling
* `xskmap`
* Queue affinity
* RSS
* Per-CPU packet processing
* Copy mode versus zero-copy mode
* Driver support for zero-copy
* NIC queue configuration
* Busy polling
* Need for pinned memory and correct buffer lifecycle
* Interaction with DMA
* Packet drops caused by ring exhaustion
* Backpressure between kernel and userspace

The core zero-copy path is:

```text
NIC
    ↓
DMA
    ↓
UMEM
    ↓
RX Ring
    ↓
AF_XDP Socket
    ↓
Userspace Packet Processor
    ↓
TX Ring
    ↓
Completion Ring
    ↓
UMEM Frame Reuse
```

Compare:

```text
Traditional Socket
    ↓
Kernel socket buffers
    ↓
Userspace copy
```

with:

```text
XDP + AF_XDP Zero-Copy
    ↓
NIC DMA directly into UMEM
    ↓
Userspace consumes descriptors
```

Important limitations:

* Zero-copy depends on NIC driver support.
* AF_XDP is queue-oriented and requires careful CPU and queue affinity.
* UMEM ownership must be managed correctly.
* Ring starvation and frame leaks can silently reduce throughput.
* Zero-copy reduces copying overhead but does not eliminate parsing, synchronization, cache, DMA, or memory-ordering costs.

## Projects

Build:

1. syscall tracer
2. process latency tracer
3. TCP connection tracer
4. DNS latency tracer
5. HTTP latency tracer
6. TCP retransmission detector
7. scheduler latency profiler
8. network packet counter
9. XDP packet filter
10. AF_XDP packet counter using UMEM rings
11. AF_XDP zero-copy packet forwarder
12. userspace dashboard for BPF metrics

---

# 9. Compilers, Parsers & Language Engineering

## Lexing

Study:

* Tokens
* Lexemes
* Regular languages
* DFA
* NFA
* Lexer generators
* Lookahead
* Error recovery

## Parsing

Learn:

* Recursive descent
* Operator precedence
* LL
* LL(k)
* LR
* LALR
* LR(k)
* Pratt parsing
* Ambiguity
* Left recursion
* Error recovery

References:

* [Crafting Interpreters](https://craftinginterpreters.com/)
* [ANTLR](https://www.antlr.org/)
* [JavaCC](https://javacc.github.io/javacc/)

## AST

Study:

* AST design
* Visitors
* Pattern matching
* Tree rewrites
* Constant folding
* Symbol tables
* Scope resolution

## Semantic Analysis

Implement:

* Name resolution
* Type checking
* Type inference
* Generic constraints
* Overload resolution
* Lifetime analysis
* Escape analysis

## Intermediate Representations

Understand:

* AST
* HIR
* MIR
* SSA
* CFG
* TAC
* Bytecode
* LLVM IR

---

# 10. LLVM, JITs & Native Code Generation

## LLVM Fundamentals

Study:

* LLVM IR
* Basic blocks
* SSA
* PHI nodes
* Passes
* Optimization pipelines
* Target lowering
* Register allocation
* Machine IR

Reference:

* [LLVM Documentation](https://llvm.org/docs/)
* [My First Language Frontend with LLVM](https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/)
* [LLVM Kaleidoscope Tutorial](https://llvm.org/docs/tutorial/index.html)

The official tutorial progressively implements:

```text
Lexer
 ↓
Parser
 ↓
AST
 ↓
LLVM IR
 ↓
Optimizer
 ↓
JIT
 ↓
Object Code
 ↓
Debug Information
```

## JIT Compilation

Study:

* Interpreter
* Baseline compiler
* Optimizing compiler
* Runtime profiling
* Hot code detection
* OSR
* Deoptimization
* Inline caches
* Speculative optimization

## HotSpot Compiler

Study:

* C1
* C2
* Tiered compilation
* Inlining
* Escape analysis
* Loop optimizations
* Intrinsics
* Vectorization
* Deoptimization
* OSR

Reference:

* [OpenJDK HotSpot](https://wiki.openjdk.org/display/HotSpot)

---

# 11. Build Systems & Tooling Engineering

## Maven

Study:

* Lifecycle
* Plugins
* Mojos
* Goals
* Class realms
* Dependency resolution
* Artifact resolution
* Profiles
* Multi-module builds
* Plugin descriptors
* Build extensions

Reference:

* [Maven Plugin Development](https://maven.apache.org/guides/plugin/guide-java-plugin-development.html)

Projects:

* custom compiler plugin
* source overlay plugin
* bytecode analysis plugin
* code generation plugin
* artifact transformer
* dependency analyzer

## Gradle

Study:

* Plugins
* Tasks
* Configuration phase
* Execution phase
* Lazy configuration
* Build cache
* Configuration cache
* Build services
* Worker API

Reference:

* [Gradle Custom Plugins](https://docs.gradle.org/current/userguide/custom_plugins.html)

## Build Tool Internals

Advanced:

* Incremental compilation
* Dependency graphs
* Artifact graphs
* Build caching
* Parallel execution
* Remote execution
* Reproducible builds
* Hermetic builds

---

# 12. Distributed Systems

## Fundamentals

Study:

* Nodes
* Processes
* Networks
* Partial failure
* Message loss
* Duplication
* Reordering
* Network partitions
* Clock drift
* Crash failures
* Byzantine failures

## Consistency Models

Learn:

* Linearizability
* Sequential consistency
* Causal consistency
* Eventual consistency
* Session guarantees
* Read-your-writes
* Monotonic reads
* Serializable transactions

## Replication

* Primary/backup
* Multi-primary
* Leaderless replication
* Quorum systems
* Read quorum
* Write quorum
* Conflict resolution

## Consensus

Study deeply:

* Paxos
* Raft
* Leader election
* Log replication
* Terms
* Commit index
* Snapshotting
* Membership changes

References:

* [Raft](https://raft.github.io/)
* [Designing Data-Intensive Applications](https://dataintensive.net/)
* [Distributed Systems for Fun and Profit](https://book.mixu.net/distsys/)
* [MIT 6.5840 Distributed Systems](https://pdos.csail.mit.edu/6.824/)

## Logical Time

* Lamport clocks
* Vector clocks
* Hybrid logical clocks
* Physical clock synchronization
* NTP
* Clock uncertainty

---

# 13. Storage Engines & Data Systems

Understanding distributed systems requires understanding how data is physically stored.

## Storage Fundamentals

* SSDs
* HDDs
* NVMe
* IOPS
* Queue depth
* fsync
* write amplification
* read amplification
* cache locality

## Storage Engines

Study:

### B-Tree

* Pages
* Splits
* Merges
* Buffering
* Indexes

### LSM Tree

* Memtables
* WAL
* SSTables
* Compaction
* Bloom filters
* Tombstones
* Leveling
* Tiering

## WAL

Understand:

```text
Client
 ↓
WAL
 ↓
Memtable
 ↓
Flush
 ↓
SSTable
 ↓
Compaction
```

## Database Internals

Study:

* Transactions
* MVCC
* Isolation
* Locks
* Deadlocks
* Query planning
* Query optimization
* Buffer pool
* Checkpointing
* Recovery

---

# 14. High-Throughput Server Architecture

## Connection Layer

Study:

* Accept loops
* Connection pooling
* Keep-alive
* Epoll
* io_uring
* Event loops
* Worker threads
* Virtual threads
* AF_XDP for specialized packet-processing paths
* Kernel bypass trade-offs

## Concurrency Models

Compare:

```text
Thread-per-request
        vs
Event loop
        vs
Async callbacks
        vs
Virtual threads
        vs
Hybrid architecture
        vs
Userspace packet processing
```

Understand their:

* CPU overhead
* Memory footprint
* Tail latency
* Complexity
* Debuggability
* Backpressure characteristics
* Kernel interaction
* Copying behavior
* Failure modes

## Streaming

Study:

* Chunked transfer
* HTTP byte ranges
* Partial reads
* Backpressure
* Buffer reuse
* Zero-copy
* Kernel page cache
* Direct I/O
* CDN architectures

## Load Balancing

* Round robin
* Least connections
* Consistent hashing
* Power of two choices
* L4 load balancing
* L7 load balancing
* Connection affinity
* XDP load balancing
* RSS and queue-aware distribution

---

# 15. Performance Methodology

The most important skill in systems engineering is the ability to turn:

> "It is slow"

into:

> "The bottleneck is X, measured under Y workload, and optimization Z changes metric M by N."

## Performance Workflow

```text
Hypothesis
    ↓
Benchmark
    ↓
Measure
    ↓
Profile
    ↓
Identify Bottleneck
    ↓
Optimize
    ↓
Benchmark Again
    ↓
Validate Regression
```

## Tools

### Linux

* `perf`
* `strace`
* `ltrace`
* `bpftrace`
* `bpftool`
* `ftrace`
* `sar`
* `vmstat`
* `iostat`
* `pidstat`
* `ss`
* `ethtool`
* `tcpdump`
* Wireshark
* `numactl`
* `taskset`
* `slabtop`
* `pmap`
* `smem`
* `numastat`

### JVM

* JFR
* JMC
* async-profiler
* `jcmd`
* `jstack`
* `jmap`
* `jhsdb`
* Native Memory Tracking
* `VM.native_memory`

### Native Memory

* jemalloc profiling
* mimalloc statistics
* glibc `malloc_info`
* glibc `mallinfo2`
* `heaptrack`
* Valgrind Massif
* AddressSanitizer
* LeakSanitizer
* `perf mem`
* eBPF allocation tracing

### Benchmarking

* JMH
* `wrk`
* `wrk2`
* `iperf3`
* `netperf`
* `fio`
* `stress-ng`
* custom AF_XDP packet generators
* `pktgen`
* MoonGen
* TRex

## Concepts

Study deeply:

* Amdahl's Law
* Little's Law
* Queueing theory
* Service time
* Arrival rate
* Utilization
* Saturation
* Tail latency
* Coordinated omission
* Warm-up
* Steady-state measurements
* Memory fragmentation
* Allocation churn
* RSS growth
* Page faults
* Cache misses
* Branch misses
* NUMA locality
* Packet drops
* Ring exhaustion
* DMA pressure

Reference:

* [Brendan Gregg — Systems Performance](https://www.brendangregg.com/systems-performance-2nd-edition-book.html)
* [Brendan Gregg — Linux Performance](https://www.brendangregg.com/linuxperf.html)

---

# 16. Security, Isolation & Runtime Boundaries

Systems engineers should understand not only execution, but also trust boundaries.

## Linux Security

Study:

* Linux capabilities
* seccomp
* namespaces
* cgroups
* SELinux
* AppArmor
* LSM
* ASLR
* DEP/NX
* stack canaries
* PIE
* RELRO

## JVM Security

Study:

* Class loader boundaries
* Module system
* Reflection
* Method handles
* Deserialization risks
* Native library loading
* JNI
* Foreign Function & Memory API
* JEP 454
* `Arena`
* `MemorySegment`
* `MemoryLayout`
* `Linker`
* Native symbol lookup
* Downcalls
* Upcalls
* Native memory lifetime
* Bounds and temporal safety
* ABI boundaries
* Security implications of loading native code
* Security boundaries

The FFM API should be studied alongside JNI:

* JNI represents the established native interoperability mechanism.
* FFM provides a more explicit and safer model for foreign memory and native calls.
* `Arena` defines lifetime and ownership.
* `MemorySegment` represents bounded foreign memory.
* `Linker` connects Java code to native functions.
* Both approaches require careful validation of native pointers, layouts, lifetimes, and ABI assumptions.

## Container Internals

Understand Docker from the kernel perspective:

```text
Docker
  ↓
OCI runtime
  ↓
Namespaces
  ↓
cgroups
  ↓
overlay filesystem
  ↓
Linux kernel
```

## Native Isolation Boundaries

Study:

* JNI library boundaries
* FFM library boundaries
* `dlopen`
* `dlsym`
* Symbol visibility
* ABI compatibility
* Native crash propagation
* Signal handling
* Seccomp restrictions
* Memory limits for off-heap allocations
* cgroup OOM behavior
* Sandboxing native plugins

---

# 17. Research & Academic Material

## Operating Systems

* [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/)
* [The Linux Programming Interface](https://man7.org/tlpi/)
* [Linux Kernel Documentation](https://docs.kernel.org/)

## Distributed Systems

* [Raft](https://raft.github.io/)
* [DDIA](https://dataintensive.net/)
* [MIT Distributed Systems](https://pdos.csail.mit.edu/6.824/)
* [Jepsen](https://jepsen.io/)

## Compilers

* [Crafting Interpreters](https://craftinginterpreters.com/)
* [LLVM Documentation](https://llvm.org/docs/)
* [LLVM Language Reference](https://llvm.org/docs/LangRef.html)
* [ANTLR](https://www.antlr.org/)
* [Engineering a Compiler](https://www.elsevier.com/books/engineering-a-compiler/cooper/978-0-12-815412-0)

## JVM

* [JVM Specification](https://docs.oracle.com/javase/specs/jvms/se21/html/)
* [OpenJDK JEP Index](https://openjdk.org/jeps/0)
* [HotSpot Wiki](https://wiki.openjdk.org/display/HotSpot)
* [Project Loom](https://wiki.openjdk.org/display/loom/Main)
* [Inside Java](https://inside.java/)
* [OpenJDK GitHub](https://github.com/openjdk/jdk)
* [JEP 454 — Foreign Function & Memory API](https://openjdk.org/jeps/454)

## Native Memory and Allocators

* [jemalloc](https://jemalloc.net/)
* [jemalloc GitHub](https://github.com/jemalloc/jemalloc)
* [mimalloc](https://microsoft.github.io/mimalloc/)
* [mimalloc GitHub](https://github.com/microsoft/mimalloc)
* [glibc malloc documentation](https://sourceware.org/glibc/wiki/MallocInternals)
* [GNU C Library](https://www.gnu.org/software/libc/)

## eBPF and XDP

* [eBPF Documentation](https://docs.ebpf.io/)
* [Linux XDP Documentation](https://docs.kernel.org/networking/af_xdp.html)
* [AF_XDP Documentation](https://docs.kernel.org/networking/af_xdp.html)
* [libbpf](https://github.com/libbpf/libbpf)
* [xdp-tools](https://github.com/xdp-project/xdp-tools)

## Papers

* [Papers We Love](https://github.com/papers-we-love/papers-we-love)
* [Free Programming Books](https://ebookfoundation.github.io/free-programming-books-search/)

---

# 18. Practical Projects

The roadmap should be implementation-driven.

Reading alone is insufficient.

## Level 1 — Runtime Fundamentals

### Project 1 — Mini JVM

Implement:

* Class file parser
* Constant pool
* Method table
* Operand stack
* Local variables
* Basic bytecode interpreter

Support:

```text
iconst
iload
istore
iadd
isub
imul
idiv
if
goto
invoke
return
```

---

## Level 2 — Concurrency

### Project 2 — Lock-Free Queue

Implement:

* SPSC queue
* MPSC queue
* MPMC queue
* CAS
* memory ordering
* false-sharing mitigation

Benchmark against:

* `ArrayBlockingQueue`
* `ConcurrentLinkedQueue`
* custom implementation

---

## Level 3 — Linux

### Project 3 — Epoll Web Server

Implement in C:

```text
socket
bind
listen
accept
epoll
read
write
close
```

Then add:

* HTTP parser
* keep-alive
* static files
* thread pool
* metrics
* `/proc` memory diagnostics
* RSS and virtual memory reporting

---

## Level 4 — io_uring

Rewrite the server using:

* submission queues
* completion queues
* asynchronous accept
* asynchronous read/write
* registered buffers

Compare against epoll.

---

## Level 5 — Native Memory Diagnostics

### Project 5 — JVM Off-Heap Memory Lab

Build a Java application that compares:

* Java heap allocations
* Direct `ByteBuffer`
* FFM `Arena`
* FFM `MemorySegment`
* JNI allocations
* Native allocations from a shared library

Run it with:

```text
-XX:NativeMemoryTracking=detail
```

Collect:

* `jcmd <pid> VM.native_memory summary`
* `jcmd <pid> VM.native_memory detail`
* `jcmd <pid> VM.native_memory baseline`
* `jcmd <pid> VM.native_memory summary.diff`
* `/proc/<pid>/status`
* `/proc/<pid>/smaps_rollup`
* JFR
* async-profiler
* native allocator statistics

Explain the difference between:

* Java heap
* committed native memory
* reserved native memory
* RSS
* direct memory
* JNI memory
* allocator fragmentation
* mapped memory
* thread stacks

---

## Level 6 — Native Allocator Comparison

### Project 6 — Allocator Benchmark

Implement a multithreaded native allocation benchmark and run it with:

* glibc ptmalloc
* jemalloc
* mimalloc

Measure:

* Allocation throughput
* Free throughput
* RSS
* Virtual memory
* Fragmentation
* Cross-thread frees
* Tail latency
* Memory reclamation
* Behavior under cgroup limits

Use:

```text
LD_PRELOAD
```

where appropriate, and compare allocator-specific profiling facilities.

Then invoke the benchmark through:

* JNI
* FFM `Linker`
* FFM `Arena`
* FFM `MemorySegment`

---

## Level 7 — eBPF

Create a tracing system that records:

```text
process
PID
syscall
latency
CPU
timestamp
return code
```

Display it as:

```text
PID | SYSCALL | AVG | P99 | MAX
```

---

## Level 8 — XDP and AF_XDP

### Project 8 — AF_XDP Zero-Copy Packet Processor

Build an XDP and AF_XDP application that:

* Attaches an XDP program
* Creates an AF_XDP socket
* Allocates UMEM
* Configures fill, completion, RX, and TX rings
* Receives packets through the RX ring
* Recycles UMEM frames
* Optionally transmits packets through the TX ring
* Compares copy mode and zero-copy mode
* Measures packet rate, drops, latency, and CPU usage

Measure:

* Packets per second
* Drops
* Ring exhaustion
* UMEM frame reuse
* CPU cycles per packet
* Cache misses
* Queue affinity
* RSS distribution
* Copy versus zero-copy performance

---

## Level 9 — Compiler

Build a programming language:

```text
source
 ↓
lexer
 ↓
parser
 ↓
AST
 ↓
semantic analysis
 ↓
IR
 ↓
optimizer
 ↓
machine code
```

Start with an interpreter.

Then add LLVM.

---

## Level 10 — JIT

Add:

* bytecode interpreter
* profiling
* hot method detection
* JIT compilation
* deoptimization

---

## Level 11 — Storage Engine

Build:

```text
PUT
GET
DELETE
SCAN
```

Internally:

```text
WAL
 ↓
Memtable
 ↓
SSTable
 ↓
Compaction
```

Then add:

* Bloom filters
* snapshots
* checksums
* crash recovery

---

## Level 12 — Distributed Storage

Take the storage engine and add:

* replication
* leader election
* Raft
* log replication
* snapshots
* membership changes

---

## Level 13 — High-Performance Platform

Combine everything:

```text
                ┌─────────────┐
                │   Clients   │
                └──────┬──────┘
                       │
                ┌──────▼──────┐
                │ L4 / L7 LB  │
                └──────┬──────┘
                       │
             ┌─────────▼─────────┐
             │ High Perf Server  │
             │ JVM / Native      │
             └─────────┬─────────┘
                       │
          ┌────────────┼────────────┐
          │            │            │
        Cache       Storage      Stream
          │            │            │
          └────────────┼────────────┘
                       │
                ┌──────▼──────┐
                │ Distributed │
                │   Storage   │
                └─────────────┘
```

Observe the entire system using:

* JFR
* Native Memory Tracking
* perf
* eBPF
* ftrace
* Prometheus
* OpenTelemetry
* allocator-specific profilers
* `/proc`
* cgroup memory metrics

---

# 19. Progressive Roadmap

## Phase 0 — Machine Fundamentals

Study:

* C
* Assembly
* CPU architecture
* Memory hierarchy
* ELF
* ABI
* OS fundamentals
* Native allocation basics
* `malloc` and `free`
* `mmap` and `brk`

Goal:

Understand what a process actually is and how it obtains memory.

---

## Phase 1 — Linux Systems

Study:

* Processes
* Threads
* Files
* Sockets
* Signals
* Virtual memory
* IPC
* epoll
* `/proc`
* cgroups
* native memory allocators

Goal:

Build a Linux server without depending on a framework and explain its process memory.

---

## Phase 2 — JVM Internals

Study:

* JVM specification
* Class files
* Bytecode
* Class loading
* JMM
* GC
* JIT
* JNI
* FFM API
* `Arena`
* `MemorySegment`
* `Linker`

Goal:

Understand what the JVM does with Java code and how it crosses the native boundary.

---

## Phase 3 — JVM Performance

Study:

* JFR
* async-profiler
* GC logs
* Safepoints
* JIT diagnostics
* CPU profiling
* Native Memory Tracking
* Direct buffers
* JNI allocations
* FFM allocations
* RSS and `smaps`
* jemalloc, mimalloc, and ptmalloc behavior

Goal:

Diagnose real JVM performance and off-heap memory problems.

---

## Phase 4 — Networking

Study:

* TCP
* UDP
* epoll
* io_uring
* zero-copy
* HTTP/2
* HTTP/3
* QUIC
* DMA
* NIC queues
* RSS

Goal:

Build high-concurrency network services and understand the path from socket to NIC.

---

## Phase 5 — Kernel Observability

Study:

* perf
* ftrace
* eBPF
* BPF CO-RE
* XDP
* AF_XDP
* UMEM
* XSK rings
* zero-copy packet processing

Goal:

Trace problems that cannot be explained from userspace alone and build high-rate packet-processing paths.

---

## Phase 6 — Compilers

Study:

* Lexers
* Parsers
* ASTs
* Type systems
* SSA
* IR
* LLVM
* JITs

Goal:

Build a complete language implementation.

---

## Phase 7 — Distributed Systems

Study:

* Replication
* Consensus
* Clocks
* Consistency
* Transactions
* Failure handling

Goal:

Build systems that remain correct when components fail.

---

## Phase 8 — Storage Engines

Study:

* WAL
* B-trees
* LSM trees
* SSTables
* Compaction
* MVCC
* Recovery

Goal:

Understand the physical implementation of persistent data systems.

---

## Phase 9 — Full Systems Engineering

Combine:

```text
CPU
 ↓
Assembly
 ↓
OS
 ↓
Kernel
 ↓
Memory Allocator
 ↓
Network
 ↓
Runtime
 ↓
JVM
 ↓
FFM / JNI
 ↓
Compiler
 ↓
Storage
 ↓
Distributed System
```

Goal:

Be able to move vertically through the stack and identify where a system is actually spending time, memory, CPU, I/O, synchronization, allocation, or packet-processing capacity.

---

# 20. Reference Library

## JVM

* [OpenJDK](https://openjdk.org/)
* [OpenJDK JEP Index](https://openjdk.org/jeps/0)
* [OpenJDK GitHub](https://github.com/openjdk/jdk)
* [HotSpot](https://wiki.openjdk.org/display/HotSpot)
* [Project Loom](https://wiki.openjdk.org/display/loom/Main)
* [Inside Java](https://inside.java/)
* [JVM Specification](https://docs.oracle.com/javase/specs/jvms/se21/html/)
* [HotSpot GC Tuning](https://docs.oracle.com/en/java/javase/25/gctuning/)
* [JFR API](https://docs.oracle.com/en/java/javase/25/docs/api/jdk.jfr/module-summary.html)
* [JEP 454 — Foreign Function & Memory API](https://openjdk.org/jeps/454)
* [ASM](https://asm.ow2.io/)
* [Byte Buddy](https://github.com/raphw/byte-buddy)

## Linux

* [Linux Kernel Documentation](https://docs.kernel.org/)
* [Linux man-pages](https://man7.org/linux/man-pages/)
* [TLPI](https://man7.org/tlpi/)
* [epoll](https://man7.org/linux/man-pages/man7/epoll.7.html)
* [Brendan Gregg — Systems Performance](https://www.brendangregg.com/systems-performance-2nd-edition-book.html)
* [Brendan Gregg — Linux Performance](https://www.brendangregg.com/linuxperf.html)
* [ftrace](https://docs.kernel.org/trace/ftrace.html)
* [eBPF Docs](https://docs.ebpf.io/)

## Native Memory and Allocators

* [jemalloc](https://jemalloc.net/)
* [jemalloc GitHub](https://github.com/jemalloc/jemalloc)
* [mimalloc](https://microsoft.github.io/mimalloc/)
* [mimalloc GitHub](https://github.com/microsoft/mimalloc)
* [glibc malloc documentation](https://sourceware.org/glibc/wiki/MallocInternals)
* [GNU C Library](https://www.gnu.org/software/libc/)

## Networking

* [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
* [Linux Networking Documentation](https://docs.kernel.org/networking/)
* [io_uring Documentation](https://docs.kernel.org/userspace-api/io_uring.html)
* [AF_XDP Documentation](https://docs.kernel.org/networking/af_xdp.html)
* [QUIC](https://www.rfc-editor.org/rfc/rfc9000)
* [HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
* [HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)

## eBPF and XDP

* [eBPF Documentation](https://docs.ebpf.io/)
* [Linux XDP Documentation](https://docs.kernel.org/networking/af_xdp.html)
* [AF_XDP Documentation](https://docs.kernel.org/networking/af_xdp.html)
* [libbpf](https://github.com/libbpf/libbpf)
* [xdp-tools](https://github.com/xdp-project/xdp-tools)

## Compilers

* [Crafting Interpreters](https://craftinginterpreters.com/)
* [LLVM](https://llvm.org/docs/)
* [LLVM Language Reference](https://llvm.org/docs/LangRef.html)
* [LLVM Frontend Tutorial](https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/)
* [ANTLR](https://www.antlr.org/)
* [JavaCC](https://javacc.github.io/javacc/)
* [Engineering a Compiler](https://www.elsevier.com/books/engineering-a-compiler/cooper/978-0-12-815412-0)

## Distributed Systems

* [DDIA](https://dataintensive.net/)
* [Raft](https://raft.github.io/)
* [MIT Distributed Systems](https://pdos.csail.mit.edu/6.824/)
* [Distributed Systems for Fun and Profit](https://book.mixu.net/distsys/)
* [Jepsen](https://jepsen.io/)
* [Papers We Love](https://github.com/papers-we-love/papers)

## Build Systems

* [Maven Plugin Development](https://maven.apache.org/guides/plugin/guide-java-plugin-development.html)
* [Gradle Plugin Development](https://docs.gradle.org/current/userguide/custom_plugins.html)

---

# Final Objective

The endpoint of this roadmap is not mastery of a collection of technologies.

The objective is the ability to reason across abstraction boundaries.

For example:

```text
HTTP request
    ↓
Socket
    ↓
TCP
    ↓
Kernel
    ↓
Scheduler
    ↓
CPU
    ↓
JVM
    ↓
JIT
    ↓
Machine Code
    ↓
Memory Allocator
    ↓
Memory
    ↓
Cache
```

For native interoperability and off-heap memory:

```text
Java code
    ↓
FFM API / JNI
    ↓
Linker / Native ABI
    ↓
Native library
    ↓
Allocator
    ↓
mmap / brk
    ↓
Virtual Memory
    ↓
Physical Memory
```

For high-rate packet processing:

```text
NIC
    ↓
DMA
    ↓
UMEM
    ↓
AF_XDP RX Ring
    ↓
Userspace
    ↓
AF_XDP TX Ring
    ↓
Completion Ring
    ↓
UMEM Frame Reuse
```

And, in the opposite direction:

```text
CPU behavior
    ↓
Kernel behavior
    ↓
Allocator behavior
    ↓
Runtime behavior
    ↓
JVM behavior
    ↓
Application behavior
    ↓
System architecture
```

A systems/JVM engineer should eventually be able to investigate a problem from either direction.

The standard for completion is therefore not:

> "I read about it."

It is:

> "I can explain it, implement a simplified version, measure it, break it, profile it, and explain why the implementation behaves the way it does."
