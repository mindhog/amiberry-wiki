# Requirements
* Raspbian Jessie or later (might work on other distros as well, but this is what is mostly tested against)
* SDL1 (Raspberry Pi only!) or SDL2 (any platform)
* SDL1: Legacy or FKMS driver (for Raspberry Pi)
* SDL2: Any supported driver for your system (note: if you want to run it from the console on the Raspberry Pi, you need to compile SDL2 from source - see https://github.com/midwan/amiberry/wiki/Compile-SDL2-from-source)

# So many targets, which one should I pick?
We have several targets available to cover different scenarios.
As a rule of thumb, you can follow the below guide to choose the right one for you:

### If you're using a Raspberry Pi:
- Are you using the Legacy video driver? Then pick **SDL1 + Dispmanx**
- Are you using the FKMS video driver? Either **SDL1 + Dispmanx** or **SDL2 + Dispmanx** (**note**: you'll have to compile SDL2 from source to with `--disable-video-rpi --enable-video-kmsdrm`).
- Are you using the Full KMS driver and/or want to run it windowed under X11? Pick the **SDL2** target.

### If you're using another board: 
- There's no Dispmanx target (it's specific to RPI), so just pick the SDL2 target for your platform

### If your platform doesn't have a dedicated target in the Makefile:
- Depending on your platforms architecture (CPU, FPU, GPU), one of the existing SDL2 targets might work for you. You'll have to experiment a bit and see.

### If you want your platform added in the list of officially supported targets:
- We'd be happy to have Amiberry running on as many devices as possible. Please donate a board for development and we can try to port Amiberry on it!
