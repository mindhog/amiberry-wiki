# CPU Panel

![PanelCPU](https://github.com/BlitterStudio/amiberry/assets/3877365/6a03be8c-98eb-4389-8b06-444f910411a7)

This panel configures the Main Processor (CPU) emulation.

## CPU Settings

### CPU Model
Selects the 680x0 processor family.
*   **68000**: A500/A600.
*   **68020**: A1200/CD32.
*   **68030/68040**: High-end accelerators.
*   **24-bit addressing**: Restricts address space (Required for 68000/020 compatibility).

### FPU (Floating Point Unit)
Selects the math coprocessor (None, 68881, 68882). Most games do not use an FPU.

### CPU Speed
*   **Approximate A500/A1200**: Attempts to match the original speed (Cycle-Exact). Best for compatibility.
*   **Fastest Possible**: Runs as fast as the host CPU allows. Great for Workbench or 3D games (Frontier, Doom).

### JIT (Just-In-Time) Compiler
*   **JIT**: Enables dynamic recompilation of 68k code to native host code (ARM64/x86).
*   **Supported platforms**: macOS (Apple Silicon), Linux (AArch64), Android (AArch64), and x86 Linux/macOS.
*   **Performance**: Provides a massive speed boost (emulates a 68060@1GHz+).
*   **Compatibility**: Low. Many old games will crash. **Use only for Workbench/Applications.**
*   **JIT Cache Size**: Memory allocated for translated code (8MB is usually enough).

#### ARM64 Notes
*   ARM64 builds include runtime safety guards for known unstable startup code paths.
*   On Android, JIT code memory is allocated as RWX (read-write-execute) from the start. On macOS, it uses MAP_JIT with write/execute switching.
*   `AMIBERRY_ARM64_GUARD_VERBOSE=1` enables detailed ARM64 guard-learning logs for debugging.
*   `AMIBERRY_ARM64_DISABLE_HOTSPOT_GUARD=1` disables optional hotspot logic only; fixed safety fallback remains active for the known startup hotspot range.
