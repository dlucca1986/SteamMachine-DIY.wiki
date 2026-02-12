# 📖 Project Overview

[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)

> **SteamMachine-DIY** is a system overlay for Arch Linux based on the **SSOTH** (Single Source of Truth) architecture. The goal is to replicate the SteamOS console experience while keeping the system clean, hardware-agnostic, and high-performing.

---

### 📍 System Requirements

* **Distribution**: Arch Linux / EndeavourOS (or any Arch-based distro).
* **Graphics Stack**: **100% Open Source Drivers** (Mesa).
    * **AMD**: RADV (Mesa)
    * **Intel**: ANV (Mesa)
    * **NVIDIA**: NVK (via `vulkan-nouveau` / Mesa)
* **Display Manager**: **NONE** (Zero-DM). The system handles the GPU handover directly via TTY1 Autologin.
* **Desktop Environment**: **KDE Plasma 6.x** (Wayland).

---

### 🚀 SSOTH Architecture Features

#### 1. Zero-DM & TTY1 Handover
We eliminate the overhead of SDDM or GDM. The system logs in automatically on TTY1 and starts the session loop.
* **Direct GPU Access**: Gamescope gains exclusive "DRM Master" access, significantly reducing input lag.
* **Visual Banners**: The `ssoth_banner` function provides professional visual feedback during session switches, hiding raw terminal output.

#### 2. Atomic Session Switching
Filesystem safety is a top priority. Transitions between Gaming Mode and Desktop are handled atomically:
* **Corruption Proof**: The `next_session` file is updated using a temporary file and a move operation (`mv`), preventing corruption during unexpected power-offs.
* **Smart Loop**: The launcher constantly monitors the session state, handling Steam crashes by either restarting the session or returning to the desktop safely.

#### 3. Dynamic Gamescope Mapping
The launcher is "intelligent," removing the need for manual script editing.
* **Automatic Mapping**: Any variable starting with `GS_` in the configuration file is automatically converted into a Gamescope argument (e.g., `GS_UPSCALER=fsr` becomes `--upscaler fsr`).

#### 4. The `sdy` Discovery Engine
The universal `sdy` wrapper optimizes every game launched from Steam:
* **Recursive Discovery**: It searches for specific configuration files (`.conf`) by climbing up to 3 directory levels.
* **Smart Identification**: If a game uses a generic executable name (e.g., `start.sh`), `sdy` uses the parent folder name to apply the correct tweaks.

---

### ⚙️ Centralized Configuration

The system is built on two fundamental pillars:

1.  **System Master** (`/etc/default/steamos-diy`): Contains the system identity (`CONSOLE_USER`, `USER_ID`) and global paths.
2.  **User Config** (`~/.config/steamOs/config`): Where the user defines Gamescope parameters and global environment variables.

#### 📁 Directory Structure
* **Main Config**: `~/.config/steamOs/config`
* **Game Overrides**: `~/.config/steamOs/games/`
* **Session Logs**: `~/.config/steamOs/session.log`
* **Next Session Trigger**: `~/.config/steamOs/next_session`

---

### 📦 Essential Core Packages
* 🚀 **Gamescope**: Valve's micro-compositor.
* 🎮 **Steam**: Running in `-gamepadui` for the full console feel.
* 📊 **MangoHud**: Performance monitoring overlay.
* ⚡ **GameMode**: Real-time system optimization daemon.
* 🖥️ **PyQt6**: Powers the graphical **Control Center**.
* 🧩 **qdbus6**: Essential for clean KDE Plasma 6 session termination.

---

### ➕ Optional Packages

* [Goverlay](https://github.com/benjamimgois/goverlay): Graphical interface for MangoHud and vkBasalt.
* [LACT](https://github.com/ilya-zlobintsev/LACT): Control your AMD, Nvidia, or Intel GPU.
* [Bottles](https://github.com/bottlesdevs/Bottles): Run Windows software and games.
* [ProtonUp-Qt](https://davidotek.github.io/protonup-qt/): Manage Proton-GE and Wine-GE versions.
* [Lutris](https://lutris.net/): Central interface for all your game libraries.

---

### 🗑️ Uninstallation
We believe in total reversibility. The provided `uninstall.sh` will:
1. Remove all compatibility shims and symbolic links from `/usr/bin/`.
2. Clean up TTY1 autologin overrides.
3. Completely remove the SSOTH master configuration and all scripts.
Your Arch Linux will return to its original state, guaranteed.

---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)