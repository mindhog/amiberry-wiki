Amiberry emulates the Amiga `serial.device` through a hardware based UART device on the host (e.g. a USB to Serial adapter), for example `/dev/ttyUSB0`, if configured accordingly from the `IO Panel`. All detected serial devices in the system will be listed in a relevant dropdown control in the GUI, for the user to pick.

To be able to use such a device, your user must have access to it. Depending on your operating system, you may need to add your user to a different group, in order to gain that access (e.g. `uucp`). This can be done from an administrator, like so:

```
sudo usermod -a -G <username> <group>
```

This feature allows Amiberry to use a null-modem cable connection to another instance of Amiberry (or a real Amiga) and communicate with serial devices.
With the use of a null-modem cable, you can also play the games that made use of that feature for 2-player sessions (e.g. Stunt Car Racer).

- For a null modem cable connection between 2 emulator instances or a physical device, you can use the default settings.
- The Direct mode will enable maximum baud rate (115200) automatically, and can be useful for a direct serial connection to another emulator instance.
