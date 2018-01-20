From Amiberry 2.5 onwards, support is provided for universal gamepad / controller mapping.

There are two options available for this purpose:

- A standard USB or Bluetooth connected device, automatically detected by the host system
- Remapping of keyboard controls (or a keyboard controller device, such as [Ultimarc's I-PAC devices](https://www.ultimarc.com/ipac.html)) to act as a controller.


# Using a Standard Controller

Any controller which is currently picked up by the host system should be availble for use within Amiberry.

If you want, you can verify that your controller is available by using the command `jstest` with the input number for your device by typing into a command prompt `jstest /dev/input/js0` 

This will display information regarding the first connected "joystick" device (i.e. a controller) and allow you to see the number of buttons, hats (often used for d-pads) and axis (thumbsticks and d-pads) available. 

`jstest /dev/input/js1`  `jstest /dev/input/js2` etc can be used if you wish to perform the same check on additional devices. 

[Click here](http://ultimateamiga.co.uk/HostedProjects/RetroPieAmiga/guide/Pi_jstest.png) to view an example output.


By default, Amiberry will assume that the "fire button" (aka 'Red' on the Amiga CD32 layout) is mapped to the button #0 of any connected device. The second button (aka 'Blue') will be on button #1 etc. 

For some devices with smaller number of buttons, this may be acceptable. However, for some controllers this may not be ideal, for example where Sony's Playstation DS3 controller has the 'select' button as button #0. For these situations, a controller map will be required (see below.)



## Creating a controller map

In order to ensure your controller is laid out appropriately, regardless of button numbering/ordering, 

RetroArch controller maps (.cfg files) are simply plain text files which are used to associate any part of a device (buttons, axis etc)  - this means you will be able to get the same 


If you are using a pre-packaged system, such as RetroPie, controller mapping 

## Select your RetroArch controller map from within Amiberry

## Verify RetroArch controller mapping



# Using a Keyboard Controller