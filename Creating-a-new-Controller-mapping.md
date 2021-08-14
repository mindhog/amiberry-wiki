Starting with Amiberry v4.x, there is a secondary option (besides Retroarch mapping) to change your controller mapping. You can use SDL2's game controller DB file.

SDL2 supports a big list of controllers, and several more are available from the community. However, there's always a chance that your specific controller might not be in that list. In that case, it's relatively easy to create a mapping for that controller, so that it will be recognized.

SDL2 uses an external text file, for expanding the list of supported controllers and their mappings. The file is in text format and located at `conf/gamecontrollerdb.txt`. To get any future updates to that file, a button has been added in Amiberry's "Paths" panel, named "Update Controller DB". That button will download the latest version of the file, directly from the official repository. Keep in mind that any manual changes made to that file, will be overwritten if you update it using the button!

To make user changes and keep them unaffected by updates to the official SDL2 controller file, there's a secondary file with the exact same structure, meant for user editing: `controllers/gamecontrollerdb_user.txt`.
It can be edited with a text editor, but it's probably easier to do that with a graphical tool. One such tool which also runs on multiple platforms, is this: https://generalarcade.com/gamepadtool/

Connect your controller (or adapter for Amiga controllers, if you have one of those), let your system install any drivers if necessary, then run the tool.
If the controller is not shown as recognized, you can create a new mapping using the related button. The tool will guide you to press the appropriate button for each function, based on which it will create a mapping for you. The results can then be added to the `gamecontrollerdb_user.txt` file as a new row.
You can repeat these steps for each new controller you want to support.