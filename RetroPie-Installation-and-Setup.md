# Requirements
* Retropie 4.4 or later ([Download ](https://retropie.org.uk/download/)
* Internet Connection
* Amiga Kickstart Roms
* WHDLoad Pre-installed Games

### Assumptions
- This guide assumes you are looking for the quickest/easiest route of running hassle-free games on RetroPie.
- It is also assumed that you have access to the necessary Kickstart (BIOS) files for the Amiga, and games
- This guide therefore uses the[WHDLoad Booter method](https://github.com/midwan/amiberry/wiki/WHDLoad-Auto-booting) for game-loading, using the .LHA file format. 

### If you're using a Raspberry Pi:
- Flash the image for Retropie 4.4 to your MicroSD Card

### Steps
1. Installation of Retropie
	- Flash the image for Retropie 4.4 to your MicroSD Card (See external
	- Insert card into Pi and boot Retropie
	- Wait / Reboot as required for changes to card size etc

2. Setup of RetroPie & EmulationStation
	- Essential: Add Joypad Options (this will be requested by EmulationStation on first load)
	- Essential: Connect Internet
		- Either: Ethernet
		- Or: Select Retopie Menu: Wifi
		- Enter details/key using keyboard
	- Optional: Enable SSH (for SFTP transfer of files)
		- Select Retropie Menu: Raspi-Config
		- Select: Interfacing Options
		- Select: SSH
		- Answer: Yes
		- Reboot Pie

3. Installatino of Amiberry
	- Open: Retropie Setup
	- Select: Manage Packages
	- Select: Manage Optional Packages
	- Select: Amiberry
	- Select: Install from source 
	- Wait: Appox 10-15 minutes on Raspberry Pi 3 (11:33)
	- Back / Back / Back
	- Select: Perform Reboot
	- Select: Yes

4. From Emulation Station
	- Check that Amiga/+Start Amiberry is now present.
	- Do *not* start yet

- Using SFTP or SMB to move Kickstart files
	- For Reference: Retropie guide "Transferring Roms"
	- For maximum compatibility copy to /BIOS/
		- Kickstart v1.2 rev 33.180 (A5000
		- Kickstart 1.3 34.005 (A500)  *
		- Kickstart 2.05 rev 37.300 (A600)
		- Kickstart 3.1 rev 40.63 (A500)
		- Kickstart 3.1 rev 40.68 (A1200) *
		- Kickstart 3.1 rev 40.68 (A4000) *
		- Kickstart 3.1 rev 40.60 (CD32) *
		- CD32 Extended Kickstart Rom  rev 40.60 (CD32) *
	- Transfer games (.LHA format) into /roms/amiga/
		

- If you attempt to run at this point you will get
	"WHDLoad: Unknown Command
	- WHDLoad failed return code 10

- F12 or Retroarch-Menu combo (e.g. hotkey+triange) to enter the Amiberry menu
	- Select: Paths (panel)
	- Select: "Update WHDLoad Database/XML"

- Click 'Reset' and your game should load!


