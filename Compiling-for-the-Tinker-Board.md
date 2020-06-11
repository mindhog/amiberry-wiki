### Requirements:
* This version has been tested with the Armbian Buster
mainline based kernel 4.19.y (https://www.armbian.com/tinkerboard/)

* It's also tested and works well with the ROTT (RetroPie On The Tinkerboard) image, which is based on TinkerOS:
https://www.tinkerboarding.co.uk/forum/thread-522-page-15.html

* You need 5v 3A power, or 5.25v 2.5A, probably best hooked directly to the 5v GPIO header on the Tinker board. Also, it's highly recommended that you use some sort of active cooling, to avoid throttling down due to high temperatures. Do not try to overclock if you don't have extra power.

***

### Compiling SDL2 for KMS
**Note:** If you're using the ROTT image, you can use the built-in RetroPie option to install Amiberry and skip these steps.
* Download SDL2, SDL2_ttf and SDL2_image (latest version should work)
* Make sure that you have uncommented all the deb-src in `/etc/apt/sources.list`, then do:
```
apt-update && apt dist-upgrade
```
and reboot
* Install build dependencies for SDL2: <br/>
`apt build-dep libsdl2 libsdl2-ttf libsdl2-image`<br/>
`apt remove -y libsdl2* --purge` <br/>
* Install dependencies for Amiberry: <br/>
`apt install libgbm-dev libxml2-dev libflac-dev libmpg123-dev libmpeg2-4-dev`
* Enter SDL2 source directory and compile it like this: <br/>
`./configure --enable-video-kmsdrm --disable-video-opengl --disable-video-x11 --disable-static && \`<br/>
`make -j$(nproc) && `<br/>
`sudo make install`<br/>

* Do this for both SDL2_ttf and SDL2_image <br/>
`./configure --disable-static && make -j $(nproc) && `<br />
`sudo make install-strip`<br/>

### Compiling amiberry
* Clone this repo: <br/>
`git clone https://github.com/midwan/amiberry` <br/>
* Go in the amiberry directory: <br/>
`cd amiberry` <br/>
* Compile the Tinkerboard target: <br/>
`make -j6 PLATFORM=RK3288` <br/>
* You'll find the executable in the same directory once compilation is finished

***

### Upgrading
* If you're running the ROTT image, you can use the built-in RetroPie option to upgrade the emulator and skip these steps.
* Go in the amiberry directory you had cloned earlier: `cd amiberry` (adjust for wherever you had it placed)
* Fetch the latest update history: `git fetch`
* Pull in the latest changes: `git pull`
* Cleanup any previously compiled objects `make clean`
* Compile the Tinkerboard target: `make -j6 PLATFORM=RK3288`
* You'll find the executable in the same directory once compilation is finished

***

### Known issues:
* Get a purple/pink line on the left part of the screen? Power down and up your monitor (it may take a few times)
* Want sound out of the 3.5mm audio jack?
`sudo apt install pulseaudio-utils pulseaudio`
edit `/etc/pulseaudio/default.pa`

Add at the end of the file
`load-module module-alsa-sink device=hw:1,2 sink_name=tinker_output` <br />
`set-default-sink 1`

Reboot or restart pulseaudio
`pulseaudio -k && pulseaudio --start`

Test sound with (change volume with alsamixer)
`speaker-test -c2`

