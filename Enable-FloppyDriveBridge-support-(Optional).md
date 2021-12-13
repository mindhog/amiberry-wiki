## This applies to versions of Amiberry > 4.1.6

Amiberry supports Robert Smith's [FloppyDriveBridge](https://github.com/RobSmithDev/FloppyDriveBridge), which allows you to read/write Amiga floppies using supported USB floppy drives and one of the supported controllers (currently, ArduinoFloppyDriveBridge or GreaseWeazle).

To enable this functionality, besides the actual hardware (supported floppy drive, floppies) Amiberry also needs an external library that includes all the custom logic for operating these drives.

If you have downloaded a pre-compiled release, the library is already included in the archive. Alternatively, you can follow these steps to build that library manually:

Go in the directory where the Amiberry sources are, then type:

`git submodule update --init` (this will populate and update all the submodules included)

`cd external/FloppyDriveBridge`

`make`

If all went well, you should have a library file compiled in the current directory:

`FloppyBridge.so`

Copy or move the file above in the same directory your **Amiberry** binary is located, so it can open it on startup.

E.g. if you're running RetroPie: `sudo cp FloppyBridge.so /opt/retropie/emulators/amiberry/`

If you didn't get any errors, then you can run Amiberry as usual and it should automatically use the library if found.
On some Linux distros (e.g. Manjaro), the user might also need access to the `tty` group. You can do that by running the following:

`sudo gpasswd -a $USER tty`

**Note:** You also need the appropriate hardware for this to work! Please refer to Rob Smith's website for more details on this project: https://amiga.robsmithdev.co.uk
