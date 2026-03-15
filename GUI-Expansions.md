# Expansions Panel

![PanelExpansions](https://github.com/BlitterStudio/amiberry/assets/3877365/92f9862c-8822-498c-8c1d-1367d3cc139a)

This panel allows you to configure additional hardware expansions for the emulated Amiga.

## Expansions

### CPU Boards
*   **Accelerator Board**: Emulate specific accelerator cards (e.g., Blizzard 1230 IV). This is useful if you want to emulate the specific speed/RAM behavior of those cards.
*   **FPU**: Configure the Floating Point Unit (Math Co-Processor).
    *   *Type*: 68881, 68882, internal 68040/060.
    *   *More Compatible*: Enables more accurate FPU exception handling (slower).

### Graphics Boards
*   **Picasso IV Z3**: Enables a Zorro III RTG (Retargetable Graphics) card. Useful for running high-resolution Workbench screens.

### Network
*   **bsdsocket.library**: Enables the emulation of the Amiga's `bsdsocket.library`, allowing the emulator to share the host's internet connection seamlessly.

### SCSI Controllers
*   **A600/A1200/A4000 IDE**: Enable/Disable the internal IDE controller.
*   **uaescsi.device**: Emulate a SCSI device wrapper.