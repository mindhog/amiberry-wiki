# Quick Start Guide

## Introduction
Amiberry comes in two flavors:
*   **Amiberry**: The standard version, fully featured, based on the latest WinUAE core. Recommended for most users (RPi 4/5, macOS, Desktop Linux).
*   **Amiberry-Lite**: Optimized for older/slower hardware (RPi 3 or older). Lacks some advanced features but is faster on limited devices.

## Requirements
*   **OS**: Linux (Debian Bullseye+, Ubuntu 20.04+, Fedora, Arch), macOS (10.15+), or Windows 10/11.
*   **ROMs**: You need Amiga Kickstart ROM files (e.g., from Amiga Forever or Cloanto).

## Installation

### Linux 🐧

#### Debian / Ubuntu / Raspberry Pi OS
```bash
sudo apt update
sudo apt install ./amiberry_*.deb
```
*(Download the latest .deb from [Releases](https://github.com/BlitterStudio/amiberry/releases))*

#### Fedora / RHEL
```bash
sudo dnf install ./amiberry-*.rpm
```
*(Download the latest .rpm from [Releases](https://github.com/BlitterStudio/amiberry/releases))*

#### Flatpak (Flathub)
```bash
flatpak install flathub com.blitterstudio.amiberry
```

#### Arch Linux
```bash
yay -S amiberry
```

### macOS 🍎

#### Homebrew
```bash
brew install --cask amiberry
```

#### DMG Application
1.  Download the `.dmg` from [Releases](https://github.com/BlitterStudio/amiberry/releases).
2.  Open it and drag `Amiberry.app` to your `Applications` folder.

### Windows 🪟

#### Installer
1.  Download the latest Windows installer for your architecture from [Releases](https://github.com/BlitterStudio/amiberry/releases).
2.  Run the installer and launch Amiberry from the Start Menu.

#### Portable ZIP
1.  Download the latest Windows portable ZIP for your architecture from [Releases](https://github.com/BlitterStudio/amiberry/releases).
2.  Extract it to a writable folder.
3.  Run `Amiberry.exe`.

Official portable ZIP releases include the `amiberry.portable` marker, so settings and managed content stay inside the extracted folder.

## First Run & Setup

1.  **Launch**: Open Amiberry from your menu or Applications folder.
2.  **Kickstarts**: Copy your Kickstart ROMs to the `kickstarts` directory (see [[Amiberry directories|Amiberry-directories]]).
    *   Go to **Paths** -> **Rescan ROMs**.
3.  **Quickstart**: Go to the **Quickstart** panel.
    *   Select a Model (e.g., A1200 or A500).
    *   Insert a disk image (ADF/LHA) or CD image.
    *   Click **Start**.

For more details on directories, see [[Amiberry directories]].
