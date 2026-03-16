# Paths Panel

![PanelPaths](images/panel_paths.png)

Configures the directories and files Amiberry uses to locate ROMs, configurations, disk images, and other resources.

## Path Settings

Each path entry shows a label, an editable text field, and a `...` browse button that opens a directory or file picker. Paths shown in red indicate the directory or file does not exist.

### System ROMs
* Directory where Kickstart ROM files are stored
* Amiberry scans this directory to populate the ROM list in the ROM panel

### Configuration files
* Directory where `.uae` configuration files are saved and loaded
* Corresponds to the list shown in the Configurations panel

### NVRAM files
* Directory for non-volatile RAM files used by CD32 and CDTV emulation

### Plugin files
* Directory for plugin files (e.g., FloppyBridge drivers)

### Screenshots
* Directory where screenshots are saved when using the screenshot function

### State files
* Directory where save state files (`.uss`) are stored and loaded from

### Controller files
* Directory containing SDL game controller mapping files (`gamecontrollerdb.txt`)

### RetroArch config file
* Path to the RetroArch configuration file (`.cfg`)
* Used to import RetroArch controller mappings

### WHDBoot files
* Directory containing WHDLoad boot files (WHDLoad executable, JST, AmiQuit, boot-data.zip, and RTB files)

### WHDLoad Archives (LHA)
* Directory where WHDLoad game archives (`.lha`) are stored
* Used by the Quickstart panel's WHDLoad auto-config feature

### Floppies path
* Default directory opened when browsing for floppy disk images

### CD-ROMs path
* Default directory opened when browsing for CD image files

### Hard drives path
* Default directory opened when browsing for hard drive image files

## Logging Options

### Enable logging
* Writes debug and diagnostic information to a log file
* Useful for troubleshooting emulation issues

### Log to console
* Also outputs log messages to the terminal/console in addition to the log file

### Logfile path
* Path to the log file where messages are written when logging is enabled

## Actions

### Rescan Paths
* Rescans the ROM directory and updates the ROM list
* Reinitializes joystick/gamepad devices
* Recreates ROM symlinks

### Update WHDBooter files
* Downloads the latest WHDLoad executable, JST, AmiQuit, boot-data.zip, Kickstart RTB files, and the WHDLoad game database XML from the Amiberry GitHub repository

### Update Controllers DB
* Downloads the latest `gamecontrollerdb.txt` from the SDL_GameControllerDB repository and reinitializes joystick devices
