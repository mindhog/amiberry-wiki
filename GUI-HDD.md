# HDD Panel (Hard Drives)

![PanelHDD](https://github.com/BlitterStudio/amiberry/assets/3877365/0b686d08-16e6-424b-97e3-0c46b19fa254)

This panel allows you to mount Hard Drives, CD-ROMs, and Host Directories into the emulated Amiga.

## Hard Drive List
Shows all currently mounted devices.
*   **Device Name**: e.g., `DH0`.
*   **Volume Label**: The name shown in Workbench.
*   **Path/File**: Location on your host system.

## Adding Content

### Add Hardfile (HDF)
Mounts a single Hard Disk File (`.hdf`).
*   **Path**: Select the `.hdf` file.
*   **Device Name**: (e.g., `DH0`).
*   **Bootability**: Priority (0 is default boot).
*   **Surface/Sectors/Reserve**: Geometry (usually Auto-detected).

### Add Directory (Hard Drive)
Mounts a folder on your host computer as an Amiga hard drive.
*   **Device Name**: e.g., `DH1`.
*   **Volume Label**: e.g., `Shared`.
*   **Path**: The folder on your PC/Pi/Mac.
*   *Note*: This is the easiest way to share files between the host and the Amiga.

### Add CD Drive
Mounts a CD image (`.cue`, `.iso`).
*   **IDE / SCSI**: Select the controller type (CD32 uses internal CD controller, A1200 usually IDE).

## Options
*   **Master Harddrive write protection**: Globally locks all HDDs as Read-Only.