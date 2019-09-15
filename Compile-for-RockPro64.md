Start with MrFixit2001's minimal image, which includes the Mali drivers:
https://github.com/mrfixit2001/debian_builds/releases

(make sure you pick the right image for your board!)

Start with updating the system packages:
```
sudo apt update && sudo apt upgrade -y
sudo apt install mercurial
```

Install the necessary dependencies:
```
sudo apt build-dep libsdl2 libsdl2-ttf libsdl2-image
sudo apt remove -y libsdl2* --purge
sudo apt install libgbm-dev libxml2-dev libflac-dev libmpg123-dev libmpeg2-4-dev
```

Then follow these steps to download and configure SDL2:
```
mkdir projects && cd projects
hg clone https://hg.libsdl.org/SDL
cd SDL
./configure --enable-video-kmsdrm --disable-video-opengl --disable-video-x11
make -j4 && sudo make install
```

Once SDL2 is compiled and installed, you can also add SDL2-image:
```
cd ~/projects
wget https://libsdl.org/projects/SDL_image/release/SDL2_image-2.0.4.tar.gz
tar zxvf SDL2_image-2.0.4.tar.gz
cd SDL2_image-2.0.4
./configure
make -j4 && sudo make install
```
Then we need to do the same for SDL2-ttf:
```
cd ~/projects
wget https://libsdl.org/projects/SDL_ttf/release/SDL2_ttf-2.0.14.tar.gz
tar zxvf SDL2_ttf-2.0.14.tar.gz
cd SDL2_ttf-2.0.14
./configure
make -j4 && sudo make install
```
Ready! Now you can clone Amiberry and compile it:
```
cd ~/projects
git clone https://github.com/midwan/amiberry
cd amiberry
make -j4 PLATFORM=RK3399
```

If you get any errors about the display driver, try running 
```
sudo /usr/lib/arm-linux-gnueabihf/install_mali.sh
```