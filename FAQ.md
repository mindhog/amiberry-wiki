# Frequently Asked Questions

**Q:** I have thousands of Config files in my installation, and Amiberry takes a long time to display the GUI.

**A:** The default behavior is to scan the list of config files, open each one and get the Description in order to populate the list in the GUI. If you have many such files, the process can take a longer time than desired. To bypass this behavior, you can make a change in the `adfdir.conf` file, contained in the `conf` directory:
- Open the file, and look for the line `read_config_descriptions`.
- Change the value of that line to `no` and save the file again.
- Restart the emulator for the changes to take effect.

**Q:** My game runs too fast, what can I do?

**A:** Run the Whdload versions and Switch on “wait for blitter” and this should fix the speed issue on many games.

**Q:** I've got a question about the WHDLoad booter...

**A:** Please refer to the specific FAQ for this: [WHDLoad Booter F.A.Q](https://github.com/midwan/amiberry/wiki/WHDLoad-Booter-(WHDBooter)-F.A.Q.)

**Q:** Amibery v2.19 was faster in benchmarks, when using JIT and Fastest Possible/Turbo mode, than the latest version!

**A:** The reason for this change is that we implemented more instructions in the JIT engine, in versions of Amiberry after v2.19. Those instructions were not implemented in older versions, and they were instead empty "no-op" placeholders. So of course, benchmarks run faster since those instructions were not doing any actual work in the background. However, with these implementations we improved compatibility in several areas (e.g. 3D Raytracing software) which had issues before.
