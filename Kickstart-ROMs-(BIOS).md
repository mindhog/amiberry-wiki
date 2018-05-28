It is essential that you obtain Kickstart ROM files (BIOS files) for running Amiberry. These are avaiable for purchase from the current Amiga rights holders, or you can extract an image of the Kickstart ROM for your existing machine.

At a minimum, you should look to obtain the Kickstart 1.3 rom file in order to run Amiberry, and the A1200 Kickstart 3.1 ROM is essential for running the WHDLoad Auto-Booter. 

Some known valid Kickstart ROMs are detailed below, and your files can be verified with an Online CRC32 Checker.
FileName

* Kickstart v3.1 rev 40.68 (1993)(Commodore)(A1200).rom 	 	1483a091 / 1d9aa278
* Kickstart v1.3 rev 34.5 (1987)(Commodore)(A500-A1000-A2000-CDTV).rom 	c4f0f55f
* Kickstart v1.2 rev 33.166 (1986)(Commodore)(A1000).rom 	 	TBC
* Kickstart v3.1 rev 40.60 (1993)(Commodore)(CD32).rom 	 	 	1e62d4a5
* CD32 Extended-ROM rev 40.60 (1993)(Commodore)(CD32).rom 	 	87746be2



## Kickstart files for the WHDLoad AutoBooter

Some games also require certain kickstart roms (Kickstart 1.3 and Kickstart 3.1 in particular) to be copied to the DEVS: section of the boot drive. However, Amiberry will automatically use the files you have stored in your selected Kickstarts folder, and create symlinks to each file in the `save-data` folder of the WHDLoad booter. This will allow the Amiga OS to access these files when loading specific games that may require them.

For maximum compatibilty, the following files are searched for:

<table class="table table-striped table-bordered">

	<thead>
		<td width="10"><b>Symlink Name </b><br></td>
		<td width="300px"><b>Common Name</b><br></td>
	</thead>
	<tbody>
<tr><td>kick33180.A500</td> <td>/opt/retropie/emulators/amiberry/kickstarts/Kickstart v1.2 rev 33.180 (1986)(Commodore)(A500-A1000-A2000).rom</td></tr>
<tr><td>kick34005.A500</td> <td>/opt/retropie/emulators/amiberry/kickstarts/Kickstart v1.3 rev 34.5 (1987)(Commodore)(A500-A1000-A2000-CDTV).rom</td></tr>
<tr><td>kick37175.A500</td>  <td>/opt/retropie/emulators/amiberry/kickstarts/Kickstart v2.04 rev 37.175 (1991)(Commodore)(A500+).rom</td></tr>
<tr><td>kick39106.A1200</td>  <td>/opt/retropie/emulators/amiberry/kickstarts/Kickstart v3.0 rev 39.106 (1992)(Commodore)(A1200)[!].rom</td></tr>
<tr><td>kick40063.A600</td>  <td>/opt/retropie/emulators/amiberry/kickstarts/Kickstart v3.1 rev 40.63 (1993)(Commodore)(A500-A600-A2000)[!].rom</td></tr>
<tr><td>kick40068.A1200</td>  <td>/opt/retropie/emulators/amiberry/kickstarts/Kickstart v3.1 rev 40.68 (1993)(Commodore)(A1200).rom</td></tr>
<tr><td>kick40068.A4000</td> <td>/opt/retropie/emulators/amiberry/kickstarts/Kickstart v3.1 rev 40.68 (1993)(Commodore)(A4000).rom</td></tr>
	</font></tbody>
</table>

For full information about the WHDLoad Booter, please refer to the relvant page: [WHDLoad AutoBooting](https://github.com/midwan/amiberry/wiki/WHDLoad-Auto-booting)
