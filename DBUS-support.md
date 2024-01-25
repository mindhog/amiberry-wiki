Since version 5.6.5, Amiberry has DBUS support, for triggering events from external applications.
Currently, the list of events is limited (but can always be expanded) to the following:

- Quit
- Pause
- Resume
- Reset
- Screenshot
- Savestate
- Diskswap
- Query Diskswap

The DBUS interface name is `com.blitterstudio.amiberry`

For more details on the implementation, you can look at the relevant [source](https://github.com/BlitterStudio/amiberry/blob/master/src/osdep/amiberry_dbus.cpp)