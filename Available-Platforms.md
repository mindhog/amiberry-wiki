# Using CMake (recommended)

The recommended way of compiling Amiberry nowadays, is using CMake. This simplifies the process a lot, compared to the old Makefile method documented below. The process is the same for all Linux platforms, though the .DEB package will mostly likely work only on Debian-based ones. The old Makefile approach still works, in case you want to use that.

## Build

```cmake -B build && cmake --build build```

### Create a .DEB or .DMG package (depending on the platform you're running on)

```cpack --config build/CPackConfig.cmake```

