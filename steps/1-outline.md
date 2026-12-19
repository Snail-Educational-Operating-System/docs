# Project Outline

This document explains:

* Goals
* Architecture
* Backend Boundaries
* Development

## Goals

The initial goal is to teach the reader how to implement a simple operating system (kernel + shell) for the x64 architecture. The objective is to teach by incrementing a same codebase. Before each code exploration, there can be theoretical explanations to aid reader understanding.

## Architecture

The central design principle is to separate the kernel policy from hardware access. The kernel's modules (i.e. process, memory managers and file system) decide what should happen while platform-specific code provides the resources needed to make it happen. For instance, the process manager decides which process should run next. In the initial simulation, this is only a change in software state. In the hardware backend, an x64 implementation saves and restores CPU state to actually switch execution.

The architecture is composed of the system core (kernel + shell) and linked through explicit interfaces to both backends. Observe the figure below:

![SnailOS Architecture](../figures/snailosarch.png "SnailOS Architecture")

The following is the implementation file tree

```text
smallos/
│
├── include/
│   └── kernel/
│       ├── process.h         # Implemented in Step 01
│       ├── memory.h          # Implemented in Step 02
│       ├── filesystem.h      # Implemented in Step 03
│       ├── block_device.h    # Implemented in Step 03
│       └── console.h         # Implemented in Step 04
│
├── kernel/
│   ├── process.c             # Implemented in Step 01
│   ├── memory.c              # Implemented in Step 02
│   └── filesystem.c          # Implemented in Step 03
│
├── platform/
│   ├── simulation/
│   │   ├── memory_backend.c
│   │   └── ram_disk.c
│   │
│   └── x86_64/
│       ├── boot/
│       │   └── uefi/
│       ├── cpu/
│       │   ├── context_switch.asm
│       │   └── interrupts.asm
│       ├── memory/
│       ├── storage/
│       └── console/
│
├── shell/
│   └── shell.c               # Implemented in Step 04
│
├── tests/
│
├── Makefile
└── build/
```

## Backend Boundaries

There are four important boundaries to preserve

| Interface | Simulated Implementation | Hardware Implementation |
| :-------- | :----------------------- | :---------------------- |
| Memory    | Static byte array and allocation metadata | UEFI memory map and physical memory |
| Block device | RAM-backed sectors | QEMU virtual disk driver |
| Console | Hosted terminal input/output | QEMU serial console |
| Process execution | Software scheduling state | x64 context switching |

## Development

Each core module will be compiled as ordinary C code on the development computer.

The process manager, for example, will have no dependency on QEMU, UEFI, physical memory, or operating-system-specific APIs.

The hosted test executable will exercise its public interface. The hardware implementation will be introduced only after the simulation stages are complete.

It is advised for the reader to have: (i) introductory level of OS theory; (ii) introductory level of Computer Architecture; (iii) experience with C language programming; (iv) experience with the C programming environment (i.e. `gcc`, `make`, etc).

The project intends to utilise the following tools:

* C Programming Language v11 (i.e. C11) for kernel code;
* NASM for necessary x64 assembly code (specially for the hardware backend);
* GCC for the initial host build;
* GNU Make to run builds and tests.
