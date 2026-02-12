[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Logic](https://img.shields.io/badge/Logic-Atomic%20State%20Control-green.svg)](#)

This page provides a detailed overview of the **SteamMachine-DIY Installer**, a streamlined tool designed to transform a standard Arch Linux installation into a console-like experience. Following the **KISS** (Keep It Simple, Stupid) philosophy, it automates hardware auditing, dependency management, and system integration.

---

## 🛠️ Installation Workflow

The installer executes a 7-stage logic to ensure system stability and performance:

### 1. Hardware & Driver Audit
The installer performs a live audit of the PCI bus (`lspci`) to identify the GPU and ensure the correct Vulkan drivers are present.
* **AMD:** Checks for `vulkan-radeon` and `lib32-vulkan-radeon`.
* **Intel:** Checks for `vulkan-intel` and `lib32-vulkan-intel`.
* **NVIDIA:** Detects if proprietary drivers are active (`lsmod | grep nvidia`) or suggests `vulkan-nouveau`.

> [!IMPORTANT]
> **Universal Driver Protection:** To prevent system corruption, the installer **WILL NOT** install any open-source drivers if **ANY** existing Vulkan implementation or proprietary driver (AMD, Intel, or NVIDIA) is already detected. The installer acts only as a fallback to ensure the Gaming Mode has the necessary Vulkan support to start.

### 2. Dependency & Repository Management
Ensures the system environment is "Gaming Ready" by installing the full stack:
* **Multilib Support:** Automatically enables the `[multilib]` repository.
* **Full Package List:** Installs `steam`, `gamescope`, `xorg-xwayland`, `mangohud`, `lib32-mangohud`, `gamemode`, `lib32-gamemode`, `vulkan-icd-loader`, `lib32-vulkan-icd-loader`, `mesa-utils`, `python-pyqt6`, `pciutils`, and `procps-ng`.

### 3. Core Binaries & UI Integration
The installer deploys the custom toolkit that powers the DIY experience:
* **System Binaries**: Installs essential management tools to `/usr/local/bin/` (`sdy`, `backup_system`, `restore_system`, and `steamos-*` helpers).
* **Desktop Integration**: Deploys specific `.desktop` files to `/usr/local/share/applications/` to bridge the gap between Desktop and Gaming Mode:
    * **Return to Gaming Mode**: A dedicated icon for the **Game Session**, allowing a quick switch back to the Steam Deck UI.
    * **Control Center**: A dedicated icon for the **Dashboard**, providing centralized access to system settings and DIY tools.
    * These shortcuts are automatically indexed and will appear directly in your **KDE Application Menu** (Launcher) for immediate use.

### 4. System Deployment (SSOTH Strategy)
The installer implements the **Single Source of Truth (SSOTH)** philosophy:
* **Centralized Config:** Deploys `/etc/default/steamos-diy`, injecting your **Username** and **User ID**.
* **Gamescope Privileges:** Grants specific Linux capabilities to the Gamescope binary:
  * `cap_sys_admin`: For display management.
  * `cap_sys_nice`: For process priority.
  * `cap_ipc_lock`: For memory management.
* **Persistence:** Installs an ALPM Hook to re-apply these `setcap` settings automatically after every Gamescope update.

### 5. SteamOS Shim Layer
Creates a compatibility layer by symlinking our DIY helpers to standard SteamOS paths:
* `/usr/bin/steamos-session-select`
* `/usr/bin/steamos-update`
* `/usr/bin/steamos-polkit-helpers/jupiter-biosupdate`
This allows the Steam UI to communicate with the system as if it were a native Steam Deck.

### 6. Bash Profile Integration (The Trigger)
A smart trigger is injected into your `~/.bash_profile`. 
* **Logic:** It verifies two conditions: `XDG_VTNR -eq 1` (TTY1) and `DISPLAY` is empty. If met, it executes the session launcher, redirecting output to null to keep the boot sequence clean.

### 7. Display Manager & Autologin
The installer audits the system for active Display Managers (SDDM, GDM, LightDM, LXDM).

> [!IMPORTANT]
> **Mandatory DM Disable:** You **MUST** disable your Display Manager to use SteamMachine-DIY. 
> The Game Mode session relies on TTY1 autologin; if a Display Manager is active, it will hijack the terminal, preventing the Game Mode trigger from launching.

Finally, it configures a systemd override for `getty@tty1` to enable **passwordless autologin** for your user.

---

## ⚠️ Requirements & Warnings

* **Root Access:** The script must be executed with `sudo`.
* **NVIDIA Users:** For Gamescope to work on proprietary drivers, ensure **DRM Kernel Mode Setting (KMS)** is enabled in your bootloader.
* **Reboot Required:** You must reboot after installation to initialize the new Autologin and Session Trigger services.

## 🔄 Uninstallation
The project includes a matching `uninstall.sh`. It uses **atomic block removal** to clean the `.bash_profile` (using the `BEGIN/END` tags) and restores the system to its original state.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)