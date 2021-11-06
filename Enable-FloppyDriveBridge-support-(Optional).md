## Note: These apply to versions of Amiberry > 4.1.6

Amiberry supports Robert Smith's [FloppyDriveBridge](https://github.com/RobSmithDev/FloppyDriveBridge) controller, which allows you to read/write Amiga floppies using supported USB floppy drives.

To enable this functionality, besides the actual hardware (supported floppy drive, floppies) you will also need to compile the optional library and install it in your system.
You can follow these steps to do so:

Go in the directory where the Amiberry sources are, then type:

`git submodule update --init` (this will populate and update all the submodules included)

`cd external/FloppyDriveBridge`

`make`

If all went well, you should have a library file compiled in the current directory:

`FloppyBridge.so`

Copy or move the file above in the same directory your **Amiberry** binary is located, so it can open it on startup.

E.g. if you're running RetroPie: `sudo cp FloppyBridge.so /opt/retropie/emulators/amiberry/`

If you didn't get any errors, then you can run Amiberry as usual and it should automatically use the library if found.

**Note:** You also need the appropriate hardware for this to work! Please refer to Rob Smith's website for more details on this project: https://amiga.robsmithdev.co.uk
