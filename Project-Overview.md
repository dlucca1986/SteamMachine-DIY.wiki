# 📖 Project Overview

[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)
[![Code Style: PEP8](https://img.shields.io/badge/Code%20Style-PEP8-brightgreen.svg)](https://www.python.org/dev/peps/pep-0008/)

> **SteamMachine-DIY** is a high-performance system overlay for Arch Linux based on the **SSOT** (Single Source of Truth) architecture. It is designed to replicate the SteamOS console experience while keeping the host system clean, hardware-agnostic, and lean.

---

### 📍 System Requirements

* **Distribution**: Arch Linux (or any Arch-based rolling release).
* **Graphics Stack**: **100% Open Source Drivers** (Mesa).
    * **AMD**: RADV (Mesa)
    * **Intel**: ANV (Mesa)
    * **NVIDIA**: NVK (via `vulkan-nouveau` / Mesa)
* **Display Manager**: **NONE**. The system handles the GPU handover directly via a dedicated **Systemd Service** on TTY1.
* **Desktop Environment**: **KDE Plasma 6.x** (Wayland).

---

### 🚀 SSOT Architecture Features

#### 1. Zero-DM & Service-Based Boot
We eliminate the overhead and potential conflicts of SDDM or GDM. 
* **Direct DRM Access**: The system launches the session manager as a high-priority service. Gamescope gains exclusive "DRM Master" access, significantly reducing input lag and stutter.
* **Visual Handover**: The `notify` engine provides clean visual feedback on the TTY during transitions, hiding raw console output for a seamless experience.

#### 2. Atomic Session Management
Filesystem integrity is a core principle. Transitions between Gaming Mode and Desktop are handled using **Atomic Write Operations**:
* **Corruption Proof**: The state file is updated using a temporary buffer and an atomic replace (`os.replace`), ensuring the system never reads a corrupted or partial session state after an unexpected power-off.
* **Emergency Recovery**: The launcher features active monitoring. If a session fails to stabilize, it automatically triggers a rollback to the Desktop environment.

#### 3. Dynamic Parameter Mapping
The launcher acts as a dynamic bridge between your preferences and the GPU.
* **YAML Manifesto**: All Gamescope flags and variables are defined in `config.yaml`.
* **Automatic Translation**: The engine parses these entries and maps them into optimized command-line arguments on the fly, allowing for deep tuning without modifying core scripts.

#### 4. The `sdy` Discovery Engine
The `sdy` wrapper is the universal entry point for all games:
* **Recursive Profile Search**: It climbs up the directory tree to find specific `.yaml` configuration files.
* **Smart Identity**: Uses `SteamAppId` or folder names to apply per-game tweaks, environment variables, or custom wrappers (like MangoHud or GameMode).

---

### ⚙️ Centralized Configuration

The system architecture relies on a clear separation between system logic and user preferences:

1. **System Master** (`/etc/default/steamos_diy.conf`): Defines the system identity, user context, and binary paths.
2. **User Manifesto** (`~/.config/steamos_diy/config.yaml`): Where you define Gamescope parameters and global environment variables.

#### 📁 Directory Structure
* **Core Scripts**: `/usr/local/lib/steamos_diy/`
* **Main Config**: `~/.config/steamos_diy/config.yaml`
* **Game Profiles**: `~/.config/steamos_diy/games.d/`
* **State Management**: `/var/lib/steamos_diy/next_session`

---

### 📦 Essential Core Packages
* 🚀 **Gamescope**: Valve's micro-compositor for Wayland.
* 🎮 **Steam**: Running in `-gamepadui` mode.
* 📊 **MangoHud**: Vulkan/OpenGL performance overlay.
* ⚡ **GameMode**: Feral Interactive’s system optimizer.
* 🖥️ **PyQt6**: Powers the **Control Center** dashboard.

---

### ➕ Optional Packages

* **[Goverlay](https://github.com/benjamimgois/goverlay)**: Graphical interface for MangoHud and vkBasalt.
* **[LACT](https://github.com/ilya-zlobintsev/LACT)**: Control your AMD, Nvidia, or Intel GPU.
* **[Bottles](https://github.com/bottlesdevs/Bottles)**: Run Windows software and games.
* **[ProtonUp-Qt](https://davidotek.github.io/protonup-qt/)**: Manage Proton-GE and Wine-GE versions.
* **[Lutris](https://lutris.net/)**: Central interface for all your game libraries.

---

### 🗑️ Uninstallation
We believe in total reversibility. The provided `uninstall.sh` will:
1. Remove all compatibility shims and symbolic links from `/usr/bin/`.
2. Clean up TTY1 autologin overrides.
3. Completely remove the SSOTH master configuration and all scripts.
Your Arch Linux will return to its original state, guaranteed.

---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)