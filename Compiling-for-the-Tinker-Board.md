**Note: This version is still WIP, and the guide here goes with that. It will adapt and change in the future!**

Current Requirements:
* This version has been tested with the Armbian system image:
https://dl.armbian.com/tinkerboard/Debian_stretch_next.7z

* It's possible that any kernel that supports the Mali GPU userspace drivers will work, but if it doesn't please try this kernel. It hasn't been tested on TinkerOS yet.

* You need 5v 3A power, or 5.25v 2.5A, probably best hooked directly to the 5v GPIO header on the tinkerboard.  If you get it working without this, cool. But I have found I needed this to keep the Tinkerboard stable with or without emulation.

***
Known issues:
* If you set CPU to Fastest Possible, the frame rate is below the normal (less than 50 FPS for ECS/AGA, less than 60 FPS for P96 modes). The CPU performance is good, but you can't use it for games/demos. Use a lower CPU speed setting for that (e.g. 25 MHz).