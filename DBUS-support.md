# D-Bus Support

# D-Bus Support

Since version 5.6.5, Amiberry has optional D-Bus support for triggering events from external applications.

## Enabling support

D-Bus support is only available if `USE_DBUS` is defined at build time (both the Makefile and CMakeLists.txt have support for it). See [Compile from Source](Compile-from-source) if you build Amiberry yourself.

## Interface name

The D-Bus interface name is `com.blitterstudio.amiberry`.

## Supported Commands

### Basic Control
- **QUIT**: Exit Amiberry.
- **PAUSE**: Pause emulation.
- **RESUME**: Resume emulation.
- **RESET** (string: type): Reset emulation. Type can be "HARD", "KEYBOARD" or empty (Soft).

### State Management
- **SAVESTATE** (string: state_file, string: config_file): Save current state and config.
- **SCREENSHOT** (string: filename): Take a screenshot.

### Media Control
- **DISKSWAP** (string: disk_index, string: drive_index): Swap a disk from the disk list into a drive.
- **QUERYDISKSWAP** (string: drive_index): Get the index of the disk currently in the specified drive.
- **INSERTFLOPPY** (string: path, string: drive_index): Insert a floppy image file into a drive.
- **INSERTCD** (string: path): Insert a CD image.

### Extended Control (MCP / AI Integration)
- **GET_STATUS**: Returns status information (Paused state, Config name, Floppy disks).
- **GET_CONFIG** (string: option): Get a configuration value (e.g., `chipmem_size`, `fastmem_size`).
- **SET_CONFIG** (string: option, string: value): Set a configuration value (e.g., `floppy_speed`).
- **SEND_KEY** (int32: keycode, int32: state): Inject a key press (state: 1=down, 0=up).
- **READ_MEM** (uint32: addr, int32: width): Read memory (width: 1, 2, or 4 bytes).
- **WRITE_MEM** (uint32: addr, int32: width, uint32: value): Write memory (width: 1, 2, or 4 bytes).

## Implementation Details
The implementation uses a dispatch map for efficient command handling and standard `libdbus` integration.
For more details, see [src/osdep/amiberry_dbus.cpp](../src/osdep/amiberry_dbus.cpp).
