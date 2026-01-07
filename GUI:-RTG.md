# RTG Panel

![PanelRTG](https://github.com/BlitterStudio/amiberry/assets/3877365/04cfc24d-5872-4d8b-96d5-cb0050e05139)

This panel configures the **Retargetable Graphics (RTG)** emulation, which allows the Amiga to display high-resolution, high-color screens beyond the limits of the native chipset (OCS/AGA). This is equivalent to having a "Picasso96" compatible graphics card installed.

## Settings

### Graphics Card
*   **Graphics Board**: Selects the emulated RTG card model (e.g., UAE Zorro III).
*   **Memory**: Amount of VRAM to allocate to the card.

### Screen Modes
*   **Color Modes**: Check the color depths you want available to the Amiga (8-bit, 16-bit, 32-bit).
*   **Match Host Resolution**: If enabled, Amiberry attempts to map the RTG resolution to the host's native resolution.
*   **Scale**: Options to scale the RTG screen if it's smaller than the host screen.

## Note on P96
To use these features, you must install the **Picasso96** (P96) software on your emulated Amiga's hard drive and configure the `uaegfx` monitor driver.
