**Note - These instructions are only needed when you want to compile SDL2 for running it on KMSDRM / Console on Raspberry Pi Bullseye or Buster**
If you are running on Raspberry Pi OS Desktop  (previously called Raspbian) or Armbian Desktop you can just install the SDL2 packages from the official repositories. These instructions do not apply if you run Arch Linux ARM or Manjaro ARM, as the SDL2 version they bundle already supports running SDL2 applications in KMSDRM.

**Important note:** 

It's recommended that you use the "**fkms**" video driver on the RPI (kms is default on Raspberry Pi OS Bullseye), to be able to use both the "**KMSDRM**" backend and "**DispmanX**" at the same time. If you have the **full KMS** Driver activated instead, then you cannot use any **DispmanX** target since that is disabled with that video driver automatically. Keep in mind that the Legacy driver does not work on Raspberry Pi 4.

Currently, the best-performing version on the RPI, is one using the DispmanX back-end with SDL2 (configured for KMSDRM). That said, the performance  gain from running in KMSDRM is neglectable for most use cases.

### Follow these steps to download, compile and install SDL2 from source:

`sudo apt update && sudo apt upgrade`

(Minimal requirements)

`sudo apt install libfreetype6-dev libgl1-mesa-dev libgles2-mesa-dev libdrm-dev libgbm-dev libudev-dev libasound2-dev liblzma-dev libjpeg-dev libtiff-dev libwebp-dev build-essential libpulse-dev libibus-1.0-dev debhelper libpng-dev`

Download the latest version of [SDL2](https://libsdl.org/download-2.0.php), choose the tar-file, unpack, enter the directory and run: 

`dpkg-buildpackage`

You'll then get a couple of .deb packages in the parent directory. Install them like this (filenames may differ):

`sudo dpkg -i libsdl2-2.0-0_2.0.18_arm64.deb libsdl2-dev_2.0.18_arm64.deb`
You don't need `libsdl2-dbg_2.0.18_arm64.deb`