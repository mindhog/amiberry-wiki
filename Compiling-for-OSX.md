Starting with Amiberry v5.0 (actually, from v4.2.0 but that was never released as a binary), there are two macOS targets available:
- osx-x86 (for Intel macOS)
- osx-m1 (for Apple Silicon)

Both targets require the same dependencies, so the process for compiling either one of them is identical.

- Install Xcode from the App Store
- Install the Command Line tools from within Xcode.
- Install Homebrew(check here for instructions: https://docs.brew.sh/Installation)

After that, open a new Terminal and use Homebrew to install all the required libraries (with `brew install <library>`):

- `sdl2` (should automatically include `mpg123` as a dependency - if not, add it to the list as well)
- `sdl2_ttf`
- `sdl2_image`
- `flac`
- `libmpeg2`
- `dylibbundler`
- `wget`

Then you can compile Amiberry as usual, by specifying the PLATFORM option you want (either `osx-x86` or `osx-m1`).
The process will generate an application bundle at the end of it, which can be copied into Applications.

On OSX, Amiberry will create a new folder in the user's Documents folder, named Amiberry. That folder will contain all Amiberry related subfolders, such as Configurations, Data, Whdboot, etc. You can make changes to the `amiberry.conf` file there (under Configurations/amiberry.conf), if you wish.