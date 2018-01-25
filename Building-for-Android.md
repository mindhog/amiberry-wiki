*** WIP ***
- Install Android Studio
- Get the latest sources from SDL2's Mercurial repository
- Copy SDL/android-project somewhere, this will be the starting template
- Open Android Studio, import project, select "android-project/app"
- Create a symlink of the SDL2's sources directory, to "android-project/app/jni/SDL"
- Put your sources into "android-project/app/jni/src"
- Edit the Android.mk there accordingly
- Build

Additional dependencies needed:
- SDL2_image: Get the sources, extract somewhere and create a symlink to "android-project/app/jni/SDL2_image". Then update the Makefile in the sources to add SDL2_image include path and library name.