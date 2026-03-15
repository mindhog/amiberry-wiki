# RAM Panel

![PanelRAM](https://github.com/BlitterStudio/amiberry/assets/3877365/f9914400-9856-4c4c-8367-152e04365b2f)

This panel configures the memory available to the emulated Amiga.

## Memory Types

*   **Chip RAM**: Memory accessible by the custom chipset (graphics/sound).
    *   *Limit*: Max 2MB (AGA), 512KB/1MB (OCS/ECS).
*   **Slow RAM**: Memory on the trapdoor expansion (mostly A500). Not accessible by chipset but slower than Fast RAM.
    *   *Limit*: Usually 512KB or up to 1.5MB.
*   **Fast RAM (Z2)**: Zorro II Fast RAM. 16-bit address space.
    *   *Limit*: Up to 8MB.
*   **Z3 Fast RAM**: Zorro III Fast RAM. 32-bit high-speed memory (68030+ required).
    *   *Limit*: Up to 512MB+.
*   **32-bit Chip RAM**: (Advanced) Force Chip RAM to be accessed as 32-bit.
*   **Motherboard RAM**: Platform-specific RAM configurations (e.g. A4000 motherboard fast ram).

> [!TIP]
> The **Quickstart** panel sets these defaults automatically based on the selected Amiga Model (e.g., A500 = 512KB Chip + 512KB Slow). You generally don't need to touch this unless you are creating a custom high-spec config.