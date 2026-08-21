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

Primary references:

* [Project Loom](https://wiki.openjdk.org/display/loom/Main)
* [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444)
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

## Kernel Tracing

* ftrace
* tracepoints
* kprobes
* uprobes
* perf
* tracefs
* sched events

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
10. userspace dashboard for BPF metrics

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
```

Understand their:

* CPU overhead
* Memory footprint
* Tail latency
* Complexity
* Debuggability
* Backpressure characteristics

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

### JVM

* JFR
* JMC
* async-profiler
* `jcmd`
* `jstack`
* `jmap`
* `jhsdb`

### Benchmarking

* JMH
* `wrk`
* `wrk2`
* `iperf3`
* `netperf`
* `fio`
* `stress-ng`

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
* FFM API
* Security boundaries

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

## Level 5 — eBPF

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

## Level 6 — Compiler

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

## Level 7 — JIT

Add:

* bytecode interpreter
* profiling
* hot method detection
* JIT compilation
* deoptimization

---

## Level 8 — Storage Engine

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

## Level 9 — Distributed Storage

Take the storage engine and add:

* replication
* leader election
* Raft
* log replication
* snapshots
* membership changes

---

## Level 10 — High-Performance Platform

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
* perf
* eBPF
* ftrace
* Prometheus
* OpenTelemetry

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

Goal:

Understand what a process actually is.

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

Goal:

Build a Linux server without depending on a framework.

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

Goal:

Understand what the JVM does with Java code.

---

## Phase 3 — JVM Performance

Study:

* JFR
* async-profiler
* GC logs
* Safepoints
* JIT diagnostics
* CPU profiling

Goal:

Diagnose real JVM performance problems.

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

Goal:

Build high-concurrency network services.

---

## Phase 5 — Kernel Observability

Study:

* perf
* ftrace
* eBPF
* BPF CO-RE
* XDP

Goal:

Trace problems that cannot be explained from userspace alone.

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
Network
 ↓
Runtime
 ↓
JVM
 ↓
Compiler
 ↓
Storage
 ↓
Distributed System
```

Goal:

Be able to move vertically through the stack and identify where a system is actually spending time, memory, CPU, I/O, or synchronization.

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

## Networking

* [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
* [Linux Networking Documentation](https://docs.kernel.org/networking/)
* [io_uring Documentation](https://docs.kernel.org/userspace-api/io_uring.html)
* [QUIC](https://www.rfc-editor.org/rfc/rfc9000)
* [HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
* [HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)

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
Memory
    ↓
Cache
```

And, in the opposite direction:

```text
CPU behavior
    ↓
Kernel behavior
    ↓
Runtime behavior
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
