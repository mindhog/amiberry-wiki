Depending on what distro you're running on, Amiberry can be upgraded to the latest version by following these steps:

## RetroPie
Use the included `RetroPie-Setup` tool and find Amiberry under the "Optional" packages.

You can use either "Update from binary" or "Update from source" to get the latest version.
Please note that "Update from binary" will get you a binary version that the RetroPie team has compiled, so we have no control over that.
"Update from source" is currently fixed to only deliver v3.3 from RetroPie-Setup, so until they update their script, you cannot get a newer version that way.

### For advanced users
Currently, RetroPie is hardcoded to install only version 3.3 of Amiberry. If you'd like to use the latest Amiberry version, you'll have to follow these steps:

- Download and extract the latest release binary for Retropie (e.g. `amiberry-v5.0-rpi4-dmx-32bit-retropie.zip`). Make sure you get the one that mentions Retropie in the filename!
- Copy the newer `amiberry` binary from the ZIP archive to your system (by default in `/opt/retropie/emulators/amiberry`). Change permissions on it to 755.
- Copy all new files under the extracted ZIP's `data` directory, to your installation (by default that would be `/opt/retropie/emulators/amiberry/data/`. This is required for the GUI, as new items have been added since v3.3.
- (Optional) copy the `abr` directory to your installation: `/opt/retropie/emulators/amiberry`. This is used by the new disk information GUI option, which can show you the disk's Bootblock data.
- (Optional) to keep things clean, you may want to create a directory `amiga` under your `BIOS` directory, so you can move your kickstart file(s) in there. If you do that, make sure you update the relevant Path in Amiberry's config as well (in the GUI, Paths Panel - or if you prefer to edit the file, it's in `conf/amiberry.conf`). Not required, but helps to keep things organized as there can be a lot of kickstart files in there.
- Copy the AROS Kickstart ROM files in your Kickstarts directory. If you followed the step above, that would be in `BIOS/amiga`, otherwise by default it would be in `BIOS`.
- Copy the file `amiberry.conf` from the ZIP archive to your installation, overwriting it. This fixes some older config values that would be invalid, such as default Height (used to be 50% of actual). Keep in mind however, that if you had made modifications to this file, they would be lost this way and you'll have to apply them again. The file is located in `conf/amiberry.conf` in the ZIP archive, and in `/opt/retropie/emulators/amiberry/conf/amiberry.conf` in your installation.
- Finally, either remove the default config files `A500` and `A1200` (if you don't need them) or recreate them from scratch, using the Quickstart panel in the GUI as the starting point. Those old configs contain incorrect values for some of the options, so a clean start is recommended.

After that, you can launch Amiberry as usual, from EmulationStation.

***

## DietPi
Use the included `dietpi-software` tool to find Amiberry for a first installation.
Updates are automatically applied when you run `dietpi-update`.
***

## Amibian (up to v1.4)
You can either use the binary ZIP archive in the release (https://github.com/midwan/amiberry/releases), or compile the latest from source.

Amibian already includes a clone of this repo, under `~/amibian/amiberry/amiberry`. You can upgrade to the latest version by following these steps:
- `cd amibian/amiberry/amiberry`
- `git fetch`
- clear out a file that shouldn't be there: `rm CMakeLists.txt`
- `git pull`

and then proceed to compile as usual, with:
- `make -j2 PLATFORM=rpi3` (replace `rpi3` with `rpi2` if you're running on an RPI2 of course)

when it's finished compiling, copy the resulting file in the location Amibian expects it:
- `cp amiberry ..`

That's it, you can now launch the emulator as usual.

***

## Manual way
On all other distros, it should be possible to compile the latest version from source as follows:

### If this is the first time you're doing this
- Clone this repo: `git clone https://github.com/midwan/amiberry amiberry-master`
- Enter the newly created directory: `cd amiberry-master`

### If you already had cloned the repo before, you don't have to do that again. Instead, you can do this:
- Enter the previously cloned directory: `cd amiberry-master`
- Download the latest source updates: `git pull`

### Compile the sources
- Compile for your target (e.g. for 64-bit RPI4 using SDL2 with Dispmanx): `make -j4 PLATFORM=rpi4-64-dmx`
- When the process is finished, if no error has occurred, you should have a file named `amiberry` compiled in the same directory.
- Assuming you have your production environment in ~/amiberry, you can do `cp amiberry ~/amiberry`, to copy the binary in that location.

Please note that in some cases, there may be extra files added in new releases, and those should be copied over too. For example, new directories, or new files inside existing directories (e.g. `data/`). Check the release notes or compare the directory contents, if you are unsure.