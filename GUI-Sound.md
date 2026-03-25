# Sound Panel

![PanelSound](images/panel_sound.png)

This panel configures audio output, volume levels, channel mode, interpolation, and floppy drive sound emulation.

## Audio Device

### Audio Device
* Selects which host audio device to use for sound output. Disabled when "System default" is checked, when sound is disabled, or when only one device is available

### System default
* Use the operating system's default audio device instead of a specific selection

## Sound Emulation

### Disabled
* No sound processing or audio output

### Disabled, but emulated
* The Paula sound chip is emulated for timing accuracy but produces no audio output. Useful for software that relies on Paula timing without needing sound

### Enabled
* Full sound emulation with audio output

### Automatic switching
* Automatically adjust sound emulation quality based on system performance. Only available when sound is enabled

## Volume

### Master
* Master volume control for all audio output (0–100%)

### Per-source volume
* Select a sound source from the dropdown, then adjust its individual volume with the slider
* **Paula**: Amiga's built-in Paula sound chip
* **CD**: CD audio playback
* **AHI**: Retargetable audio (AHI.device)
* **MIDI**: External MIDI output

## Settings

### Channel mode
* Sets the audio output channel configuration
* **Mono**: Single channel output
* **Stereo**: Standard two-channel output
* **Cloned stereo (4 ch)**: Stereo duplicated to 4 channels
* **4 Channels**: Discrete 4-channel output
* **Cloned stereo (5.1)**: Stereo duplicated to 5.1 channels
* **5.1 Channels**: Discrete 5.1 surround output
* **Cloned stereo (7.1)**: Stereo duplicated to 7.1 channels
* **7.1 channels**: Discrete 7.1 surround output

### Stereo separation
* Controls the amount of separation between left and right channels (100% = full separation, 0% = mono mix). Only available in stereo or multi-channel modes

### Interpolation
* Audio resampling quality filter
* **Disabled**: Raw output with no filtering
* **Anti**: Anti-aliasing filter
* **Sinc**: High-quality sinc resampling
* **RH**: RH resampling filter
* **Crux**: Crux resampling filter

### Frequency
* Audio output sample rate in Hz
* **11025 / 22050 / 32000 / 44100 / 48000**: 44100 or 48000 Hz recommended for modern systems

### Swap channels
* Swap left and right audio channels
* **-**: No swapping
* **Paula only**: Swap channels for Paula output
* **AHI only**: Swap channels for AHI output
* **Both**: Swap channels for both Paula and AHI

### Stereo delay
* Adds a small delay between stereo channels for a wider soundstage effect. Set to "-" to disable. Only available in stereo or multi-channel modes

### Audio filter
* Emulates the Amiga's hardware low-pass audio filter
* **Always off**: Filter is never applied
* **Emulated (A500)**: Filter state follows the Amiga's CIAA port A bit, using A500 filter characteristics
* **Emulated (A1200)**: Filter state follows the Amiga's CIAA port A bit, using A1200 filter characteristics
* **Always on (A500)**: Filter is always active with A500 characteristics
* **Always on (A1200)**: Filter is always active with A1200 characteristics
* **Always on (Fixed only)**: Always-on fixed filter only, without the LED filter component

## Floppy Drive Sound Emulation

### Empty drive (volume slider)
* Volume for floppy drive head movement sounds when no disk is inserted (0–100%)

### Disk in drive (volume slider)
* Volume for floppy drive sounds when a disk is being read (0–100%)

### Sound type
* Selects the floppy drive sound sample set
* **No sound**: Floppy drive sounds disabled
* **A500 (built-in)**: Realistic drive sounds using built-in A500 drive samples

### Drive selector
* Selects which floppy drive (DF0: through DF3:) the sound settings above apply to

## Sound Buffer Size

### Buffer size slider
* Controls the emulator-side audio buffer used for sound output
* Smaller values usually reduce latency, but they also reduce headroom and may cause glitches or dropouts on slower or heavily loaded systems
* Larger values usually increase robustness, but also increase latency
* The panel shows an approximate milliseconds-per-buffer value next to the current setting to make comparisons easier while testing
* The value shown here is not the full end-to-end output latency by itself, because total latency also depends on host audio queueing and the selected audio device
* The minimum position shows "Min"
