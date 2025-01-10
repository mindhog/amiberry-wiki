![PanelRTG](https://github.com/user-attachments/assets/88169b60-04d9-45ae-b704-71ae65e0b84b)

This panel allows you add a graphics card to your emulated Amiga (otherwise known as an RTG card).
Currently on the UAE Zorro II and Zorro III options are available, as Board types. These correspond to the "uaegfx" driver of the P96 package, which you will need to have installed in order to use these resolutions from inside the emulated environment. Both the free Aminet version or the newer iComp one of P96 can be used, as both as supported (including the newer features found in the iComp drivers).

The color modes dropdowns allow you to choose which pixel format will be used.

Some options here are not implemented, so they appear as disabled.

- Hardware vertical blank interrupt: If this option is enabled, an interrupt will be triggered in the emulated system on each vsync event under RTG modes.

- Hardware sprite emulation: This option will use the system cursor as the Amiga cursor in RTG modes, if supported. Please note that some systems do not support this, and you will only get a blank cursor instead, if this option is enabled. Due to SDL2 limitations, this currently only works well when the "Virtual Mouse driver" option from the Input panel, is enabled as well. Otherwise, you will get a blank cursor (in which case, you can disable this option).

- Multithreaded: Enabling this option will run the RTG updates in a separate system thread, which should improve performance (especially in high RTG resolutions).

The Refresh rate option allows you to select how the refresh rate for the emulated graphics card should behave:
- Chipset: (the default option) this will use the native chipset selected, for the refresh rate - PAL will use 50 Hz, NTSC will use 60 Hz.
- Default: this will use the default refresh rate for the selected RTG card. Usually that's 60 Hz always.
- 50/60/70/75: Use the selected refresh rate.

In most cases, leaving this to the default value (which is Chipset) should work fine.


