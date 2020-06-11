**Note - These instructions are only needed when you want to compile SDL2 for running it on KMSDRM / Console**
If you are running on Raspberry Pi OS Desktop  (previously called Raspbian) or Armbian Desktop you can just install the SDL2 packages from the official repository in that case, using the following:
```
sudo apt install libsdl2-dev libsdl2-ttf-dev libsdl2-image-dev
```
These instructions does not apply if you run Arch Linux ARM or Manjaro ARM, as the SDL2 version they bundle already supports running SDL2 applications in KMSDRM.

**Important note:** 

It's recommended that you use the "**fkms**" video driver on the RPI, to be able to use both the "**KMSDRM**" backend and "**Dispmanx**" at the same time. If you have the **full KMS** Driver activated instead, then you cannot use any **Dispmanx** target since that is disabled with that video driver automatically. Keep in mind that the Legacy driver does not work on Raspberry Pi 4.

Currently, the best-performing version on the RPI, is one using the DispmanX back-end with SDL2 (configured for KMSDRM).

### Follow these steps to download, compile and install SDL2 from source:

`sudo apt-get update && sudo apt-get upgrade`

(Minimal requirements)

`sudo apt-get install libfreetype6-dev libgl1-mesa-dev libgles2-mesa-dev libdrm-dev libgbm-dev libudev-dev libasound2-dev liblzma-dev libjpeg-dev libtiff-dev libwebp-dev git build-essential`

(...or for the full list of requirements, also add the below)

`sudo apt-get install gir1.2-ibus-1.0 libdbus-1-dev libegl1-mesa-dev  libibus-1.0-5 libibus-1.0-dev libice-dev libsm-dev libsndio-dev libwayland-bin libwayland-dev libxi-dev libxinerama-dev libxkbcommon-dev libxrandr-dev libxss-dev libxt-dev libxv-dev x11proto-randr-dev x11proto-scrnsaver-dev x11proto-video-dev x11proto-xinerama-dev`

Download the latest version of SDL2, SDL2_ttf and SDL2_image and unpack them. Enter the source directory and do something like this:  

`./configure --enable-video-kmsdrm --disable-video-rpi &&` <br/>
`make -j$(nproc) && `<br/>
`sudo make install`<br/>

### SDL2_image and SDL2_ttf 

`./configure && make -j $(nproc) && `<br />
`sudo make install`<br/>

`sudo ldconfig -v`<br/>
