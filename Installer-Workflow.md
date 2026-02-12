[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)

This page provides a detailed overview of the **SteamMachine-DIY Installer**, a streamlined tool designed to transform a standard Arch Linux installation into a console-like experience. Following the **KISS** (Keep It Simple, Stupid) philosophy, it automates hardware auditing, dependency management, and system integration.

---

## 🛠️ Installation Workflow

The installer executes a 7-stage logic to ensure system stability and performance:

### 1. Hardware & Driver Audit
The installer performs a live audit of the PCI bus (`lspci`) to identify the GPU and ensure the correct Vulkan drivers are present:
* **AMD:** Checks for `vulkan-radeon`. If missing, it installs the necessary 32 and 64-bit drivers to ensure **Gamescope** performance.
* **Intel:** Identifies Intel Iris/UHD graphics and ensures `vulkan-intel` is installed.
* **NVIDIA:** Detects proprietary vs. open-source drivers. If proprietary drivers are active, the installer skips driver management to prevent kernel module conflicts.



### 2. Dependency & Repository Management
Ensures the system environment is "Gaming Ready":
* **Multilib Support:** Automatically enables the `[multilib]` repository in `pacman.conf` to support 32-bit gaming libraries.
* **Core Stack:** Installs essential components including `steam`, `gamescope`, `mangohud`, `gamemode`, and `xorg-xwayland`.

### 3. System Deployment (SSOTH Strategy)
The installer implements the **Single Source of Truth (SSOTH)** philosophy:
* **Centralized Config:** Deploys `/etc/default/steamos-diy`, dynamically injecting your **Username** and **User ID**. This file becomes the master reference for all session scripts.
* **Gamescope Privileges:** Grants `cap_sys_admin` and `cap_sys_nice` capabilities to the Gamescope binary, allowing it to manage frame timing and priorities without full root access.
* **Persistence:** Installs a **Pacman Hook** to automatically re-apply these privileges after any system update.



### 4. SteamOS Shim Layer
To maintain compatibility with Steam's built-in features, the installer creates a **Shim Layer**. It generates symlinks in `/usr/bin/` (e.g., `steamos-update`, `jupiter-biosupdate`) that point to our DIY helpers, tricking Steam into behaving as if it were running on an official Steam Deck.

### 5. Bash Profile Integration (The Trigger)
A smart trigger is injected into your `~/.bash_profile`. 
* **Logic:** It checks if the session is starting on **TTY1** and if no graphical display is active. If conditions are met, it executes `steamos-session-launch`, starting the Gaming Mode loop immediately after login.

### 6. Display Manager Management
To ensure a seamless boot-to-game experience, the installer detects active Display Managers (SDDM, GDM, LightDM). It offers to disable them, as **TTY1** must be clear for the automated Gaming Mode login.

### 7. TTY1 Autologin & Finalization
Configures a systemd override for `getty@tty1` to enable **passwordless autologin** for your user. This allows the hardware to boot directly into the Steam Deck UI without user intervention.

---

## ⚠️ Requirements & Warnings

* **Root Access:** The script must be executed with `sudo`.
* **NVIDIA Users:** For Gamescope to work on proprietary drivers, ensure **DRM Kernel Mode Setting (KMS)** is enabled in your bootloader.
* **Reboot Required:** You must reboot after installation to initialize the new Autologin and Session Trigger services.

## 🔄 Uninstallation
The project includes a matching `uninstall.sh`. It uses **atomic block removal** to clean the `.bash_profile` (using the `BEGIN/END` tags) and restores the system to its original state.