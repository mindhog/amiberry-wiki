# RetroArch Commands

When RetroArch controller mapping is enabled, Amiberry can read HotKey bindings from a RetroArch controller `.cfg` and use them for common emulator actions.

This page covers controller hotkeys for standalone Amiberry. For the RetroArch/libretro core's content loading and path behavior, see [Libretro Core](Libretro-Core).

## Prerequisites

- RetroArch controller mapping enabled (see [Setting up Input Controllers](Setting-up-Input-Controllers)).
- A controller mapping `.cfg` file available to Amiberry (set the path in the [Paths panel](GUI-Paths)).

## Setting a HotKey

The HotKey button is used by Amiberry (and RetroArch) to allow additional functions with a button chord (HotKey + another button).

Set the HotKey in the controller `.cfg` file:
```
input_enable_hotkey_btn = "0"
```

Then add functions that are triggered when held with the HotKey:
```
input_menu_toggle_btn = "12"
input_reset_btn = "14"
input_exit_emulator_btn = "3"
```

It is common (but not required) to map HotKey to **Select** and combine it with **Start** to quit (START+SELECT).

## Available HotKey Functions

### Quit Key (exit emulator)
- HotKey + button quits the emulator while running.
- The same button can also be used to quit from the GUI.
- Enabled by default.

### Menu Key (menu toggle)
- HotKey + button returns to the Amiberry GUI while running.
- The same button can also return to emulation from the GUI.
- Enabled by default.

### Reset Key
- HotKey + button resets the emulated Amiga.
- Not enabled by default.

## Not yet supported

RetroArch HotKey functions for SaveState loading/saving and changing the current SaveState slot are not currently supported by Amiberry.

## Enabling or disabling RetroArch commands

You can enable/disable specific RetroArch commands in the [Misc panel](GUI-Misc). These settings are stored in the saved `.uae` file.
