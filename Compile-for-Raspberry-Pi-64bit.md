Raspberry Pi 3 and 4 supports running 64bit OS. There's not a official support yet, but there are both Arch Linux ARM for the Pi3 and Manjaro ARM for the Pi4, there's also a beta Raspberry Pi OS (previously called Raspbian) that supports both Pi3 and Pi4.

### Arch Linux ARM and Manjaro
After installation start by updating the system and then installing the needed dependencies: <br />
`sudo pacman -Suy && reboot` <br />
`sudo pacman -S base-devel git sdl2 sdl2_ttf sdl2_image libxml2 flac mpg123 libmpeg2 `

### Raspberry Pi OS
Install the same packages as you would for 32bit.
`sudo apt-get install libsdl2-dev libsdl2-ttf-dev libsdl2-image-dev libxml2-dev libflac-dev libmpg123-dev libpng-dev libmpeg2-4-dev`


Fetch amiberry and compile it like this:
`make PLATFORM=pi64 -j4` (only use -j4 if you have >=2GB memory )

You can run amiberry both under X11 and KMS (console).
If running it with KMSDRM, make sure `amiberry.conf` has `use_sdl2_render_thread=no`

### DispmanX 
You could also use this unsupported way of speeding up the emulation somewhat by using DispmanX, but it requires additional packages for Arch Linux ARM and Manjaro. On Raspberry Pi OS this is not needed. You only need to run the `make`  command.

First of all, you will need CMake installed in the system:
`sudo pacman -S cmake`

Then we can clone the following resository:
`git clone https://github.com/raspberrypi/userland.git`<br />
`cd userland` <br />
`./buildme --aarch64` <br />
Compile amiberry like so: <br />
`make PLATFORM=pi64-dispmanx`

Create the file `/etc/udev/rules.d/10-vchiq-permissions.rules`
and insert: `SUBSYSTEM=="vchiq",GROUP="video",MODE="0660"`

Add yourself into the `video` group if you're not already there: `sudo usermod -a -G video [your_username]` 
Reboot, then you are ready to start amiberry.