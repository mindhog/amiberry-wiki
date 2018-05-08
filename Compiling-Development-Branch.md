Some users may wish to take advantage of the latest changes to Amiberry by compiling the latest development branch for testing new features. This brief guide will enable to do this as a one-time event through limited command line or SSH access. 

**Disclaimer:** As the name suggests, the Development branch is in constant update, and as such is not a 'stable' release version. If you are uncomfortable with this process, or unable to revert your install to a previous working state, please do not attempt to install the development version, as this may contain bugs or issues which have yet to be resolved.

Due to the general practice of code compiling being a requirement for development, Amiberry's developers will not provide support for compiling the development branch, but will gladly update this guide with any recommended changes.


# Overview

The following steps will need to be performed:

1. Install the necessary dependencies for building Amiberry
2. Create a working directory for Amiberry 'dev' branch on your machine
3. Download the GitHub repo to your working directory
4. Compile the source
5. Copy the compiled executable to your Amiberry install location.

This does not create a local Git repository for Amiberry, and so this guide should not be used if you are looking to contribute to emulator development.


## Dependency Install

All required dependencies for compiling the default SDL1 version of Amiberry can be installed with the following commands;

```
sudo apt-get install libxml2-dev
sudo apt-get install libflac-dev
sudo apt-get install libmpg123-dev
sudo apt-get install libmpeg2-4-dev
```

For the default, SDL1 version of Amiberry, you will additionally need to install the following;

```
sudo apt-get install libsdl1.2-dev
sudo apt-get install libguichan-dev
sudo apt-get install libsdl-ttf2.0-dev
sudo apt-get install libsdl-gfx1.2-dev
```

If you wish to compile the SDL2 version of Amiberry, you will instead need to consult the seperate page for this topic; https://github.com/midwan/amiberry/wiki/Compile-SDL2-from-source


## Working Directory Setup

It is ideal to create a working folder for Amiberry from your home location;

```
cd ~
mkdir amiberry
cd amiberry
```

## Download Amiberry 

The following lines will download the Amiberry source, unpack and remove the source archive:

```
cd ~/amiberry/
sudo wget https://github.com/midwan/amiberry/archive/dev.zip
sudo unzip dev.zip
sudo rm dev.zip
```

## Compiling the Source

The following commands will then navigate to the unpacked Amiberry location and compile the executeable:
```
cd ~/amiberry/amiberry-dev
sudo make -j 2
```

**Note:** Amiberry will name it's  according to the target platform specified and therefore you should take note of the named file which is created from the compile. The default platform to compile for is the SDL1 version for the Pi 3. Any other platform should be specified with `PLATFORM=XYX` (Where XYZ is one of the available targets.)

For example:  `amiberry-rpi3-sdl1` will be created by-default when compiling for the Raspberry Pi 3 with no alternative target specified.


## Moving the Executable and Data Files

You will need to move the contents of the directory (excluding the `src` folder) to your desired install location.

Files within `whdboot` and `data` may have been changed, and although in many cases a simple executable swap will be fine, it is also possible that there are requirements in these folders which will need moving/updating.

To simply update the executable for a Raspberry Pi 3 on the RetroPie distribution, you can perform the following operations:

```
cd ~/amiberry/amiberry-dev
sudo rm /opt/retropie/emulators/amiberry/amiberry-rpi3-dev
sudo cp amiberry-rpi3-sdl1 /opt/retropie/emulators/amiberry/amiberry-rpi3-sdl1
```

You may also wish to remove the development folder once you have completed this process:

```
cd ~/amiberry/
sudo rm -R amiberry-dev
```
