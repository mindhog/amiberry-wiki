# Quick Start Guide

## Introduction
Amiberry comes in two flavors:
*   **Amiberry**: The standard version, fully featured, based on the latest WinUAE core. Recommended for most users (RPi 4/5, macOS, Desktop Linux).
*   **Amiberry-Lite**: Optimized for older/slower hardware (RPi 3 or older). Lacks some advanced features but is faster on limited devices.

## Requirements
*   **OS**: Linux (Debian Bullseye+, Ubuntu 20.04+, Fedora, Arch) or macOS (10.15+).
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

## First Run & Setup

1.  **Launch**: Open Amiberry from your menu or Applications folder.
2.  **Kickstarts**: Copy your Kickstart ROMs to the `kickstarts` directory (see [[Amiberry directories|Amiberry-directories]]).
    *   Go to **Paths** -> **Rescan ROMs**.
3.  **Quickstart**: Go to the **Quickstart** panel.
    *   Select a Model (e.g., A1200 or A500).
    *   Insert a disk image (ADF/LHA) or CD image.
    *   Click **Start**.

For more details on directories, see [[Amiberry directories]].
