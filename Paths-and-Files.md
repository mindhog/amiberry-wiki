# Paths and Files Reference

This page summarizes where Amiberry stores data and how to override defaults. For background on directory logic, see [Amiberry Directories](Amiberry-directories).

## Environment overrides

If set and valid, these environment variables override defaults on all platforms (Linux, macOS, Windows):

- `AMIBERRY_DATA_DIR` (data files)
- `AMIBERRY_HOME_DIR` (user files: floppies, roms, etc.)
- `AMIBERRY_CONFIG_DIR` (configuration files)
- `AMIBERRY_PLUGINS_DIR` (plugin libraries)

## Common paths (default locations)

| Purpose | Default (Linux) | Default (macOS) |
|---|---|---|
| HOME dir (user data) | `~/Amiberry` | `~/Documents/Amiberry` |
| Config file (`amiberry.conf`) | `~/.config/amiberry/amiberry.conf` | `~/Documents/Amiberry/Configurations/amiberry.conf` |
| Configurations | `~/Amiberry/conf` | `~/Documents/Amiberry/Configurations` |
| Kickstarts / ROMs | `~/Amiberry/roms` | `~/Documents/Amiberry/roms` |
| Floppies | `~/Amiberry/floppies` | `~/Documents/Amiberry/floppies` |
| Hard drives | `~/Amiberry/harddrives` | `~/Documents/Amiberry/harddrives` |
| CD-ROMs | `~/Amiberry/cdroms` | `~/Documents/Amiberry/cdroms` |
| Save states | `~/Amiberry/savestates` | `~/Documents/Amiberry/savestates` |
| Screenshots | `~/Amiberry/screenshots` | `~/Documents/Amiberry/screenshots` |
| Logs | `~/Amiberry/amiberry.log` | `~/Documents/Amiberry/amiberry.log` |
| XDG data dir | `~/.local/share/amiberry` | n/a |

> Note: On first run, if `~/Documents/Amiberry` does not exist, Amiberry will create it and automatically migrate any data from the previous location (`~/Library/Application Support/Amiberry`). If `AMIBERRY_HOME_DIR` is set, the migration is skipped and all paths use that directory instead.

## Case-sensitivity notes

- Linux filesystems are typically case-sensitive, so `roms` and `Roms` are different folders.
- macOS is often case-insensitive by default, but can be configured as case-sensitive. If you use a case-sensitive volume, match the exact folder names shown above.

## XDG data subdirectories

These are created under `XDG_DATA_HOME` (or `~/.local/share/amiberry`):

- `controllers` (gamecontrollerdb.txt)
- `whdboot`
- `ripper`
- `inputrecordings`
- `nvram`
- `videos`

## Additional paths managed by the GUI

Paths below are stored in `amiberry.conf` and managed via the [Paths panel](GUI-Paths):

- `controllers_path`
- `retroarch_config`
- `whdboot_path`
- `whdload_arch_path`
- `floppy_sounds_dir`
- `saveimage_dir`
- `ripper_path`
- `inputrecordings_dir`
- `nvram_dir`
- `plugins_dir`
- `video_dir`
- `themes_path`
- `shaders_path`

If you need to move or customize these, update them in the Paths panel and click **Rescan Paths**.
