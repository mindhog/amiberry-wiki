# Paths Panel

![PanelPaths](https://github.com/user-attachments/assets/00ad446e-b615-45ca-a53c-6972ba50a5fc)

This panel allows you to configure the directories where Amiberry looks for resources (ROMs, configurations, etc.) and where it saves files (screenshots, savestates).

## Resource Paths

*   **System ROMs**: Location of Amiga Kickstart ROMs. Amiberry scans this folder recursively.
*   **Configuration files**: Location for `.uae` config files and the main `amiberry.conf` (startup settings).
*   **NVRAM files**: Storage for CDTV/CD32 non-volatile RAM.
*   **Plugins path**: Location for external plugins like `capsimg.so` (IPF support) or `libfloppybridge.so`.
*   **Controllers path**: Location for custom controller mapping files (`.cfg`) and the `gamecontrollerdb.txt`.
*   **WHDBoot files**: Path to Amiberry's WHDLoad Booter data (XML and scripts).

## Media Paths (Defaults)

These set the default starting directories for file dialogs:
*   **WHDLoad Archives (LHA)**: Default location for `.lha` games.
*   **Floppies path**: Default location for `.adf`, `.ipf`, etc.
*   **CD-ROMs path**: Default location for CD images (`.cue`, `.iso`).
*   **Hard drives path**: Default location for HDFs or directory hard drives.

## Output Paths

*   **Screenshots**: Directory where captured screenshots are saved.
*   **Save state files**: Directory for savestate files.

## Logging

*   **Logging**: Enables logging to a file. Defaults to `amiberry.log` in the application directory.
    *   *Note*: Ensure Amiberry has write permissions to this directory.
*   **Log to console**: Outputs log messages to the terminal/console instead of a file. (Command line equivalent: `--log`).

## Actions

*   **Rescan Paths**: Forces a rescan of the System ROMs folder and specific resource paths. Use this after adding new Kickstart files.
*   **Update WHDBooter files**: Downloads the latest WHDLoad executables, boot data, kickstart RTB files, and `whdload_db.xml` (requires internet). The XML database is used for the WHDLoad Auto-booter.
*   **Update Controllers DB**: Downloads the latest Community `gamecontrollerdb.txt` for improved controller compatibility.

## Notes

*   On macOS, the default paths are under `~/Library/Application Support/Amiberry/`, which contains a space in the path. This is handled correctly by Amiberry for all operations including file downloads.