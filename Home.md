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

**Amiberry** is an optimized Amiga emulator designed for ARM (32/64-bit), x86_64, RISC-V, and LoongArch64 platforms. It natively runs on **Linux**, **macOS**, **Windows** and **Android**, providing a high-performance emulation experience suitable for everything from low-power SBCs (like Raspberry Pi) to powerful desktop workstations and mobile devices.

## ✨ Features

-   **High Performance JIT**: Custom Just-In-Time compiler for extreme speed on ARM64 (macOS, Linux, Android) and x86.
-   **WHDLoad BOOTER**: Native support for launching WHDLoad titles directly, handling all configuration automatically.
-   **RetroArch / Libretro Integration**: Controller mapping, hotkeys, WHDLoad loading, and archive image support for compatible frontends.
-   **Host Tools Integration**: Launch host applications directly from the emulation.
-   **Dynamic File Handling**: Drag-and-drop support for floppies, hardfiles, archive images, and config files.
-   **PowerPC Accelerator Support**: CyberStorm PPC and Blizzard PPC emulation, with optional QEMU-UAE plugin support on desktop platforms.
-   **Custom Bezel Overlays**: Use your own bezel PNG images (e.g., CRT monitor frames) with any shader. The emulator output is automatically fitted to the bezel's transparent screen area.
-   **Native GUI**: A responsive, feature-rich interface designed for both mouse and controller navigation.
-   **Auto-Update**: Built-in update checker that detects new releases and downloads them directly — with SHA256 verification.

## 🚀 Getting Amiberry

### Linux 🐧

**Via package repository (recommended — automatic updates):**
```bash
curl -fsSL https://packages.amiberry.com/install.sh | sudo sh
sudo apt install amiberry      # Debian / Ubuntu / Raspberry Pi OS
sudo dnf install amiberry      # Fedora
```

The repository at [packages.amiberry.com](https://packages.amiberry.com) supports Ubuntu 22.04 LTS (Jammy), 24.04 LTS (Noble), 25.10 (Questing), 26.04 LTS (Resolute), Debian 12/13, and Fedora. Once set up, `apt upgrade` or `dnf update` will deliver future releases automatically.

**Via Ubuntu PPA:**
```bash
sudo add-apt-repository ppa:midwan-a/amiberry
sudo apt update && sudo apt install amiberry
```

**Via Fedora COPR:**
```bash
sudo dnf copr enable midwan/amiberry
sudo dnf install amiberry
```

**Via Flatpak (Flathub):**
```bash
flatpak install flathub com.blitterstudio.amiberry
```

**Via Arch Linux (AUR):**
```bash
yay -S amiberry
```

**Manual download:**
Download the latest `.deb` or `.rpm` from the **[Releases](https://github.com/BlitterStudio/amiberry/releases)** page or grab the latest **[Development Builds](https://nightly.link/BlitterStudio/amiberry/workflows/c-cpp.yml/master)**.

### macOS 🍎

Amiberry supports both Intel (x86_64) and Apple Silicon.

**Via Homebrew:**
```bash
brew install --cask amiberry
```

**Via DMG:**
1.  Download the latest `.dmg` from [Releases](https://github.com/BlitterStudio/amiberry/releases) or [Development Builds](https://nightly.link/BlitterStudio/amiberry/workflows/c-cpp.yml/master).
2.  Open the disk image.
3.  Drag `Amiberry.app` to your `Applications` folder.

> **Note**: For development builds, file associations for `.uae`, `.adf`, and `.lha` are set up automatically.

### Windows 🪟

Amiberry supports Windows x64 and Windows ARM64.

**Via installer:**
1.  Download the latest Windows installer from [Releases](https://github.com/BlitterStudio/amiberry/releases).
2.  Run the installer and launch Amiberry from the Start Menu.

**Via portable ZIP:**
1.  Download the latest Windows portable ZIP for your architecture from [Releases](https://github.com/BlitterStudio/amiberry/releases).
2.  Extract it to a writable folder.
3.  Launch `Amiberry.exe`.

Official portable ZIP releases include the `amiberry.portable` marker, so settings and managed content stay inside the extracted folder.

### Android 🤖

Amiberry supports Android on AArch64 and x86_64, with full ARM64 JIT support.

See [[Compile from Source|Compile-from-source]] for build instructions.

## 📚 Documentation

Detailed guides and compatibility lists are available in the sidebar pages.

-   [[Quick Start Guide|Quick-start-guide]]
-   [[Compile from Source|Compile-from-source]]
-   [[WHDLoad Workflow|WHDLoad-Workflow]]
-   [[Input Mapping Guide|Input-Mapping-Guide]]
