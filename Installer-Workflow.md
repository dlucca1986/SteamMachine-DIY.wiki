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

### 4. SteamOS Compatibility Shims (Transparency Note)
To ensure the Steam UI functions correctly without reporting errors, the installer creates **14 symbolic links** (7 UI Compatibility Shims + 7 DIY Command Aliases). These links "trick" Steam into thinking it is running on a native Steam Deck by providing expected paths for BIOS updates, system utilities, and session management.

* **Polkit Helpers:** Deploys critical shims to `/usr/bin/steamos-polkit-helpers/` for Timezone, BIOS, and System Update management.
* **System Binaries:** Links DIY tools to standard SteamOS paths like `/usr/bin/steamos-update` and `/usr/bin/jupiter-biosupdate`.
* **Discovery Engine:** For maximum accessibility, the `sdy` discovery tool is linked to both `/usr/bin/sdy` and `/usr/local/bin/sdy`.

### 5. Systemd Service Integration (The Core Architecture)
We replace the traditional login screen with a custom system-level service:
* **The `steamos_diy.service`**: This service takes exclusive control of **TTY1**.
* **PAM Initialization**: It uses `PAMName=login` to simulate a real login, granting full access to sound and 3D acceleration.
* **Environment Injection**: It manually sets `XDG_RUNTIME_DIR` for Wayland functionality.
* **Watchdog Protection**: The service is set to `Restart=always` to prevent system hangs.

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