[![Version](https://img.shields.io/badge/Version-1.2.1-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Language: Bash](https://img.shields.io/badge/Language-Bash-4EAA25.svg?logo=gnu-bash&logoColor=white)](#)
[![Logic](https://img.shields.io/badge/Logic-Systemd%20Service%20Architecture-blue.svg)](#)
[![Drivers](https://img.shields.io/badge/Drivers-Vulkan%20Hybrid%20(32/64bit)-orange.svg)](#)

This page provides a technical overview of the **SteamMachine-DIY Installer (v1.2.1)**. This specialized automation tool deploys the SSOT (Single Source of Truth) architecture, replacing the standard login flow with a dedicated systemd service stack optimized for high-performance gaming.

---

## 🚀 Installation Stages

### 1. Hardware & Driver Audit (Enhanced)
The installer performs a deep audit of your GPU via `lspci` to deploy a symmetric 32/64-bit Vulkan stack, essential for Proton compatibility and 32-bit legacy titles:

* **Intel (ANV):** Installs `vulkan-intel` + `lib32-vulkan-intel` and mandatory Mesa layers.
* **AMD (RADV):** Deploys `vulkan-radeon` + `lib32-vulkan-radeon` with full ACO compiler support.
* **NVIDIA:** Detects active kernel modules. Installs `nvidia-utils` for proprietary stacks or falls back to `vulkan-nouveau` for the open-source **NVK** path.
* **Video Acceleration:** Includes `libva` drivers (`libva-intel-driver` or `libva-mesa-driver`) for hardware-level video decoding.

### 2. Dependency & Privilege Management
Ensures the system is "Console-Ready" and the user has low-latency hardware access:
* **Core Stack:** Installs `steam`, `gamescope`, `mangohud`, `gamemode`, `python-pyqt6`, `python-ruamel-yaml`, `qt6-tools`, and `rsync`.
* **Vulkan Infrastructure:** Includes `vulkan-icd-loader` (32/64bit), `lib32-vulkan-icd-loader`, and `vulkan-tool`s for precise ICD dispatching.
* **Hardware Groups:** Automatically manages user membership to ensure hardware access and system administration rights. Adds user to: `video`, `render`, `input`, `audio`, `storage`, `gamemode`, `wheel`, `autologin`, and `systemd-journal`.

### 3. SSOT Deployment & Filesystem Policy
The installer implements the **Single Source of Truth** strategy for system-wide configuration:
* **System Master:** Generates `/etc/default/steamos_diy.conf`, using `sed` to inject the active **Username**, **UID**, and **Home** paths.
* **Binary Hierarchy:** Places all core logic in `/usr/local/lib/steamos_diy/` with standardized execution permissions.
* **State Management:** Initializes the session tracker at `/var/lib/steamos_diy/next_session` to maintain state across reboots.

### 4. SteamOS Compatibility Shim Layer
To ensure the Steam Deck UI functions correctly, the installer synchronizes a "Shim Layer" of symbolic links that emulate the SteamOS environment:

* **Polkit Helpers:** Maps BIOS, Timezone, and Update helpers to `/usr/bin/steamos-polkit-helpers/`.
* **System Binaries:** Provides standard aliases like `steamos-update`, `jupiter-biosupdate`, and `steamos-session-launch`.
* **Branch Management:** Links `steamos-select-branch` for UI-based update channel selection.
* **User Tools:** Exposes the `sdy` CLI and `sdy-control-center` in `/usr/local/bin/`.

### 5. Systemd Service & TTY1 Lockdown
We replace traditional Display Managers with a custom system-level service:
* **Getty Masking:** The installer **masks** `getty@tty1.service` to prevent terminal conflicts and ensures exclusive control of TTY1.
* **PAM Initialization:** Uses `PAMName=login` to grant the session full access to hardware resources (Pipewire, GPU) without a manual login.
* **Watchdog Protection:** Configured with `Restart=always` for automatic session recovery.

### 6. Security Policy & ALPM Hooks
* **Gamescope Privileges:** Applies `cap_sys_admin,cap_sys_nice,cap_ipc_lock+ep` to `/usr/bin/gamescope` for HDR support and system priority.
* **Persistence:** Installs an **ALPM Hook** (`/usr/share/libalpm/hooks/gamescope-privs.hook`) to re-apply capabilities after every Gamescope update.
* **DM Deactivation:** Automatically disables `sddm`, `gdm`, `lightdm`, or `lxdm` to ensure a flicker-free boot.

---

## ⚠️ Requirements & Warnings

* **Root Access:** Must be run with `sudo`.
* **Multilib:** The script automatically enables the `[multilib]` repository in `pacman.conf`.
* **Security:** By design, the machine boots directly into the session on TTY1.
* **Post-Install:** A **system reboot** is mandatory to initialize the driver stack and service architecture.

---
**[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)**.