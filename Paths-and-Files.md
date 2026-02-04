# Paths and Files Reference

This page summarizes where Amiberry stores data and how to override defaults. For background on directory logic, see [Amiberry Directories](Amiberry-directories).

## Environment overrides

If set and valid, these environment variables override defaults:

- `AMIBERRY_DATA_DIR` (data files)
- `AMIBERRY_HOME_DIR` (user files: floppies, roms, etc.)
- `AMIBERRY_CONFIG_DIR` (configuration files)
- `AMIBERRY_PLUGINS_DIR` (plugin libraries)

## Common paths (default locations)

| Purpose | Default (Linux) | Default (macOS) |
|---|---|---|
| Config file (`amiberry.conf`) | `~/.config/amiberry/amiberry.conf` | `~/Amiberry/Configurations/amiberry.conf` |
| HOME dir (user data) | `~/Amiberry` | `~/Amiberry` |
| Configurations | `~/Amiberry/conf` | `~/Amiberry/Configurations` |
| Kickstarts / ROMs | `~/Amiberry/roms` | `~/Amiberry/Roms` |
| Floppies | `~/Amiberry/floppies` | `~/Amiberry/Floppies` |
| Hard drives | `~/Amiberry/harddrives` | `~/Amiberry/Harddrives` |
| CD-ROMs | `~/Amiberry/cdroms` | `~/Amiberry/CDROMs` |
| Save states | `~/Amiberry/savestates` | `~/Amiberry/Savestates` |
| Screenshots | `~/Amiberry/screenshots` | `~/Amiberry/Screenshots` |
| Logs | `~/Amiberry/amiberry.log` | `~/Amiberry/Amiberry.log` |
| XDG data dir | `~/.local/share/amiberry` | n/a |

> Note: On macOS the default folder names are capitalized (e.g. `Roms`, `Floppies`), while Linux uses lowercase.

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

Paths below are stored in `amiberry.conf` and managed via the [Paths panel](GUI:-Paths):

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
