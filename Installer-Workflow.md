[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![Logic](https://img.shields.io/badge/Logic-Systemd%20Service%20Architecture-blue.svg)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)

This page provides a technical overview of the **SteamMachine-DIY Installer**, a specialized automation tool designed to deploy the SSOT (Single Source of Truth) architecture. Following the **KISS** philosophy, it performs deep system integration by replacing the standard login flow with a dedicated systemd service architecture.

---

## 🚀 Installation Stages

### 1. Hardware & Driver Audit
The installer identifies your GPU via `lspci` to ensure the minimum Vulkan requirements are met:
* **Vendor Detection:** Identifies AMD, Intel, or NVIDIA hardware.
* **Safe-Install Logic:** To prevent overwriting custom configurations, the installer **will not** install drivers if it detects active kernel modules for AMDGPU, Intel (i915/xe), or NVIDIA.

### 2. Dependency & Privilege Management
Ensures the system is "Console-Ready" and the user has the necessary hardware access:
* **Core Stack:** Installs `steam`, `gamescope`, `mangohud`, `python-pyqt6`, `python-ruamel-yaml`, and `qdbus6`.
* **Hardware Groups:** Adds your user to critical groups including `video`, `render`, `input`, `audio`, and `autologin`.

### 3. SSOT Deployment & Filesystem Policy
The installer implements the **Single Source of Truth** strategy:
* **System Master:** Generates `/etc/default/steamos_diy.conf`, injecting your **Username**, **UID**, and home paths.
* **Binary Hierarchy:** All core Python logic is placed in `/usr/local/lib/steamos_diy/`.
* **State Management:** The file used to track the session state is stored at `/var/lib/steamos_diy/next_session`.

### 4. SteamOS Compatibility Shim Layer
To ensure the Steam UI functions correctly and provides a seamless "Deck-like" experience, the installer creates **15 symbolic links**. These links map DIY logic to the standard paths expected by the Steam Client:

* **Polkit Helpers (4):** Maps time, BIOS, and update management to `/usr/bin/steamos-polkit-helpers/`.
* **System Binaries (4):** Standard aliases like `steamos-update`, `jupiter-biosupdate`, `steamos-select-branch` and `steamos-session-launch`.
* **Unified Discovery (2):** The `sdy` tool is cross-linked in both `/usr/bin/` and `/usr/local/bin/`.
* **Management Suite (4):** CLI access to `sdy-backup`, `sdy-restore`, `sdy-control-center` and `steamos-session-select`.
* **Architecture Link (1):** Mandatory systemd unit linking for the graphical target.

### 5. Systemd Service Integration (The Core Architecture)
We replace the traditional login screen with a custom system-level service to achieve a console-like boot experience:

* **TTY1 Lockdown & Getty Masking:** The installer **masks** `getty@tty1.service` to prevent terminal conflicts and takes exclusive control of **TTY1**. This ensures a flicker-free boot transition directly into the graphical session.
* **PAM Initialization:** The service uses `PAMName=login` to simulate a real user login, granting the session full access to hardware resources like sound (Pipewire/ALSA) and 3D acceleration.
* **Environment Injection:** It dynamically handles the `XDG_RUNTIME_DIR` and necessary Wayland environment variables to ensure `gamescope` and `plasma` function correctly without a Display Manager.
* **Watchdog Protection:** The service is configured with `Restart=always`, ensuring that if the session crashes, the system automatically attempts to recover and restart the interface.

### 6. Security Policy & Pacman Hooks
* **Gamescope Privileges:** The installer applies `setcap 'cap_sys_admin,cap_sys_nice,cap_ipc_lock+ep'` to `/usr/bin/gamescope` for maximum performance.
* **ALPM Hooks:** Installs a hook at `/usr/share/libalpm/hooks/gamescope-privs.hook` to automatically re-apply these privileges after every Gamescope update.
* **DM Deactivation:** Automatically **disables** any detected Display Manager (SDDM, GDM, LightDM, LXDM) to prevent session hijacking.

---

## ⚠️ Requirements & Warnings

* **Root Access:** Must be run with `sudo`.
* **NVIDIA Support:** Optimized for the open-source **NVK** stack.
* **Security:** By enabling passwordless TTY1 access via systemd, the machine will boot directly into the session.
* **Post-Install:** A **reboot** is mandatory to initialize the new service stack.

---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)