# *** WIP ***
This guide is still work in progress as we prepare a template, address any issues we come across and document possible workarounds. It will be updated regularly.

## First steps (get SDL running)
- Install Android Studio
- Get the latest sources from SDL2's Mercurial repository (https://hg.libsdl.org/SDL)
- Copy SDL/android-project somewhere, this will be the starting template
- Open Android Studio, import project, select "android-project/app"
- Create a symlink of the SDL2's sources directory, to "android-project/app/jni/SDL"
- Put your sources into "android-project/app/jni/src"
- Edit the Android.mk there accordingly
- Build

## Additional dependencies needed
### SDL2_image
- Get the latest dev version from the Mercurial repository (https://hg.libsdl.org/SDL_image)
- Create a symlink of the downloaded folder to "android-project/app/jni/SDL2_image". 
- Update the Makefile in the sources to add SDL2_image include path and library name.