# Zero-Cost Library Wrapping & Passthrough Thunking Specification

## Overview

Traditional binary emulators execute shared library functions (such as `glibc`, `libX11`, `OpenGL`, or `libvlc`) inside the emulated CPU environment, introducing massive performance bottlenecks and rendering lag.

Maarch64 solves this via **Library Wrapping (Thunking)**: dynamically intercepting target library symbol calls and rerouting them to native x86_64 host libraries.

---

## 1. Thunk Interception Architecture (`thunks/src/lib.rs`)

```
      +-----------------------------------------+
      |  Target ARM64 Dynamic Linker / Code     |
      +-----------------------------------------+
                          |
                          v
      +-----------------------------------------+
      |      Dynamic Symbol Hook / PLT Trampoline|
      +-----------------------------------------+
                          |
                          v
      +-----------------------------------------+
      |              ThunkManager               |
      |   (Symbol Name -> Host Thunk Handler)   |
      +-----------------------------------------+
                          |
                          v
      +-----------------------------------------+
      |            Host Native Library          |
      | (libEGL.so / libvlc.so / Metal / libc) |
      +-----------------------------------------+
```

---

## 2. Supported Passthrough Subsystems

### 🎮 GPU & Rendering Passthrough (`thunks/src/gpu.rs`)
- Wraps EGL and OpenGL ES / GLX API calls (`eglGetDisplay`, `eglInitialize`, `glCreateWindowSurface`, `glDrawArrays`, `glSwapBuffers`).
- Forwards drawing commands directly to the host x86_64 GPU driver, enabling 60 FPS hardware-accelerated GUI output.

### 🔊 Audio Subsystem Passthrough (`thunks/src/audio.rs`)
- Wraps `libasound.so.2` (ALSA) and `libpulse-simple.so.0` / `libpulse.so.0` (PulseAudio).
- Redirects audio buffer streaming and PCM configuration directly to host sound hardware.

### 🎬 VLC Media Engine Passthrough (`thunks/src/vlc.rs`)
- Wraps `libvlc_new`, `libvlc_media_new_location`, `libvlc_media_player_new`, `libvlc_media_player_play`, `libvlc_wait`.
- Delegates full video decoding, surface creation, and playback controls to the host x86_64 LibVLC runtime.

### 🍏 macOS Darwin & Metal Framework Passthrough (`thunks/src/darwin.rs`, `thunks/src/metal.rs`)
- Intercepts Objective-C dynamic message dispatches (`objc_msgSend`).
- Intercepts Metal framework device creation (`MTLCreateSystemDefaultDevice`).

---

## 3. Creating a Custom Thunk

To register a new library thunk:

```rust
use maarch64_core::{cpu::CpuContext, memory::MemoryManager};

pub fn thunk_custom_function(ctx: &mut CpuContext, mem: &mut MemoryManager) -> Result<(), String> {
    let arg0 = ctx.get_x(0);
    println!("[Custom Thunk] arg0 = {:#x}", arg0);
    
    // Set return value in X0
    ctx.set_x(0, 0);
    Ok(())
}

// Register with ThunkManager
manager.register_symbol("custom_function", thunk_custom_function);
```
