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

All required dependencies for compiling Amiberry can be installed with the following commands;

```
sudo apt install libxml2-dev libflac-dev libmpg123-dev libmpeg2-4-dev
```

If you wish to compile SDL2 from source, you will need to consult the separate page for this topic; https://github.com/midwan/amiberry/wiki/Compile-SDL2-from-source

Otherwise, you can install SDL2 from the repositories:

```
sudo apt install libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev
```

## Download Amiberry 

The following lines will download the Amiberry `dev` branch source, in a new directory named `amiberry`:

```
git clone https://github.com/midwan/amiberry -b dev
```

## Compiling the Source

The following commands will then navigate to the Amiberry location and compile the executable for the RPI4 platform:
```
cd amiberry
make -j2 PLATFORM=rpi4
```

## Moving the Executable and Data Files

You will need to move the contents of the directory (excluding the `src` folder) to your desired install location.

Files within `whdboot` and `data` may have been changed, and although in many cases a simple executable swap will be fine, it is also possible that there are requirements in these folders which will need moving/updating.

To simply update the executable for a Raspberry Pi 3 on the RetroPie distribution, you can perform the following operations:

```
cd amiberry
sudo rm /opt/retropie/emulators/amiberry/amiberry
sudo cp amiberry /opt/retropie/emulators/amiberry/
```

You may also wish to remove the development folder once you have completed this process:

```
sudo rm -R amiberry
```
