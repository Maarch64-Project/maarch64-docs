# Cranelift JIT Engine Architecture Specification

## Overview

Maarch64 features a hybrid JIT compilation engine powered by **Cranelift** (`cranelift-jit` and `cranelift-frontend`). The JIT engine dynamically translates ARM64 basic blocks into native host x86_64 machine code, storing compiled blocks in an in-memory hash map cache.

---

## 1. JIT Compilation Pipeline

```
              [ARM64 PC]
                  |
                  v
       +---------------------+
       |   JitEngine Cache   |
       +---------------------+
          /               \
 (Hit)   /                 \ (Miss)
        v                   v
+---------------+   +------------------------------------+
| Execute Block |   |   bad64 Instruction Decoder        |
| Function Ptr  |   +------------------------------------+
+---------------+                     |
        |           +------------------------------------+
        |           |  Cranelift IR Function Builder     |
        |           +------------------------------------+
        |                             |
        |           +------------------------------------+
        |           | JITModule::define_function()       |
        |           +------------------------------------+
        |                             |
        +-----------------------------+
```

---

## 2. Function Signature & State Representation

JIT-compiled basic blocks accept pointers to `CpuContext` and `MemoryManager`:

```rust
pub type JitBlockFn = unsafe extern "C" fn(*mut CpuContext, *mut MemoryManager) -> u64;
```

- **Return Value**: The next `PC` address to execute.
- **CPU Context Layout**:
  - `regs[0..30]` (`X0`..`X30`): Offsets `0..240` (8 bytes each).
  - `sp` (`SP`): Offset `248` (index 31).
  - `pc` (`PC`): Offset `256`.

---

## 3. Supported Instruction Translation Rules

| ARM64 Instruction | Cranelift IR Translation |
| :--- | :--- |
| **`NOP`** | Pass-through (no code generated). |
| **`MOV` / `ORR`** | `store_reg(rd, val_n)` / `store_reg(rd, iconst(imm))` |
| **`ADD`** | `iadd(val_n, val_m)` / `iadd(val_n, iconst(imm))` |
| **`SUB`** | `isub(val_n, val_m)` / `isub(val_n, iconst(imm))` |
| **`ADRP`** | `iconst(target_page_address)` |
| **`AND`** | `band(val_n, val_m)` |
| **`EOR`** | `bxor(val_n, val_m)` |
| **`LSL`** | `ishl(val_n, shift_val)` |
| **`LSR`** | `ushr(val_n, shift_val)` |
| **`ASR`** | `sshr(val_n, shift_val)` |
| **`CBZ`** | `icmp(Equal, val_t, 0)` -> `select(cond, target_pc, next_pc)` -> `return_` |
| **`CBNZ`** | `icmp(NotEqual, val_t, 0)` -> `select(cond, target_pc, next_pc)` -> `return_` |
| **`B`** | `return_(target_pc)` |
| **`BL`** | `store_reg(X30, next_pc)` -> `return_(target_pc)` |
| **`RET`** | `load_reg(X30)` -> `return_(lr_val)` |

---

## 4. Fallback Interpreter Mechanism

When the JIT engine encounters an uncompiled or complex instruction (e.g. system instructions, floating-point SIMD, or special memory barriers):
1. The JIT builder finalizes the basic block up to the unhandled instruction and returns the current `PC`.
2. Control returns to the main execution loop in `maarch64-runner`.
3. The fallback `bad64` interpreter steps through the single instruction using `Interpreter::step()`.
4. Execution seamlessly resumes in JIT mode for the subsequent basic block.
