# Floppy Panel

![PanelFloppy](https://github.com/BlitterStudio/amiberry/assets/3877365/29671d47-640a-4da2-a42e-151046460980)

This panel manages the emulation of the Amiga's floppy disk drives (DF0 to DF3).

## Drive Controls
For each drive (DF0, DF1, DF2, DF3):
*   **... (Browse)**: Click to select a floppy image (`.adf`, `.ipf`, `.dms`, `.zip`) to insert.
*   **Eject**: Ejects the current disk.
*   **Read-Only**: Toggles the write-protection tab on the emulated disk.
*   **Type**: Selects the drive mechanism (3.5" DD is standard).

## Global Options
*   **Drive Speed**: Controls how fast the drive operates.
    *   *100%*: Accurate speed (compatible).
    *   *Turbo*: Instant loading (breaks many games).
*   **Floppy Drive Sound**: Enables the mechanical drive noise (configured in the **Sound** panel).
*   **Save disk image**: If you modified a disk, this allows you to save the changes back to the image file (if it wasn't read-only).