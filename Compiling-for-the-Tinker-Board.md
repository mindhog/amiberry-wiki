### Requirements:
* This version has been tested with the Armbian system image:
https://dl.armbian.com/tinkerboard/Debian_stretch_next.7z

* It's also tested and works well with the ROTT (RetroPie On The Tinkerboard) image, which is based on TinkerOS:
https://www.tinkerboarding.co.uk/forum/thread-522-page-15.html

* Any kernel that supports the Mali GPU userspace drivers should work, check if you've got `/dev/mali0`.

* You need 5v 3A power, or 5.25v 2.5A, probably best hooked directly to the 5v GPIO header on the Tinker board. Also, it's highly recommended that you use some sort of active cooling, to avoid throttling down due to high temperatures. Do not try to overclock if you don't have extra power.

***

### Compiling
**Note:** If you're using the ROTT image, you can use the built-in RetroPie option to install Amiberry and skip these steps.
* Download SDL2, SDL2_ttf and SDL2_image (latest version should work)
* Download `libmali-rk-dev_1.6-1_armhf.deb` and `libmali-rk-midgard-t76x-r14p0-r0p0-wayland_1.6-1_armhf.deb` from https://github.com/rockchip-linux/rk-rootfs-build/tree/master/packages/armhf/libmali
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
* Install the libmali packages you downloaded earlier: <br/>
`dpkg -i libmali-rk-dev_1.6-1_armhf.deb libmali-rk-midgard-t76x-r14p0-r0p0-wayland_1.6-1_armhf.deb`
* Enter SDL2 source directory and compile it like this: <br/>
`./configure --enable-video-kmsdrm --disable-video-opengl --disable-video-x11 && \`<br/>
`make -j$(nproc) && `<br/>
`make install DESTDIR=$(pwd)/dest && `<br/>
`find dest \( -name '*.a' -o -name '*.la' \) -delete && `<br />
`find dest -name '*.so*' -exec strip {} \; && `<br />
`sudo cp -a dest/usr/local /usr`

* Do this for both SDL2_ttf and SDL2_image <br/>
`./configure && make -j $(nproc) && `<br />
`make install-strip DESTDIR=$(pwd)/dest && `<br/>
`find dest \( -name '*.a' -o -name '*.la' \) -delete && `<br />
`sudo cp -a dest/usr/local /usr`

* Clone this repo: <br/>
`git clone https://github.com/midwan/amiberry` <br/>
* Go in the amiberry directory: <br/>
`cd amiberry` <br/>
* Compile the Tinkerboard target: <br/>
`make -j6 PLATFORM=tinker` <br/>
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
* Get a purple/pink line on the left part of the screen? Power down and up your monitor (it may take a few times)
* Want sound out of the 3.5mm audio jack?
`sudo apt install pulseaudio-utils pulseaudio`
edit `/etc/pulseaudio/default.pa`

Add at the end of the file
`load-module module-alsa-sink device=hw:0,2 sink_name=tinker_output` <br />
`set-default-sink 1`

Reboot or restart pulseaudio
`pulseaudio -k` or <br />
`pulseaudio --start`

Test sound with (change volume with alsamixer)
`speaker-test -c2`

