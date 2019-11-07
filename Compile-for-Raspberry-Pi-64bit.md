Raspberry Pi 3 and 4 supports running 64bit OS. There's not a official support yet, but both Arch Linux ARM and Manjaro ARM (which is a Arch Linux derivative) has a variant. Arch Linux only supports (at this time) 64bit on Raspberry Pi 3, while Manjaro ARM supports 64bit (only?) Raspberry Pi 4. 

After installation start by updating the system and then installing the needed dependencies: <br />
`pacman -Suy && reboot` <br />
`pacman -S base-devel git sdl2 sdl2_ttf sdl2_image libxml2 flac mpg123 libmpeg2 `

Fetch amiberry (at the time of this, you need to checkout the dev-branch) and compile it like this:
`git clone https://github.com/midwan/amiberry.git -b dev amiberry-dev && cd amiberry-dev` <br />
`make PLATFORM=pi64 -j4` (only use -j4 if you have >=2GB memory )

You can run amiberry both under X11 and KMS (console).
If running it with KMSDRM, make sure `amiberry.conf` has `use_sdl2_render_thread=no`

### Troubleshooting
Have problem with the sound sounding like garbage?
Add `tsched=0`into /etc/pulse/default.pa like this: <br />
`.ifexists module-udev-detect.so`<br />
`load-module module-udev-detect tsched=0` <br />
`.else`

## DispmanX
You could also use this very unsupported way of speeding up the emulation by using DispmanX, but it requires some fiddeling.

`git clone https://github.com/raspberrypi/userland.git`<br />
`cd userland`

IF you system does not have the `arch` command (Arch Linux and Manjaro doesnt, but Ubuntu might have) edit `buildme` and replace `arch` after `ARCH=` with `$(uname -m)`

`./buildme --aarch64`<br />
Compile amiberry like so:<br />
`make PLATFORM=pi64-dispmanx`

Create the file `/etc/udev/rules.d/10-vchiq-permissions.rules`
and insert: `SUBSYSTEM=="vchiq",GROUP="video",MODE="0660"`
Add yourself into the `video` group if your not already there: `usermod -a -G video [your_username]` 
Reboot, then you are ready to start amiberry.