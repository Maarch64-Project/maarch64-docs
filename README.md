# 📚 maarch64-docs: Technical Specifications & Documentation

This directory contains the formal technical design specifications, architecture whitepapers, and developer guides for the Maarch64 project.

---

## 📑 Specification Index

| Document | Description | Key Topics |
| :--- | :--- | :--- |
| **[ARCHITECTURE.md](ARCHITECTURE.md)** | **Overall System Architecture** | Core modules, memory management model, CPU register state (`CpuContext`), execution loops, and threading model. |
| **[MULTI_OS.md](MULTI_OS.md)** | **Multi-OS Translation & ABI Specification** | `AutoLoader`, Linux ELF64 vs macOS Mach-O, Universal (Fat) Binary slicing, Darwin 128MB stack layout, BSD Syscalls & Mach Traps, Objective-C Runtime Thunks. |
| **[JIT_ENGINE.md](JIT_ENGINE.md)** | **Cranelift JIT Engine Specification** | Dynamic basic block compilation pipeline, Cranelift IR translation rules, register indexing, condition flag lowering, and interpreter fallback semantics. |
| **[THUNKS.md](THUNKS.md)** | **Zero-Cost Library Passthrough Specification** | Interception architecture, host library dynamic linking, GPU (EGL/GLX), Audio (ALSA/PulseAudio), Media (LibVLC), Metal, and Android NDK bridges. |

---

## 🏗️ Architecture Summary

Maarch64 is designed to eliminate the performance tax of traditional full-system emulation through:
1. **Dynamic JIT Compilation**: AArch64 compute instructions are translated directly into host x86_64 machine code via Cranelift.
2. **Library Passthrough (Thunking)**: Heavyweight rendering, multimedia, and audio calls are intercepted at library boundaries and forwarded to host hardware drivers with zero CPU emulation cost.
3. **Multi-OS Personalities**: Unified execution engine capable of loading Linux ELF, macOS Mach-O, and Android APK binaries with native OS semantics.
