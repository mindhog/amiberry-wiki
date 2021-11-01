Amiberry supports Robert Smith's [FloppyDriveBridge](https://github.com/RobSmithDev/FloppyDriveBridge) controller, which allows you to read/write Amiga floppies using supported USB floppy drives.

To enable this functionality, you will need to compile the optional library and install it in your system.
You can follow these steps to do so:

Go in the directory where the Amiberry sources are, then type:

`git submodule update --init` (this will populate and update all the submodules included)

`cd external/FloppyDriveBridge`

`make`

`sudo make install`

If you didn't get any errors, then you can run Amiberry as usual and it should automatically use the library if found.
Note: You also need the appropriate hardware for this to work! Please refer to Rob Smith's website for more details on this project: https://amiga.robsmithdev.co.uk
