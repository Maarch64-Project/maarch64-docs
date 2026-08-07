# Multi-OS Binary Translation Architecture Specification

## Overview

Maarch64 is designed to run both **Linux ELF** and **macOS Mach-O (ARM64)** binaries within a unified execution engine. This document details the design of the format loaders, ABI stack setup, and OS-aware system call dispatcher.

---

## Format Detection & AutoLoader (`core/src/loader/`)

The `AutoLoader` automatically detects binary type by inspecting the initial 4 magic bytes of the file:

| Format | Magic Bytes | Loader Invoked | Target OS |
| :--- | :--- | :--- | :--- |
| **ELF 64-bit** | `\x7fELF` (`0x7f 0x45 0x4c 0x46`) | `ElfLoader` | `TargetOs::Linux` |
| **Mach-O 64-bit (ARM64)** | `0xfeedfacf` (`MH_MAGIC_64`) | `MachOLoader` | `TargetOs::Darwin` |
| **Mach-O 64-bit (Reverse)** | `0xcffaedfe` (`MH_CIGAM_64`) | `MachOLoader` | `TargetOs::Darwin` |

---

## 1. Linux ELF64 Binary Loading & Stack Setup

### Memory Allocation
- ELF `PT_LOAD` segments are parsed via the Rust `object` crate.
- Segments are mapped into `MemoryManager` using host `mmap` with appropriate read, write, and execute permissions (`PROT_READ | PROT_WRITE | PROT_EXEC`).

### Initial Stack Layout (System V AArch64 ABI)

```
+------------------------------------+ High Memory (Top of Stack)
| Environment String Data            |
| Argument String Data               |
+------------------------------------+
| Auxiliary Vector Entries (auxv)   | (AT_PHDR, AT_PHENT, AT_ENTRY, AT_PAGESZ, etc.)
| NULL (0)                           |
+------------------------------------+
| Environment Pointers (envp[n..0])  |
| NULL (0)                           |
+------------------------------------+
| Argument Pointers (argv[argc..0])  |
| NULL (0)                           |
+------------------------------------+
| argc (u64)                         | <-- Initial Stack Pointer (SP)
+------------------------------------+ Low Memory
```

---

## 2. macOS Mach-O 64-bit ARM64 Loading & Stack Setup

### Memory Allocation
- Parses Mach-O load commands (`LC_SEGMENT_64`).
- Segment sections (`__TEXT`, `__DATA`, `__LINKEDIT`) are mapped into `MemoryManager`.
- Resolves dynamic binding symbols via Mach-O symbol table load commands (`LC_SYMTAB`, `LC_DYSYMTAB`).

### Darwin ARM64 Stack Layout
- Darwin ABI requires stack alignment to 16 bytes.
- Initializes Apple-specific stack parameters (`argc`, `argv`, `envp`, `apple_vars`, `mach_header` pointer).

---

## 3. OS-Aware Syscall Dispatcher (`core/src/syscall/`)

Syscall numbers differ completely between Linux and macOS:

### Linux Syscall Convention
- Syscall Number: `X8` register.
- Arguments: `X0`, `X1`, `X2`, `X3`, `X4`, `X5`.
- Trap: `SVC #0`.

### macOS Darwin Syscall & Mach Trap Convention
- Syscall Number: `X16` register.
  - Positive numbers: BSD Syscalls (`sys_write` = 4, `sys_exit` = 1, `sys_mmap` = 197).
  - Negative numbers: Mach Traps (`mach_reply_port` = -26, `mach_msg_trap` = -31, `mach_absolute_time` = -3 mapping).
- Arguments: `X0`..`X7`.
- Trap: `SVC #0x80` or `SVC #0`.

### Execution Flow

```rust
pub fn handle_syscall_for_os(
    target_os: TargetOs,
    ctx: &mut CpuContext,
    mem: &mut MemoryManager,
) -> Result<(), String> {
    match target_os {
        TargetOs::Linux => linux::handle_linux_syscall(ctx, mem),
        TargetOs::Darwin => darwin::handle_darwin_syscall(ctx, mem),
        TargetOs::Android => linux::handle_linux_syscall(ctx, mem), // Shared Linux kernel base
    }
}
```
