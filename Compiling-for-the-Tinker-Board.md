**Note: This version is still WIP, and the guide here goes with that. It will adapt and change in the future!**

### Requirements:
* This version has been tested with the Armbian system image:
https://dl.armbian.com/tinkerboard/Debian_stretch_next.7z

* It's also tested and works well with the ROTT (RetroPie On The Tinkerboard) image, which is based on TinkerOS:
https://www.tinkerboarding.co.uk/forum/thread-522-page-15.html

* Any kernel that supports the Mali GPU userspace drivers will work, but if it doesn't please try the kernel mentioned above.

* You need 5v 3A power, or 5.25v 2.5A, probably best hooked directly to the 5v GPIO header on the tinkerboard. Also, it's highly recommended that you use some sort of active cooling, to avoid throttling down due to high temperatures.

***

### Compiling
* If you're using the ROTT image, you can use the built-in RetroPie option to install Amiberry and skip these steps.
* Clone this repo: `git clone https://github.com/midwan/amiberry`
* Go in the amiberry directory: `cd amiberry`
* Compile the Tinkerboard target: `make -j6 PLATFORM=tinker`
* You'll find the executable in the same directory once compilation is finished

***

### Upgrading
* If you're running the ROTT image, you can use the built-in RetroPie option to upgrade the emulator and skip these steps.
* Go in the amiberry directory you had cloned earlier: `cd amiberry` (adjust for wherever you had it placed)
* Fetch the latest update history: `git fetch`
* Pull in the latest changes: `git pull`
* Cleanup any previously compiled objects `make clean`
* Compile the Tinkerboard target: `make -j6 PLATFORM=tinker`
* You'll find the executable in the same directory once compilation is finished

***

### Known issues:
* If you set CPU to Fastest Possible, the frame rate is below the normal (less than 50 FPS for ECS/AGA, less than 60 FPS for P96 modes). The CPU performance is good, but you can't use it for games/demos. Use a lower CPU speed setting for that (e.g. 25 MHz).