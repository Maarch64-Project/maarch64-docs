# Maarch64 Architecture Specification (Rust Crate Ecosystem)

## Overview
**Maarch64** is an AArch64 (ARM 64-bit) user-mode binary translator designed to execute AArch64 Linux (and eventually macOS) binaries on x86_64 hosts with high throughput and low translation overhead.

---

## High-Level System Architecture

```
+-----------------------------------------------------------------+
|                 AArch64 Target Binary (ELF64)                   |
+-----------------------------------------------------------------+
                                |
                                v
+-----------------------------------------------------------------+
|                        maarch64-core                            |
|  +------------------+  +-------------------+  +---------------+ |
|  |   ElfLoader      |  |   CpuContext      |  | Instruction   | |
|  | (object crate)   |  | (X0-X30, PC, SP)  |  | Decoder       | |
|  +------------------+  +-------------------+  +---------------+ |
|  +------------------+                         +---------------+ |
|  | Virtual Memory   |                         | Direct JIT /  | |
|  | (nix::sys::mman) |                         | Interpreter   | |
|  +------------------+                         +---------------+ |
+-----------------------------------------------------------------+
                                |
                +---------------+---------------+
                |                               |
                v                               v
+-------------------------------+ +-------------------------------+
|      SyscallDispatcher        | |       maarch64-thunks         |
| (ARM64 SVC -> Host Syscall)   | | (ARM64 Lib -> Host Native)  |
+-------------------------------+ +-------------------------------+
                |                               |
                +---------------+---------------+
                                |
                                v
+-----------------------------------------------------------------+
|                     Host Operating System                       |
|                   (Linux x86_64 / macOS)                        |
+-----------------------------------------------------------------+
```

---

## Verification & Oracle Pipeline (`maarch64-diff-test`)

To ensure instruction decode accuracy and JIT translation correctness:

```
                  +--------------------------------+
                  |  AArch64 Test Machine Code     |
                  +--------------------------------+
                                  |
               +------------------+------------------+
               |                                     |
               v                                     v
+-----------------------------+       +-----------------------------+
|    Maarch64 Execution Engine|       |   Unicorn Engine Oracle     |
|   (Interpreter / Direct JIT)|       |  (uc_arch::ARM64 reference) |
+-----------------------------+       +-----------------------------+
               |                                     |
               +------------------+------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|               State Differential Comparison Check                 |
|             Registers (X0..X30, PC, SP, NZCV) & Memory           |
+-------------------------------------------------------------------+
```

---

## Crate Layout Summary

- **`maarch64-core`**: Core CPU state management, virtual memory mapping via `nix`, AArch64 decoder, interpreter loop, fast direct JIT interface, and Linux system call translation (`SVC #0`).
- **`maarch64-thunks`**: Library wrapping bridge for transparently executing native host shared libraries (`glibc`, `libX11`, `OpenGL`) using `libloading` and struct layout conversion.
- **`maarch64-runner`**: CLI executable binary runner.
- **`maarch64-diff-test`**: Automated differential test suite powered by `unicorn-engine`.
