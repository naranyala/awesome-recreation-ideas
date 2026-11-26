# Awesome Recreation Systems

A catalog of **system-programming projects centered on recreation**: rebuilding foundational mechanisms to understand how they work. These are project ideas, not a directory of existing tools.

The goal is faithful learning through small, observable implementations—not production readiness or complete compatibility. Start from specifications and behavior, state limitations, and credit the designs being recreated.

## Contents

- [Execution and operating systems](#execution-and-operating-systems)
- [Storage and data](#storage-and-data)
- [Programming languages and binary interfaces](#programming-languages-and-binary-interfaces)
- [Networking and distributed systems](#networking-and-distributed-systems)
- [Concurrency and time](#concurrency-and-time)
- [Hardware, boot, and emulation](#hardware-boot-and-emulation)
- [Human-facing system interfaces](#human-facing-system-interfaces)
- [Diagnostics and security](#diagnostics-and-security)
- [Build, deployment, and compatibility](#build-deployment-and-compatibility)
- [Recreation principles](#recreation-principles)

## Execution and operating systems

- **Tiny Unix-like kernel** — recreate process startup, system calls, scheduling, and basic device I/O in an emulator.
- **Shell** — implement parsing, pipelines, redirection, job control, and signal handling.
- **Init and service supervisor** — explore startup ordering, dependency management, process supervision, and shutdown.
- **System-call tracer** — record calls, arguments, results, and durations for a process you control.
- **Process monitor** — inspect process state and resource use through native operating-system interfaces.

## Storage and data

- **Filesystem in a file** — design directories, allocation, metadata, consistency checks, and inspection tools.
- **Block cache** — compare eviction policies, write ordering, and crash recovery.
- **Snapshotting store** — use copy-on-write structures to support versions and rollback.
- **Embedded key-value store** — implement a log, indexes, compaction, and recovery.
- **Relational query engine** — parse a small SQL subset and execute scans, filters, joins, and aggregates.
- **Binary format reader and writer** — implement a documented format, validate malformed inputs, and test round trips.

## Programming languages and binary interfaces

- **Bytecode virtual machine** — define an instruction set, stack model, and step-through debugger.
- **Small compiler** — recreate lexing, parsing, intermediate representation, and code generation for a tiny language.
- **Garbage collector** — compare reference counting, mark-and-sweep, and copying collection with inspectable heaps.
- **Linker** — resolve symbols and relocations in a deliberately small object format.
- **Executable loader** — parse a documented format, map segments, and validate entry points and malformed images.
- **Dynamic linker simulator** — explore symbol lookup, relocation, shared libraries, and version conflicts.

## Networking and distributed systems

- **TCP subset simulator** — model connection setup, sequence numbers, retransmission, and teardown under controlled packet loss.
- **DNS resolver** — parse messages, follow referrals, cache answers, and expose timeout behavior.
- **HTTP server** — handle framing, persistent connections, streaming, and malformed requests.
- **Packet inspector** — decode protocol layers in captured data while keeping the underlying bytes visible.
- **Replicated log** — simulate leader changes, message loss, and durable append behavior.
- **Distributed key-value store** — explore partitioning, replication, and consistency with a local multi-node harness.
- **Membership protocol** — model failure detection and recovery without treating timeouts as certainty.

## Concurrency and time

- **Thread scheduler** — implement cooperative and preemptive scheduling, priorities, and context switching in a simulator.
- **Synchronization primitives** — implement mutexes, semaphores, condition variables, and barriers; test deadlocks and contention.
- **Event loop** — model readiness notifications, timers, cancellation, and backpressure.
- **Lock-free queue** — explore atomic operations and memory ordering with stress tests and a reference model.
- **Timer subsystem** — support deadlines, periodic timers, cancellation, and many simultaneous waiters.
- **Monotonic clock service** — distinguish elapsed time from calendar time and test clock adjustments.

## Hardware, boot, and emulation

- **Bootloader** — load a tiny kernel image, pass a documented handoff structure, and report failures clearly.
- **CPU emulator** — implement registers, flags, instruction decoding, and a step-through debugger.
- **CHIP-8 interpreter** — explore instruction sets, timers, and input mapping in a compact project.
- **Device model** — expose registers and interrupts for a toy peripheral to a guest kernel.
- **Firmware update simulator** — model image validation, interrupted updates, A/B slots, and rollback.
- **DMA simulator** — model descriptors, buffers, completion, and boundary errors without real hardware.

## Human-facing system interfaces

- **Terminal emulator** — model byte streams, terminal modes, escape sequences, and a screen buffer.
- **Terminal text layout** — handle UTF-8, combining marks, and wide characters in a grid.
- **Software rasterizer** — recreate lines, triangles, clipping, and a depth buffer in a small framebuffer.
- **Compositor** — combine surfaces, damage regions, and input focus in a miniature window system.
- **Audio mixer** — combine streams, resample, and explore buffering and latency.
- **Locale-aware formatter** — explore number, date, and collation rules without assuming one global locale.
- **Keyboard input translator** — model key events, modifiers, compose sequences, and layout mapping.

## Diagnostics and security

- **Debugger core** — add breakpoints, single-stepping, register inspection, and source or instruction mapping.
- **Profiler** — compare sampling and instrumentation, then visualize stacks or allocation hotspots.
- **Crash dump reader and writer** — define a minimal format and inspect saved process state.
- **Capability sandbox** — expose explicit resources and test that unauthorized operations fail closed.
- **Syscall filter** — define a policy for a toy operating system and verify allowed and rejected calls.
- **Parser fuzz harness** — generate malformed inputs and minimize failures; test only software you own or are authorized to assess.

## Build, deployment, and compatibility

- **Make-like dependency runner** — learn dependency graphs, timestamps, and incremental execution.
- **Reproducible build runner** — track inputs, environment, and outputs to explain cache validity.
- **Package manager core** — model dependency solving, installation plans, and rollback in a toy package database.
- **Service configuration parser** — define a small format with validation, defaults, and useful error locations.
- **Compatibility syscall layer** — translate a small foreign API onto a host interface and document mismatches.
- **Protocol compatibility shim** — bridge two intentionally small protocol versions and test edge cases.
- **Legacy format converter** — preserve metadata where possible and report lossy conversions.

## Recreation principles

- Study observable behavior and specifications before designing internals.
- Keep scope small; make state, traces, and failure cases inspectable.
- Test edge cases and compare behavior against a clear reference.
- Label incomplete compatibility and avoid claims of production readiness or security.
- Credit original authors, specifications, and reference implementations.

## Contributing

Suggest focused system-programming recreations that fit the learning ethos. Describe the mechanism being rebuilt and what it teaches. Avoid general resource lists, unrelated tools, and duplicate ideas.
