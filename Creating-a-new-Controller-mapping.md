*** THIS DOCUMENT IS A PREVIEW ***

Starting with v3.4 of Amiberry, we are using SDL2's controller handling and mapping features.

SDL2 supports a big list of controllers, and several more are available from the community. However, there's always a chance that your specific controller might not be in that list. In that case, it's relatively easy to create a mapping for that controller, so that it will be recognized.

SDL2 uses an external text file, for expanding the list of supported controllers and their mappings. The file is usually named `gamecontrollerdb.txt` and placed in the `conf/` directory of Amiberry (subject to change). It can be edited with a text editor, but it's probably easier to do that with a graphical tool. Luckily, there's one that does the job quite nicely, and it runs on multiple platforms: https://generalarcade.com/gamepadtool/

Connect your controller (or adapter for Amiga controllers, if you have one of those), let your system install any drivers if necessary, then run the tool.
If the controller is not shown as recognized, you can create a new mapping using the related button. The tool will guide you to press the appropriate button for each function, based on which it will create a mapping for you. The results can then be added to the `gamecontrollerdb.txt` file as a new row.
You can repeat these steps for each new controller you want to support.

Finally, transfer the modified `gamecontrollerdb.txt` file to where you have installed Amiberry, overwriting the previous one. Keep a backup of the file just in case it's lost with any future updates!