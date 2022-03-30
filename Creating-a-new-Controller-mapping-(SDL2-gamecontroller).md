Starting with Amiberry v4.x, there is a secondary option (besides Retroarch mapping) to change your controller mapping. You can use SDL2's game controller DB file.

SDL2 supports a big list of controllers, and several more are available from the community. However, there's always a chance that your specific controller might not be in that list. In that case, it's relatively easy to create a mapping for that controller, so that it will be recognized.

SDL2 uses an external text file, for expanding the list of supported controllers and their mappings. The file is in text format and located at `conf/gamecontrollerdb.txt`. To get any future updates to that file, a button has been added in Amiberry's "Paths" panel, named "Update Controller DB". That button will download the latest version of the file, directly from the official repository. Keep in mind that any manual changes made to that file, will be overwritten if you update it using the button!

To make user changes and keep them unaffected by updates to the official SDL2 controller file, there's a secondary file with the exact same structure, meant for user editing: `controllers/gamecontrollerdb_user.txt`.
It can be edited with a text editor, but also using Amiberry's (v5.0 or later) Remap option from the GUI.