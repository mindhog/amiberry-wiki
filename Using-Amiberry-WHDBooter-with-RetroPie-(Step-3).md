###  The Guide...
* [Step 1: Installing Amiberry](https://github.com/midwan/amiberry/wiki/Using-Amiberry-WHDBooter-with-RetroPie-(Step-1))
* [Step 2: Install Kickstart Roms (aka Amiga BIOS files) files ](https://github.com/midwan/amiberry/wiki/Using-Amiberry-WHDBooter-with-RetroPie-(Step-2))
* [Step 3: Install game data files](https://github.com/midwan/amiberry/wiki/Using-Amiberry-WHDBooter-with-RetroPie-(Step-3))
* [Step 4: Tips and Trick on Running](https://github.com/midwan/amiberry/wiki/Using-Amiberry-WHDBooter-with-RetroPie-(Step-4))
* [Step 5: Feedback and Improvements](https://github.com/midwan/amiberry/wiki/Using-Amiberry-WHDBooter-with-RetroPie-(Step-5))
<br>

### Step 3: Install game data files


Files supported by the Amiberry WHDLoad booter are the 'pre-installed' WHDLoad games. The most common of these are those which are distributed as "[Retroplay's WHD Games](https://www.google.com/search?q="Retroplay+whd+uploads")"

You are going to need place your game files into the roms section of RetroPie. These should be in the 'LHA' format, which is an Amiga compression format.

  `/home/pi/RetroPie/roms/`


The .lha files here should be placed directly into:

  `/home/pi/RetroPie/roms/amiga`

<img src="http://www.ultimateamiga.co.uk/HostedProjects/RetroPieAmiga/guide/Pi_roms_amiga_folder2.png" width="600px">

_An example of LHA games installed on RetroPie, via OSX_


<br>

### A word of Note:

When copying across files directly onto memory cards, it is recommended to ensure the ownership permissions have been retained. RetroPie itself includes an option for this in it's own settings/config menus called "Restore Ownership of /pi/roms" or similar.

You can do this manually from the command line with the following;

  `sudo chown -hR pi:pi /home/pi/RetroPie`