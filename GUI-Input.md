# Input Panel

![PanelInput](https://github.com/BlitterStudio/amiberry/assets/3877365/8245fe0d-0ba2-4f93-a8b4-93d4eecf5b1b)

This panel manages all input devices, including mice, joysticks, gamepads, and keyboard mapping.

## Ports
The Amiga typically uses two main controller ports (Port 0 and Port 1).
*   **Port 0**: Usually for the Mouse.
*   **Port 1**: Usually for Joysticks.
*   **Port 2 & 3**: Available if you use a 4-player adapter (e.g., parallel port adapter).

### Device Selection
For each port, you can select which host device to map:
*   **Specific Device**: Select a connected USB Gamepad or Mouse.
*   **RetroArch KBD (Player1-4)**: Uses existing RetroArch mapppings (common in RetroPie).
*   **Keyboard Layout A/B/C**: Emulate a joystick using keyboard keys (e.g., arrow keys + Ctrl).

### Port Options
*   **Autofire**: Enables autofire (rapid fire) for the selected port.
*   **Mode**:
    *   *Default*: Autodetect if it's a mouse or joystick.
    *   *Mouse/Joystick/CD32 pad*: Force a specific controller type.
*   **Swap ports**: Instantly swaps Port 0 and Port 1 devices.
*   **Mouse/Joystick autoswitching**: Automatically switches the port function between Mouse and Joystick depending on which device you touch.

## Mouse Settings
*   **Mouse speed**: Adjusts the sensitivity of the emulated mouse.
*   **Digital/Analog joy-mouse speed**: Speed when controlling the mouse with a digital input (e.g., joystick or keys).
*   **Virtual mouse driver**:
    *   *Disabled (Default)*: Uses Relative mouse movement (standard for games).
    *   *Enabled*: Uses Absolute mouse movement (like a tablet). Useful for Workbench but breaks many games.
*   **Magic Mouse untrap**: Automatically releases the mouse cursor if you move it outside the window (Windowed mode).

## Custom Mappings (Remap)
![PanelInput-Remap](https://user-images.githubusercontent.com/3877365/220441873-21f52168-2e4b-4372-bea7-e8da15b5b9c5.png)

Click the **Remap** button to assign specific buttons on your controller to Amiga functions.
1.  Click **Remap**.
2.  Follow the prompts to press buttons on your controller.
3.  The mapping is saved to `controllers/gamecontrollerdb_user.txt` and auto-loaded in the future.