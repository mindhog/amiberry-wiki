# Sound Panel

![PanelSound](https://github.com/user-attachments/assets/5fa225a6-7982-4cad-9e67-46b0f2fff48a)

This panel configures audio output, volume, and emulation accuracy.

## Output Device
Select which sound card Amiberry uses.
*   **Dropdown**: Lists recognized audio devices.
*   **System default**: Uses the OS default audio device (recommended if your specific device isn't listed).

## Emulation Settings
*   **Sound Emulation**:
    *   *Disabled*: No sound, slightly faster emulation.
    *   *Disabled, but emulated*: Timings are maintained but no audio is output.
    *   *Enabled*: Normal sound output.
*   **Frequency**: Sample rate for playback (Default: 44100 Hz).
*   **Stereo separation**: Adjusts the L/R channel separation (Default: 70%).
*   **Stereo delay**: Adds a small delay between channels to simulate distance (Default: 0).
*   **Interpolation**: Smoothing method for audio samples. `Anti` is a good balance of quality and performance.
*   **Filter**: Emulates the Amiga's hardware audio filter (LED filter).

## Buffer Settings
Controls the audio buffer size and consumption method.
*   **Buffer Size**: Lower values reduce latency but increase CPU load.
*   **Pull Audio** (Default): Uses a callback to consume audio asynchronously. Best with medium buffer sizes (e.g., 6-8).
*   **Push Audio**: Pushes audio on a fixed interval. Best with small buffer sizes (e.g., 1-2) for lowest latency, but requires a fast CPU.

## Floppy Drive Sound
*   **Emulate floppy sound**: Plays mechanical drive sounds when the emulated floppy drive is reading/writing.
*   **Volume**: Adjusts the volume of the drive sounds.