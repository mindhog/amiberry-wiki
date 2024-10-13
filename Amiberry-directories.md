Amiberry has traditionally behaved as a "Portable" app, meaning that it was designed to expect everything under the same directory. The startup path would determine where it would look for all the required sub-dirs and files (e.g. `data`, `conf` etc.). This has changed after versions 5.7.4 and 6.3.4. Below, you'll find a detailed description of all the changes.

The `data` folder is now handled separately from the `home` folder, instead of expecting everything under the same path. 

Amiberry is now installed system-wide and can be launched from anywhere. The empty directories that used to be included are now created on startup, _usually_ under the user's HOME directory (see below for exceptions). Shared components are installed system wide.

Specifically, this is the logic that Amiberry follows on startup, to initialize the paths:

For the DATA directory (where the `data` folder and sub-dirs reside)
- If an ENV variable named `AMIBERRY_DATA_DIR` is set, it will check if that contains the `data` folder, and if so, use it.
- If there is no such ENV variable set, it will next look at the standard `/usr/share/amiberry` directory (or any other PREFIX you may have used, if you installed it manually), for a `data` folder. If found, that will be used. This is also where the DEB package will install them.
- If the above check also fails, it will then look for the `XDG_DATA_HOME` ENV variable and if set, use that.
- Finally, if all the above checks failed, it will use the fallback method of expecting everything under the current directory + `/data`.

For the HOME directory (where user-configurable files and folders reside, like `floppies`, `controllers`, `whdboot` etc.)
- If an ENV variable named `AMIBERRY_HOME_DIR` is set, it will be used as the home directory.
- If the above doesn't exist, it will check for an ENV variable named `XDG_DATA_HOME`, and use that if it is found.
- If the above doesn't exist, it will look for `$HOME/.amiberry` instead. If that exists, it will be used. This is the most common scenario.
- Finally, in the unlikely case that all the above checks failed, it will use the fallback method of expecting it under the current directory (Portable mode).

For the CONFIG directory (where the application configs are saved, what used to be the `conf` directory)
- If an ENV variable named `AMIBERRY_CONFIG_DIR` is found, it will be used.
- Otherwise, if the ENV variable `XDG_CONFIG_HOME` is found, it will be used with a sub-directory `amiberry` created under it.
- Otherwise, if `HOME` is found, it will be used with a sub-directory `Amiberry/conf` under it. Either this or the previous one will be the most common scenario, depending on the operating system.
- In the unlikely scenario that all the above checks failed, it will use the fallback of expecting it under the current directory + `/conf`.

For the PLUGINS directory (where any extra plugin libraries are placed, like capsimage and libfloppybridge)
- If an ENV variable named `AMIBERRY_PLUGINS_DIR` is found, it will be used.
- Otherwise, it will use the LIB prefix used during installation - by default that would be `/usr/local/lib/amiberry` if you installed it locally, or `/usr/lib/amiberry/` if you used the .DEB package to install it.
- Otherwise, if the ENV varialbe `HOME` is found, it will use that and create a sub-directory `/Amiberry/plugins` under it.
- In the unlikely scenario that all the above checks failed, it will use the fallback of expecting it under the current directory + `/plugins`.

This standardizes the behavior as a normal Linux application, still allows the possibility to manually override the default locations if necessary.