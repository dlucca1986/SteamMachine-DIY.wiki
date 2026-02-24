[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)

This page provides a deep dive into the **SteamMachine-DIY framework**. It explores the interaction between the centralized configuration, the atomic session management, and the compatibility layers that transform Arch Linux into a **high-performance gaming console**.

---

## 🛠️ The Core Logic Components

### 1. SSoT (Single Source of Truth)
Located at `/etc/default/steamos_diy.conf`. It defines system-wide variables (binaries, user identities, paths, and log levels). All Python scripts source this file to ensure hardware-agnostic behavior.

### 2. Session Launcher (`session_launch.py`)
The heart of the project. Managed by `steamos_diy.service`, it decides whether to boot into Steam (Gaming Mode) or KDE Plasma (Desktop Mode) based on the state file.

### 3. DGM Engine (Dynamic Gamescope Mapping)
Inside `session_launch.py`, this logic parses the `flags:` block in `config.yaml` to build the `gamescope` command dynamically at runtime.

### 4. SDY Discovery Engine (`sdy.py`)
A wrapper that identifies games via SteamAppId or executable name and applies per-game YAML overrides from `games.d/`.

### 5. Control Center (`control_center.py`)
The PyQt6 dashboard that manages YAML configurations using the `ruamel.yaml` library to preserve user comments and formatting.

---

## 🔄 The SSOT Boot Flow

1. **System Boot** ➔ `steamos_diy.service` starts on TTY1 (bypassing DMs).
2. **Initialization** ➔ The launcher sources `/etc/default/steamos_diy.conf`.
3. **Validation** ➔ The launcher checks `/var/lib/steamos_diy/next_session` for the target.
4. **Execution** ➔ 
    * **If Steam**: Generates Gamescope command from YAML ➔ Starts Session ➔ Monitors for 5s (Watchdog).
    * **If Desktop**: Starts KDE Plasma session.
5. **Transition** ➔ `session_select.py` updates the state file atomically and triggers a clean logout/shutdown.

---

## 📂 File System Hierarchy & Logic

### 📂 Core System Files
These are the fundamental components of the SSOT architecture.

| Path | Type | Purpose |
| :--- | :--- | :--- |
| `/etc/default/steamos_diy.conf` | **Master Config** | **SSOT**: System identity (User/UID), global paths, and logs. |
| `~/.config/steamos_diy/config.yaml` | **User Manifesto** | YAML configuration for Gamescope flags and user overrides. |
| `/var/lib/steamos_diy/next_session` | **State File** | **Atomic**: Stores the target for the next session (steam/desktop). |
| `/usr/local/lib/steamos_diy/` | **Logic Core** | Directory containing the Python logic core (`session_launch.py`, `sdy.py`). |
| `/etc/systemd/system/steamos_diy.service` | **System Service** | Manages the TTY1 boot sequence and the session lifecycle. |
| `/usr/share/libalpm/hooks/sdy-privs.hook` | **Pacman Hook** | Restores `setcap` privileges to Gamescope after updates. |

---

## 🔗 Compatibility Symlinks & Architecture Links
The installer creates **15 symbolic links** to maintain Steam UI responsiveness and ensure the SSOT (Single Source of Truth) architecture is correctly locked into the system.

### 🛡️ SteamOS UI Shims (Compatibility Layer)
These shims are essential for the Game Mode interface to handle updates, timezones, and power management without errors.

| Path (Steam Expects) | Target (DIY Logic) | Purpose |
| :--- | :--- | :--- |
| `/usr/bin/steamos-polkit-helpers/jupiter-biosupdate` | `helpers/jupiter-biosupdate.py` | Prevents BIOS check errors in Steam UI. |
| `/usr/bin/steamos-polkit-helpers/steamos-update` | `helpers/steamos-update.py` | Redirects UI update requests to DIY logic. |
| `/usr/bin/steamos-polkit-helpers/steamos-set-timezone` | `helpers/set-timezone.py` | Allows timezone changes from Game Mode. |
| `/usr/bin/steamos-polkit-helpers/jupiter-dock-updater` | `helpers/jupiter-dock-updater.py` | Dummy shim for official dock compatibility. |
| `/usr/bin/steamos-session-launch` | `session_launch.py` | **Core:** Main entry point for the session. |
| `/usr/bin/jupiter-biosupdate` | `helpers/jupiter-biosupdate.py` | System-wide compatibility alias. |
| `/usr/bin/steamos-update` | `helpers/steamos-update.py` | System-wide compatibility alias. |
| `/usr/bin/steamos-select-branch` | `helpers/steamos-select-branch.py` | Dummy shim for update channels. |

### 🎮 DIY Command Aliases & System Integration
Direct CLI access for the user and core systemd architecture locking.

| Command / System Path | Target (Source Path) | Purpose |
| :--- | :--- | :--- |
| `/usr/bin/sdy` | `sdy.py` | Universal Game Discovery Engine. |
| `/usr/local/bin/sdy` | `sdy.py` | Discovery Engine (High-priority PATH alias). |
| `/usr/bin/steamos-session-select` | `session_select.py` | Manual session switcher (Steam/Desktop). |
| `/usr/local/bin/sdy-control-center` | `control_center.py` | Launches the PyQt6 Graphical Dashboard. |
| `/usr/bin/sdy-backup` | `backup_tool.py` | Maintenance: System backup utility. |
| `/usr/bin/sdy-restore` | `restore.py` | Maintenance: System restore utility. |
| `/etc/systemd/system/graphical.target.wants/steamos_diy.service` | `/etc/systemd/system/steamos_diy.service` | **Architecture Lock:** Ensures the service starts on boot. |

> **Note:** All script targets reside in `/usr/local/lib/steamos_diy/`. The installer uses `ln -sf` to ensure these 15 links are atomically updated during every installation or repair.

---

## 💡 Tech Tip: Early KMS (Kernel Mode Setting)
To achieve a professional "Console-like" experience and avoid monitor flickering, your graphics drivers should load as early as possible.

#### **Method A: For Systems using `mkinitcpio` (Standard Arch)**
Edit `/etc/mkinitcpio.conf` and add your driver to the `MODULES` array:
* **AMD**: `MODULES=(amdgpu)` | **Intel**: `MODULES=(i915)` | **NVIDIA (NVK)**: `MODULES=(nouveau)`

*Run: `sudo mkinitcpio -P`*

#### **Method B: For Systems using `dracut` (EndeavourOS Default)**
Create `/etc/dracut.conf.d/kms.conf` and add:
`force_drivers+=" amdgpu "` (Use `i915` or `nouveau` if needed).

*Run: `sudo dracut-rebuild`*

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)