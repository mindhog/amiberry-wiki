The config file structure has been updated to match WinUAE's standard closer.

Configs created with older versions of the emulator (prior to v2.11) might need to be recreated manually, especially if you have problems with them. The recommended approach is to start with a Quickstart option that is closer to your target system, then modify it further before saving it again.

Specifically here's a list of options that were changed:

The following options were removed:
- `pandora_horizontal_offset`
- `pandora_vertical_offset`
- `pandora_cpu_speed`
- `pandora_hide_idle_led`
- `pandora_tapdelay`
- `pandora_customcontrols`
- `gfx_fullscreen_ratio`

The following options were introduced:
- `vertical_offset`
- `scaling_method` (only for SDL2 versions)
- `open_gui`
- `quit_amiberry`
- `action_replay`
- `fullscreen_toggle`
- `input_analog_remap`
- `use_retroarch_quit`
- `use_retroarch_menu`
- `use_retroarch_reset`
- `use_retroarch_statebuttons`

The key assignment options were modified to use a string representation of the keys, instead of their keycodes.
For example, the `Enter GUI` function is now assigned to `F12` instead of F12's keycode.