# Multi-OS Binary Translation Architecture Specification

## Overview

Maarch64 is designed to run both **Linux ELF** and **macOS Mach-O (ARM64)** binaries within a unified execution engine. This document details the design of the format loaders, Universal (Fat) Binary slice extraction, Darwin ABI stack setup, and OS-aware system call / Mach trap dispatcher.

---

## Format Detection & AutoLoader (`core/src/loader/`)

The `AutoLoader` automatically detects the binary type by inspecting the initial 4 magic bytes of the target file:

| Format | Magic Bytes | Loader Invoked | Target OS |
| :--- | :--- | :--- | :--- |
| **ELF 64-bit** | `\x7fELF` (`0x7f 0x45 0x4c 0x46`) | `ElfLoader` | `TargetOs::Linux` |
| **Mach-O 64-bit (ARM64)** | `0xfeedfacf` (`MH_MAGIC_64`) | `MachOLoader` | `TargetOs::Darwin` |
| **Mach-O 64-bit (Reverse)** | `0xcffaedfe` (`MH_CIGAM_64`) | `MachOLoader` | `TargetOs::Darwin` |
| **Universal Fat Binary (32-bit)** | `0xcafebabe` (`FAT_MAGIC` / `FAT_CIGAM`) | `MachOLoader` (ARM64 slice) | `TargetOs::Darwin` |
| **Universal Fat Binary (64-bit)** | `0xcafebabf` (`FAT_MAGIC_64` / `FAT_CIGAM_64`) | `MachOLoader` (ARM64 slice) | `TargetOs::Darwin` |

### Universal / Fat Binary Slicing
When a Fat Binary header is encountered, `MachOLoader` iterates through all arch headers to locate the slice matching `CPU_TYPE_ARM64` (`0x0100000c`) or `CPU_TYPE_ARM64E` (`0x0100000c | 0x80000000`), seeking directly to its offset in the archive.

---

## 1. Linux ELF64 Binary Loading & Stack Setup

### Memory Allocation
- ELF `PT_LOAD` segments are parsed via the Rust `object` crate.
- Segments are mapped into `MemoryManager` using host `mmap` with appropriate permissions (`PROT_READ | PROT_WRITE | PROT_EXEC`).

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
- Segment sections (`__TEXT`, `__DATA`, `__LINKEDIT`, etc.) are mapped into `MemoryManager`.
- Resolves dynamic binding symbols via Mach-O symbol table load commands (`LC_SYMTAB`, `LC_DYSYMTAB`).

### Darwin ARM64 Stack Layout
Darwin ABI requires a 128MB virtual stack space aligned to 16 bytes. It initializes:
1. `argc`: Number of arguments (64-bit).
2. `argv`: Null-terminated array of pointers to argument strings.
3. `envp`: Null-terminated array of pointers to environment strings.
4. `apple`: Null-terminated array of Apple-specific metadata (`executable_path=...`, `pf_random=...`).
5. Argument and Environment string data.

```
+------------------------------------+ High Memory (0x7000_7fff_ffff)
| String Storage (argv, envp, apple) |
+------------------------------------+
| apple[m..0] Pointers (exec_path)   |
| NULL (0)                           |
+------------------------------------+
| envp[n..0] Pointers                |
| NULL (0)                           |
+------------------------------------+
| argv[argc..0] Pointers             |
| NULL (0)                           |
+------------------------------------+
| argc (u64)                         | <-- Initial Stack Pointer (SP)
+------------------------------------+ Low Memory
```

---

## 3. OS-Aware Syscall & Mach Trap Dispatcher (`core/src/syscall/darwin.rs`)

Darwin syscalls are encoded in register `X16` according to the Darwin system call class:
- **Class 1 (Mach Trap)**: `0x1000000 | trap_nr`
- **Class 2 (BSD Syscall)**: `0x2000000 | bsd_nr`
- **Class 3 (Machine Dependent)**: `0x3000000 | mdep_nr`

### Implemented Mach Traps & BSD Syscalls

| Type | Number | Name | Function / Emulated Behavior |
| :--- | :--- | :--- | :--- |
| **Mach Trap** | `0x100001a` | `mach_reply_port` | Allocates and returns a reply port handle (`0x103`) |
| **Mach Trap** | `0x100001c` | `mach_task_self` | Returns the current task port (`0x100`) |
| **Mach Trap** | `0x100001d` | `mach_host_self` | Returns the host self port (`0x101`) |
| **Mach Trap** | `0x100001f` | `mach_msg_trap` | Processes IPC messaging requests (`KERN_SUCCESS`) |
| **Mach Trap** | `0x1000021` | `semaphore_signal_trap` | Signals Darwin Mach semaphore |
| **Mach Trap** | `0x1000024` | `semaphore_wait_trap` | Waits on Darwin Mach semaphore |
| **Mach Trap** | `0x1000030` | `mach_timebase_info_trap` | Returns `1/1` nanosecond timebase conversion for Apple Silicon |
| **BSD Syscall** | `0x2000001` | `sys_exit` | Terminates process execution with status code |
| **BSD Syscall** | `0x2000003` | `sys_read` | File descriptor reading |
| **BSD Syscall** | `0x2000004` | `sys_write` | File descriptor writing (stdout/stderr direct write) |
| **BSD Syscall** | `0x2000005` | `sys_open` | Opens path with POSIX flags |
| **BSD Syscall** | `0x2000006` | `sys_close` | Closes file descriptor |
| **BSD Syscall** | `0x2000014` | `sys_getpid` | Returns current process PID |
| **BSD Syscall** | `0x2000018` | `sys_getuid` | Returns user UID |
| **BSD Syscall** | `0x2000021` | `sys_access` | Checks file permissions |
| **BSD Syscall** | `0x20000c5` | `sys_mmap` | Allocates virtual memory within Darwin address map |
| **BSD Syscall** | `0x20000ca` | `sys_sysctl` | Emulates `hw.ncpu=8`, `hw.memsize=16GB`, `hw.pagesize=16KB`, `kern.ostype="Darwin"`, `kern.osrelease="23.5.0"` |
| **BSD Syscall** | `0x200016a` | `sys_kqueue` | Event notification queue initialization |
| **BSD Syscall** | `0x200016b` | `sys_kevent` | Polling and event management |
| **BSD Syscall** | `0x2000174` | `sys_bsdthread_register` | Darwin pthread runtime registration |
| **BSD Syscall** | `0x2000177` | `sys_thread_selfid` | Returns current POSIX thread ID |
| **BSD Syscall** | `0x2000203` | `sys_csrctl` | System Integrity Protection status |

---

## 4. Objective-C Runtime & CoreFoundation Thunking (`thunks/src/darwin.rs`)

When running Darwin binaries dynamically linked against macOS system libraries, Maarch64 resolves symbols via Thunking:
- **`objc_msgSend` / `objc_msgSend_stret` / `objc_msgSendSuper2`**: Dynamic message dispatch hook.
- **`objc_getClass` / `sel_registerName`**: Class and selector registration.
- **`objc_autoreleasePoolPush` / `objc_autoreleasePoolPop`**: Autorelease pool management.
- **`os_log_create` / `os_unfair_lock_lock` / `os_unfair_lock_unlock`**: OS diagnostics and locks.
- **`dispatch_async` / `dispatch_get_main_queue`**: Grand Central Dispatch queueing.
- **`arc4random` / `arc4random_buf`**: Cryptographic random generator.
- **`CFStringCreateWithCString` / `CFRelease` / `CFRetain`**: CoreFoundation object lifecycle.
- **`MTLCreateSystemDefaultDevice`**: Metal device pass-through (`thunks/src/metal.rs`).

