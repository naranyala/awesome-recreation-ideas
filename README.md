# Awesome Recreation Systems

**Rebuild foundational system software to understand how it works.** This catalog collects project ideas—not existing tools—for small, observable recreations of operating systems, runtimes, protocols, and more.

The aim is learning, not production readiness or complete compatibility. Use specifications and observable behavior as guides; make limitations clear and credit the designs you study.

## Browse the catalog

### Systems foundations

- [Execution and operating systems](#execution-and-operating-systems) · [Memory management and virtual memory](#memory-management-and-virtual-memory)
- [Storage and data](#storage-and-data) · [Concurrency and time](#concurrency-and-time)
- [Power and resource management](#power-and-resource-management) · [Embedded and real-time systems](#embedded-and-real-time-systems)

### Interfaces and computation

- [Programming languages and binary interfaces](#programming-languages-and-binary-interfaces)
- [Networking and distributed systems](#networking-and-distributed-systems)
- [Hardware, boot, and emulation](#hardware-boot-and-emulation)
- [Human-facing system interfaces](#human-facing-system-interfaces)
- [Compression and encoding](#compression-and-encoding)

### Trust and operations

- [Diagnostics and security](#diagnostics-and-security) · [Cryptography and key management](#cryptography-and-key-management)
- [Build, deployment, and compatibility](#build-deployment-and-compatibility)

### Getting started and project practice

- [How to use this catalog](#how-to-use-this-catalog) · [Learning paths](#learning-paths)
- [Project planning template](#project-planning-template) · [Testing and comparison](#testing-and-comparison)
- [Safety and scope](#safety-and-scope) · [Recreation principles](#recreation-principles)

## Execution and operating systems

- **Tiny Unix-like kernel** — recreate process startup, system calls, scheduling, and basic device I/O in an emulator.
- **Shell** — implement parsing, pipelines, redirection, job control, and signal handling.
- **Init and service supervisor** — explore startup ordering, dependency management, process supervision, and shutdown.
- **System-call tracer** — record calls, arguments, results, and durations for a process you control.
- **Process monitor** — inspect process state and resource use through native operating-system interfaces.
- **Signals and interruptions** — model signal delivery, masking, handlers, and the effects of interruption on blocking system calls.

## Storage and data

- **Filesystem in a file** — design directories, allocation, metadata, consistency checks, and inspection tools.
- **Block cache** — compare eviction policies, write ordering, and crash recovery.
- **Snapshotting store** — use copy-on-write structures to support versions and rollback.
- **Embedded key-value store** — implement a log, indexes, compaction, and recovery.
- **Relational query engine** — parse a small SQL subset and execute scans, filters, joins, and aggregates.
- **Binary format reader and writer** — implement a documented format, validate malformed inputs, and test round trips.
- **Virtual filesystem** — model mounts, file descriptors, and a uniform interface over files, devices, and synthetic resources.
- **Crash-consistent filesystem** — compare write-ahead logging, ordering, and recovery after simulated interrupted writes.
- **I/O request scheduler** — queue and reorder storage requests, then measure latency and fairness on reproducible workloads.

## Memory management and virtual memory

- **Virtual memory simulator** — model address spaces, page tables, TLB behavior, and page faults with configurable page sizes.
- **Page replacement laboratory** — compare FIFO, clock, and least-recently-used approximations against reproducible access traces.
- **Slab allocator** — implement size-class allocation, reuse, alignment, and fragmentation inspection.
- **Memory-mapped file layer** — recreate mappings, lazy loading, dirty pages, and writeback in a simulator.
- **Copy-on-write process fork** — model shared pages and page faults as processes diverge; compare eager copying with deferred copying.
- **Memory pool and arena allocator** — explore allocation lifetime, reuse, alignment, fragmentation, and bulk reclamation.

## Programming languages and binary interfaces

- **Bytecode virtual machine** — define an instruction set, stack model, and step-through debugger.
- **Small compiler** — recreate lexing, parsing, intermediate representation, and code generation for a tiny language.
- **Garbage collector** — compare reference counting, mark-and-sweep, and copying collection with inspectable heaps.
- **Linker** — resolve symbols and relocations in a deliberately small object format.
- **Executable loader** — parse a documented format, map segments, and validate entry points and malformed images.
- **Dynamic linker simulator** — explore symbol lookup, relocation, shared libraries, and version conflicts.
- **Calling convention laboratory** — model stack frames, register arguments, return values, and foreign-function calls for a tiny ABI.

## Networking and distributed systems

- **TCP subset simulator** — model connection setup, sequence numbers, retransmission, and teardown under controlled packet loss.
- **DNS resolver** — parse messages, follow referrals, cache answers, and expose timeout behavior.
- **HTTP server** — handle framing, persistent connections, streaming, and malformed requests.
- **Packet inspector** — decode protocol layers in captured data while keeping the underlying bytes visible.
- **Replicated log** — simulate leader changes, message loss, and durable append behavior.
- **Distributed key-value store** — explore partitioning, replication, and consistency with a local multi-node harness.
- **Membership protocol** — model failure detection and recovery without treating timeouts as certainty.
- **IPC laboratory** — compare pipes, message queues, shared memory, and local sockets, including backpressure and peer failure.

## Concurrency and time

- **Thread scheduler** — implement cooperative and preemptive scheduling, priorities, and context switching in a simulator.
- **Synchronization primitives** — implement mutexes, semaphores, condition variables, and barriers; test deadlocks and contention.
- **Event loop** — model readiness notifications, timers, cancellation, and backpressure.
- **Lock-free queue** — explore atomic operations and memory ordering with stress tests and a reference model.
- **Timer subsystem** — support deadlines, periodic timers, cancellation, and many simultaneous waiters.
- **Monotonic clock service** — distinguish elapsed time from calendar time and test clock adjustments.
- **Async event and signal model** — explore event delivery, masking, cancellation, and interactions with blocked tasks.

## Power and resource management

- **Resource limit manager** — enforce CPU, memory, and process-count limits for simulated workloads and report limit violations.
- **Power state simulator** — model idle, sleep, and wake transitions, including latency and device constraints.
- **Thermal policy simulator** — explore temperature sampling, throttling thresholds, and hysteresis using synthetic workloads.
- **Disk I/O scheduler** — compare request ordering strategies and measure latency and throughput from fixed traces.

## Hardware, boot, and emulation

- **Bootloader** — load a tiny kernel image, pass a documented handoff structure, and report failures clearly.
- **CPU emulator** — implement registers, flags, instruction decoding, and a step-through debugger.
- **CHIP-8 interpreter** — explore instruction sets, timers, and input mapping in a compact project.
- **Device model** — expose registers and interrupts for a toy peripheral to a guest kernel.
- **Firmware update simulator** — model image validation, interrupted updates, A/B slots, and rollback.
- **DMA simulator** — model descriptors, buffers, completion, and boundary errors without real hardware.
- **Device driver model** — connect a toy device's registers, interrupts, and I/O requests to a simulated kernel interface.

## Human-facing system interfaces

- **Terminal emulator** — model byte streams, terminal modes, escape sequences, and a screen buffer.
- **Terminal text layout** — handle UTF-8, combining marks, and wide characters in a grid.
- **Software rasterizer** — recreate lines, triangles, clipping, and a depth buffer in a small framebuffer.
- **Compositor** — combine surfaces, damage regions, and input focus in a miniature window system.
- **Audio mixer** — combine streams, resample, and explore buffering and latency.
- **Locale-aware formatter** — explore number, date, and collation rules without assuming one global locale.
- **Keyboard input translator** — model key events, modifiers, compose sequences, and layout mapping.
- **Unicode text laboratory** — explore normalization, grapheme segmentation, bidirectional text, and display-width edge cases.

## Diagnostics and security

- **Debugger core** — add breakpoints, single-stepping, register inspection, and source or instruction mapping.
- **Profiler** — compare sampling and instrumentation, then visualize stacks or allocation hotspots.
- **Crash dump reader and writer** — define a minimal format and inspect saved process state.
- **Capability sandbox** — expose explicit resources and test that unauthorized operations fail closed.
- **Syscall filter** — define a policy for a toy operating system and verify allowed and rejected calls.
- **Parser fuzz harness** — generate malformed inputs and minimize failures; test only software you own or are authorized to assess.
- **Stack unwinder and symbolizer** — use symbols and frame metadata to turn saved instruction addresses into inspectable call stacks.
- **Permissions and access-control model** — simulate users, groups, mode bits, access-control lists, privilege transitions, and audit records.
- **Process isolation simulator** — model namespaces or resource groups and test how configuration affects isolation boundaries.
- **Resource exhaustion laboratory** — simulate file-descriptor limits, queue overflow, and memory pressure; compare failure and recovery policies.

## Cryptography and key management

- **Hash function implementation** — implement a specified hash for learning and test it against published test vectors; do not use it to protect real data.
- **Authenticated encryption wrapper** — build a narrow interface around a vetted library and test nonce handling, authentication failures, and tampering.
- **Key lifecycle simulator** — model key generation, rotation, access policy, revocation, and destruction without handling real secrets.
- **Certificate chain verifier** — parse a constrained certificate format and explain trust decisions, expiry, and validation failures.

## Embedded and real-time systems

- **Cooperative real-time scheduler** — schedule periodic and deadline-based tasks in a simulator and expose missed deadlines.
- **Interrupt controller model** — implement priorities, masking, pending interrupts, and nested delivery for toy devices.
- **Embedded event loop** — build a fixed-memory event dispatcher and study bounded queues and overload behavior.
- **Watchdog and recovery model** — simulate heartbeat deadlines, reset causes, and safe recovery paths.
- **Memory-pressure policy simulator** — model allocation failures, reclamation, and workload behavior under constrained memory.

## Compression and encoding

- **Huffman codec** — build an encoder and decoder, inspect code tables, and test empty, malformed, and adversarial inputs.
- **LZ-family compressor** — implement a small dictionary-based codec and compare compression ratio, memory use, and speed on fixed data.
- **Streaming decoder** — handle input arriving in chunks, including truncated streams and bounded-memory operation.
- **Archive inspector** — parse a documented archive format and report entries, metadata, and unsafe path behavior without extracting files.

## Build, deployment, and compatibility

- **Make-like dependency runner** — learn dependency graphs, timestamps, and incremental execution.
- **Reproducible build runner** — track inputs, environment, and outputs to explain cache validity.
- **Package manager core** — model dependency solving, installation plans, and rollback in a toy package database.
- **Service configuration parser** — define a small format with validation, defaults, and useful error locations.
- **Compatibility syscall layer** — translate a small foreign API onto a host interface and document mismatches.
- **Protocol compatibility shim** — bridge two intentionally small protocol versions and test edge cases.
- **Legacy format converter** — preserve metadata where possible and report lossy conversions.
- **Boot configuration and initramfs builder** — model configuration discovery, environment setup, dependency ordering, and a minimal boot-time root filesystem.

## How to use this catalog

Choose an idea based on the mechanism you want to understand, then constrain it to a small, testable recreation.

1. **Pick one behavior.** Start with a narrow feature, such as reading one filesystem structure or handling one protocol exchange.
2. **Find a reference.** Prefer a primary specification, manual, or observable implementation behavior.
3. **Write down the scope.** List supported behavior, deliberate omissions, and assumptions before coding.
4. **Build the smallest end-to-end version.** Make it possible to exercise the behavior and inspect its state.
5. **Add edge cases.** Test invalid input, resource limits, interruption, and failure paths as relevant.
6. **Record what you learned.** Document trade-offs and where your recreation differs from its reference.

### Suggested project tags

Use a small, consistent set of tags when describing project ideas or tracking your own work:

- **Level:** introductory, intermediate, advanced.
- **Focus:** algorithms, operating systems, networking, storage, language tools, hardware, or security.
- **Environment:** simulator, emulator, host operating system, or real hardware.
- **Prerequisites:** name concrete concepts rather than implying that a particular language is required.

## Learning paths

These paths connect catalog ideas into progressively larger recreations. Each step can be a standalone project.

### From bytes to a filesystem

1. Write a binary format reader and writer.
2. Build a block device backed by a file.
3. Add a filesystem superblock, directories, and file data.
4. Add a block cache and consistency checker.
5. Simulate interrupted writes and implement recovery.

### From interpreter to compiler

1. Define a tiny language and write a lexer and parser.
2. Evaluate its syntax tree directly.
3. Define bytecode and implement a virtual machine.
4. Compile the language to bytecode and add a debugger.
5. Explore object files, symbol resolution, and a small linker.

### From processes to distributed systems

1. Build a message queue with bounded capacity.
2. Simulate multiple processes exchanging messages.
3. Add timeouts, retries, and failure injection.
4. Build a replicated log and model leader changes.
5. Compare consistency guarantees under reordered or lost messages.

### From packets to services

1. Decode packet headers from captured or generated data.
2. Implement a DNS resolver or a small HTTP server.
3. Add streaming, cancellation, and resource limits.
4. Build an event loop and measure behavior under concurrent clients.

## Project planning template

Use this checklist to keep a recreation focused and verifiable:

- **Target:** What system or mechanism are you recreating?
- **Learning goal:** What should become understandable by building it?
- **Reference:** Which specification, manual, or observable behavior informs the project?
- **Minimum scope:** What is the smallest useful behavior to implement?
- **Out of scope:** What will you intentionally omit?
- **Inputs and outputs:** How can someone exercise the implementation?
- **Observability:** What traces, dumps, or inspection commands expose internal state?
- **Tests:** What normal, boundary, malformed, and failure cases should pass?
- **Limitations:** Where does behavior differ from the reference, and what risks remain?
- **Next experiment:** What extension would teach the next useful concept?

## Testing and comparison

Recreations benefit from tests that make behavior visible and differences explainable:

- Use small, hand-written examples with known expected results.
- Turn specification examples and reference behavior into regression tests.
- Compare outputs with a reference implementation when appropriate; investigate differences rather than assuming either side is correct.
- Generate malformed and boundary inputs for parsers and protocol implementations.
- Use deterministic simulation to explore timing, packet loss, and concurrency scenarios.
- Inject failures such as interrupted writes, unavailable dependencies, or process restarts where relevant.
- Keep minimized failing cases as regression tests, and document unsupported cases clearly.

## Safety and scope

These projects are for learning. A successful recreation is not automatically secure, robust, standards-compliant, or suitable for production.

- Test kernels, bootloaders, and device models in emulators or disposable environments where possible.
- Use synthetic data and isolated networks for protocol and security experiments.
- Fuzz only software you own or have explicit authorization to assess.
- Avoid testing firmware update code on devices that cannot be safely recovered.
- Treat parsers, loaders, and compatibility layers as untrusted-input boundaries; document what they do not validate.
- Do not present a partial implementation as a drop-in replacement for a mature system.

## Recreation principles

- Study observable behavior and specifications before designing internals.
- Keep scope small; make state, traces, and failure cases inspectable.
- Test edge cases and compare behavior against a clear reference.
- Label incomplete compatibility and avoid claims of production readiness or security.
- Credit original authors, specifications, and reference implementations.

## Contributing

Suggest focused system-programming recreations that fit the learning ethos. Describe the mechanism being rebuilt and what it teaches. Avoid general resource lists, unrelated tools, and duplicate ideas.
