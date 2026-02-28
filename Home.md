# Welcome to the Amiberry wiki!

<div align="center">
  <img src="https://i2.wp.com/blitterstudio.com/wp-content/uploads/2020/01/Logo-v3-1.png?resize=768%2C543&ssl=1" alt="Amiberry Logo" width="400"/>

  # Amiberry
  **Optimized Amiga Emulator for macOS, Linux, Windows and Android**

  [![Development Builds](https://img.shields.io/badge/Development%20Builds-nightly.link-orange)](https://nightly.link/BlitterStudio/amiberry/workflows/c-cpp.yml/master)
  [![Discord](https://img.shields.io/badge/Discord-Join%20Chat-5865F2?logo=discord&logoColor=white)](https://discord.gg/wWndKTGpGV)
  [![Mastodon](https://img.shields.io/badge/Mastodon-Follow-6364FF?logo=mastodon&logoColor=white)](https://mastodon.social/@midwan)
  [![Ko-Fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/X8X4FHDY4)
</div>

---

**Amiberry** is an optimized Amiga emulator designed for ARM (32/64-bit), x86_64, and RISC-V platforms. It natively runs on **Linux**, **macOS**, **Windows** and **Android**, providing a high-performance emulation experience suitable for everything from low-power SBCs (like Raspberry Pi) to powerful desktop workstations and mobile devices.

## ✨ Features

-   **High Performance JIT**: Custom Just-In-Time compiler for extreme speed on ARM64 (macOS, Linux, Android) and x86.
-   **WHDLoad BOOTER**: Native support for launching WHDLoad titles directly, handling all configuration automatically.
-   **RetroArch Integration**: Seamless mapping for RetroArch controllers.
-   **Host Tools Integration**: Launch host applications directly from the emulation.
-   **Dynamic File Handling**: Drag-and-drop support for floppies, hardfiles, and config files.
-   **Custom Bezel Overlays**: Use your own bezel PNG images (e.g., CRT monitor frames) with any shader. The emulator output is automatically fitted to the bezel's transparent screen area.
-   **Native GUI**: A responsive, feature-rich interface designed for both mouse and controller navigation.

## 🚀 Getting Amiberry

### Linux 🐧

Amiberry is available as a `.deb` (Debian/Ubuntu/Raspberry Pi OS) and `.rpm` (Fedora/RHEL) package. You can download these from the **[Releases](https://github.com/BlitterStudio/amiberry/releases)** page or grab the latest **[Development Builds](https://nightly.link/BlitterStudio/amiberry/workflows/c-cpp.yml/master)**.

**Debian / Ubuntu / Raspberry Pi OS:**
```bash
sudo apt update
sudo apt install ./amiberry_*.deb
```

**Fedora:**
```bash
sudo dnf install ./amiberry-*.rpm
```

**Flatpak (Flathub):**
```bash
flatpak install flathub com.blitterstudio.amiberry
```

**Arch Linux (AUR):**
```bash
yay -S amiberry
```

### macOS 🍎

Amiberry supports both Intel (x86_64) and Apple Silicon (M1/M2/M3).

**Via Homebrew:**
```bash
brew install --cask amiberry
```

**Via DMG:**
1.  Download the latest `.dmg` from [Releases](https://github.com/BlitterStudio/amiberry/releases) or [Development Builds](https://nightly.link/BlitterStudio/amiberry/workflows/c-cpp.yml/master).
2.  Open the disk image.
3.  Drag `Amiberry.app` to your `Applications` folder.

> **Note**: For development builds, file associations for `.uae`, `.adf`, and `.lha` are set up automatically.

### Android 🤖

Amiberry supports Android on AArch64 and x86_64, with full ARM64 JIT support.

See [[Compile from Source|Compile-from-source]] for build instructions.

## 📚 Documentation

Detailed guides and compatibility lists are available in the sidebar pages.

-   [[Quick Start Guide|Quick-start-guide]]
-   [[Compile from Source|Compile-from-source]]
-   [[WHDLoad Workflow|WHDLoad-Workflow]]
-   [[Input Mapping Guide|Input-Mapping-Guide]]
