**Note - These instructions are only needed when you want to compile SDL2 for running it on KMSDRM / Console on Raspberry Pi Bullseye or Buster**
If you are running on Raspberry Pi OS Desktop  (previously called Raspbian) or Armbian Desktop you can just install the SDL2 packages from the official repositories. These instructions do not apply if you run Arch Linux ARM or Manjaro ARM, as the SDL2 version they bundle already supports running SDL2 applications in KMSDRM.

**Important note:** 

It's recommended that you use the "**fkms**" video driver on the RPI (kms is default on Raspberry Pi OS Bullseye), to be able to use both the "**KMSDRM**" backend and "**DispmanX**" at the same time. If you have the **full KMS** Driver activated instead, then you cannot use any **DispmanX** target since that is disabled with that video driver automatically. Keep in mind that the Legacy driver does not work on Raspberry Pi 4.

Currently, the best-performing version on the RPI, is one using the DispmanX back-end with SDL2 (configured for KMSDRM). That said, the performance  gain from running in KMSDRM is neglectable for most use cases.

#### Fetch and install the latest updates
`sudo apt update && sudo apt dist-upgrade -fu && sudo reboot`

#### Install requirements

`sudo apt install gcc g++ debhelper fcitx-libs-dev libasound2-dev libdbus-1-dev libegl1-mesa-dev libdrm-dev libgbm-dev libgl1-mesa-dev libgles-dev libpulse-dev libudev-dev libibus-1.0-dev libsndio-dev libwayland-dev libx11-dev libxcursor-dev libxext-dev libxfixes-dev libxi-dev libxinerama-dev libxkbcommon-dev libxrandr-dev libxss-dev libxxf86vm-dev libxt-dev libxv-dev libsamplerate0-dev wayland-protocols
`

This will build SDL with support for KMSDRM, x11, vulkan and wayland.

Download the latest version of [SDL2](https://libsdl.org/download-2.0.php), choose the tar file, unpack, enter the directory and run: 

`dpkg-buildpackage -b -j$(nproc)`

You'll then get a couple of .deb packages in the parent directory. Install them like this (filenames may differ):

`sudo dpkg -i libsdl2-2.0-0_2.0.18_arm64.deb libsdl2-dev_2.0.18_arm64.deb`
You don't need `libsdl2-dbg_2.0.18_arm64.deb` and you only need the -dev package if you're compiling amiberry yourself. 

You can now install libsdl2-ttf(-dev) and libsdl2-image(-dev) using apt.