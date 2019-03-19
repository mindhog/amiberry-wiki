Depending on what distro you're running on, Amiberry can be upgraded to the latest version by following these steps:

### RetroPie
Use the included `RetroPie-Setup` tool and find Amiberry under the "Optional" packages.

You can use either "Update from binary" or "Update from source" to get the latest version.
Please note that "Update from binary" will get you a binary version that the RetroPie team has compiled, so we have no control over that. "Update from source" will take longer, but will always get you the most recent version straight from this repository.
***

### DietPi
Use the included `dietpi-software` tool to find Amiberry for a first installation.
Updates are automatically applied when you run `dietpi-update`.
***

### Amibian (up to v1.4)
You can either use the binary ZIP archive in the release (https://github.com/midwan/amiberry/releases), or compile the latest from source.

Amibian already includes a clone of this repo, under `~/amibian/amiberry/amiberry`. You can upgrade to the latest version by following these steps:
- `cd amibian/amiberry/amiberry`
- `git fetch`
- clear out a file that shouldn't be there: `rm CMakeLists.txt`
- `git pull`

and then proceed to compile as usual, with:
- `make -j2 PLATFORM=rpi3` (replace `rpi3` with `rpi2` if you're running on an RPI2 of course)

when it's finished compiling, copy the resulting file in the location Amibian expects it:
- `cp amiberry-rpi3-sdl1 ..`

That's it, you can now launch the emulator as usual.

***

### Other Raspbian-based distro
On all other distros, it should be possible to compile the latest version from source as follows:
- Clone this repo: `git clone https://github.com/midwan/amiberry`
- Enter the newly created directory: `cd amiberry`
- Compile for your target (e.g. for RPI3 using SDL2 with Dispmanx): `make -j2 PLATFORM=rpi3-sdl2-dispmanx`