Use the following Makefile target: 

`lePotato`

**SDL-Configuration:**
Setup the SDL by compiling it exactly like here: https://github.com/midwan/amiberry/wiki/Compile-SDL2-from-source

Check if the HDMI-Connector is fully plugged in, if the driver is "crashing".

Unfortunately I could not manage to make the internal sound working. I used an external USB sound card which makes the system work. On my system ALSA is installed.

Edit /usr/share/alsa/alsa.conf
Set 'defaults.ctl.card 1' and
change 'defaults.pcm.card 0' to 'defaults.pcm.card 1'
