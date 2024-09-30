# Using CMake (recommended)

The recommended way of compiling Amiberry nowadays, is using CMake. The process is the same for all Linux platforms, though the .DEB package will mostly likely work only on Debian-based ones.

## Build

```cmake -B build && cmake --build build```

## Package

Create a .DEB or .DMG package (depending on the platform you're running on)

```cpack --config build/CPackConfig.cmake```

