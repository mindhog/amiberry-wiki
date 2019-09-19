Raspberry Pi 3 and 4 supports running 64bit OS. There's not a official support yet, but both Arch Linux ARM and Manjaro ARM (which is a Arch Linux derivative) has a variant. Arch Linux only supports (at this time) 64bit on Raspberry Pi 3, while Manjaro ARM supports (only?) Raspberry Pi 4. 

After installation start by updating the system and then installing the needed dependencies: <br />
`pacman -Suy && reboot` <br />
`pacman -S base-devel git sdl2 sdl2_ttf sdl2_image libxml2 flac mpg123 libmpeg2 `

Fetch amiberry (at the time of this, you need to checkout the dev-branch) and compile it like this:
`git clone https://github.com/midwan/amiberry.git -b dev amiberry-dev && cd amiberry-dev` <br />
`make PLATFORM=pi64 -j4` (only use -j4 if you have >=2GB memory )

At this time KMSDRM is NOT supported. You must run X11.

* Troubleshooting
Have problem with sound?
Add `tsched=0`into /etc/pulse/default.pa like this: <br />
`.ifexists module-udev-detect.so`<br />
`load-module module-udev-detect tsched=0` <br />
`.else`