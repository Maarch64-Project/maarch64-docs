# Maarch64 Architecture Specification (Multi-OS Dynamic Binary Translation)

## Overview
**Maarch64** is a high-performance, platform-agnostic AArch64 (ARM 64-bit) user-mode dynamic binary translator written in Rust. It enables running AArch64 binaries—from both **Linux (ELF64)** and **macOS (Mach-O ARM64)**—natively on x86_64 host environments with near-native throughput using a hybrid Cranelift JIT engine and zero-cost library thunking (passthrough).

---

## High-Level System Architecture

```
                                +-----------------------------------+
                                |    Target ARM64 Binary File       |
                                |  (Linux ELF64 / macOS Mach-O 64)  |
                                +-----------------------------------+
                                                  |
                                                  v
                                +-----------------------------------+
                                |            AutoLoader             |
                                |    (Magic-byte Format Detection)  |
                                +-----------------------------------+
                                         /                 \
                         (Linux ELF64)  /                   \  (macOS Mach-O)
                                       v                     v
                        +--------------------+         +--------------------+
                        |     ElfLoader      |         |    MachOLoader     |
                        | (Segment/Stack Map)|         | (Mach-O Stack/ABI) |
                        +--------------------+         +--------------------+
                                       \                     /
                                        v                   v
+---------------------------------------------------------------------------------------------------+
|                                          maarch64-core                                            |
|  +---------------------------+   +----------------------------+   +----------------------------+  |
|  |        CpuContext         |   |       MemoryManager        |   |    Cranelift JIT Engine    |  |
|  | (X0-X30, SP, PC, NZCV)    |   |  (mmap virtual address space)|   | (Basic Block Compilation)  |  |
|  +---------------------------+   +----------------------------+   +----------------------------+  |
|  +---------------------------+                                    +----------------------------+  |
|  |     TargetOs Enum         |                                    |   Interpreter Fallback     |  |
|  | (Linux / Darwin / Android)|                                    |   (bad64 Instruction Step) |  |
|  +---------------------------+                                    +----------------------------+  |
+---------------------------------------------------------------------------------------------------+
                                                 |
                                 +---------------+---------------+
                                 |                               |
                                 v                               v
 +-----------------------------------------------+ +-----------------------------------------------+
 |               SyscallDispatcher               | |                maarch64-thunks                |
 |  +--------------------+ +-------------------+ | |  +-----------+ +-----------+ +--------------+ |
 |  | Linux Syscall (SVC)| | Darwin Syscall    | | |  | Host GPU  | | Host Audio| | Host LibVLC  | |
 |  | (x86_64 libc / nsys)| | (Mach Traps/BSD)  | | |  | (EGL/GLX) | |(ALSA/Pulse)| | Passthrough  | |
 |  +--------------------+ +-------------------+ | |  +-----------+ +-----------+ +--------------+ |
 +-----------------------------------------------+ |  +-----------------------+ +------------------+ |
                                                 | |  | Darwin / ObjC Bridge  | | Metal Framework  | |
                                                 | |  | (objc_msgSend Hook)   | | (MTL Device Pass)| |
                                                 | |  +-----------------------+ +------------------+ |
                                                 | +-----------------------------------------------+
                                                 |                               |
                                                 +---------------+---------------+
                                                                 |
                                                                 v
 +-------------------------------------------------------------------------------------------------+
 |                                     Host Operating System                                       |
 |                                   (Linux x86_64 / macOS)                                        |
 +-------------------------------------------------------------------------------------------------+
```

---

## Architecture Components

### 1. Multi-OS Format Detection & Loading (`core/src/loader/`)
- **`AutoLoader`**: Inspects binary header magic bytes. Automatically dispatches to:
  - `ElfLoader`: Parses ELF headers, program headers, maps `PT_LOAD` segments into `MemoryManager`, and sets up System V AArch64 ABI initial stack (`argc`, `argv`, `envp`, `auxv`).
  - `MachOLoader`: Parses Mach-O 64-bit headers, `LC_SEGMENT_64` load commands, maps `__TEXT`, `__DATA` segments, and formats Darwin ARM64 initial stack frames.

### 2. Multi-OS System Call Dispatcher (`core/src/syscall/`)
- `TargetOs::Linux`: Routes `SVC #0` calls (AArch64 Linux syscall numbers in `X8`) to `core/src/syscall/linux.rs`, translating file IO, memory mappings (`mmap`), process management, and socket operations directly to host system calls.
- `TargetOs::Darwin`: Routes `SVC #0x80` / `SVC #0` calls (macOS Darwin BSD & Mach Traps in `X16`) to `core/src/syscall/darwin.rs`, stubbing Mach messages, `mach_absolute_time`, and thread initialization.

### 3. Cranelift JIT Engine (`core/src/jit/`)
- Translates ARM64 basic blocks dynamically into native x86_64 host instructions using Cranelift.
- Support for key opcodes: `NOP`, `MOV`, `ORR`, `ADD`, `SUB`, `B`, `BL`, `RET`, `ADRP`, `AND`, `EOR`, `BIC`, `LSL`, `LSR`, `ASR`, `CBZ`, `CBNZ`.
- Seamless fallback to `bad64` decoding interpreter for non-JIT'd instructions without state desynchronization.

### 4. Zero-Cost Library Passthrough Thunking (`thunks/src/`)
Intercepts shared library functions and executes them natively on the host x86_64 hardware:
- **GPU / Display Passthrough (`gpu.rs`)**: Wraps `libEGL`, `libGLX`, `libGLESv2` to render directly to host GPU hardware.
- **Audio Passthrough (`audio.rs`)**: Wraps `libasound` (ALSA) and `libpulse` (PulseAudio).
- **VLC Media Engine (`vlc.rs`)**: Intercepts `libvlc_new`, `libvlc_media_player_new`, and delegates media playback directly to host LibVLC binaries.
- **Darwin ObjC & Metal (`darwin.rs`, `metal.rs`)**: Intercepts `objc_msgSend` dispatches and Metal framework calls (`MTLCreateSystemDefaultDevice`).

---

## Crate Layout

- **`maarch64-core`**: Virtual memory, CPU context, format loaders, syscall dispatching, Cranelift JIT engine.
- **`maarch64-thunks`**: Passthrough thunk registry for host GPU, audio, VLC, and macOS frameworks.
- **`maarch64-tools`**: `maarch64-runner` executable CLI runner.
- **`maarch64-tests`**: Integration tests and AArch64 cross-compiled test fixtures.
