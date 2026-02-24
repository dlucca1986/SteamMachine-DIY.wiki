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

## 🔗 Compatibility Symlinks (SteamOS Shims)
The installer creates **14 symbolic links** (7 UI Compatibility Shims + 7 DIY Command Aliases) to maintain Steam UI responsiveness and provide quick CLI commands.

### 🛡️ Polkit & System Helpers (UI Compatibility)
| Path (Steam Expects) | Target | Purpose |
| :--- | :--- | :--- |
| `/usr/bin/steamos-polkit-helpers/jupiter-biosupdate` | `/usr/local/lib/steamos_diy/jupiter-biosupdate` | Prevents BIOS errors in Steam UI. |
| `/usr/bin/steamos-polkit-helpers/steamos-update` | `/usr/local/lib/steamos_diy/steamos-update` | Handles the system update check. |
| `/usr/bin/steamos-polkit-helpers/steamos-set-timezone` | `/usr/local/lib/steamos_diy/steamos-set-timezone` | Syncs system time via UI. |
| `/usr/bin/steamos-polkit-helpers/jupiter-dock-updater` | `/usr/local/lib/steamos_diy/jupiter-dock-updater` | Dummy shim for dock compatibility. |
| `/usr/bin/jupiter-biosupdate` | `/usr/local/lib/steamos_diy/jupiter-biosupdate` | Global compatibility alias. |
| `/usr/bin/steamos-update` | `/usr/local/lib/steamos_diy/steamos-update` | Global compatibility alias. |
| `/usr/bin/steamos-select-branch` | `/usr/local/lib/steamos_diy/steamos-select-branch` | Dummy shim for update branches. |

### 🎮 User Binaries & Dispatchers (DIY Commands)
| Command Alias | Target | Purpose |
| :--- | :--- | :--- |
| `/usr/bin/steamos-session-launch` | `/usr/local/lib/steamos_diy/session_launch.py` | Starts the session cycle. |
| `/usr/bin/steamos-session-select` | `/usr/local/lib/steamos_diy/session_select.py` | Quick switch: Steam <-> Plasma. |
| `/usr/bin/sdy` | `/usr/local/lib/steamos_diy/sdy.py` | Universal Game Discovery Engine (in `/usr/bin`). |
| `/usr/local/bin/sdy` | `/usr/local/lib/steamos_diy/sdy.py` | Discovery Engine alias (in `/usr/local/bin`). |
| `/usr/bin/sdy-control-center` | `/usr/local/lib/steamos_diy/dashboard.py` | PyQt6 Graphical Dashboard. |
| `/usr/bin/sdy-backup` | `/usr/local/lib/steamos_diy/backup_system` | Maintenance backup utility. |
| `/usr/bin/sdy-restore` | `/usr/local/lib/steamos_diy/restore_system` | Maintenance restore utility. |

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