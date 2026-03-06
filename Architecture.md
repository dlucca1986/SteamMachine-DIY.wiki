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
These are the pillars of the **SSoT** (Single Source of Truth) architecture. Each file has an atomic role to ensure the system behaves like a dedicated gaming console.

| Path | Type | Purpose |
| :--- | :--- | :--- |
| `/etc/default/steamos_diy.conf` | **Master Config** | **SSoT**: System identity (User/UID) and global paths injected by the installer. |
| `~/.config/steamos_diy/` | **User Config** | Directory containing YAML manifests for Gamescope flags and game presets. |
| `/var/lib/steamos_diy/next_session` | **State File** | **Atomic**: Persistence flag determining if the next boot loads Steam or Desktop. |
| `/usr/local/lib/steamos_diy/` | **Logic Core** | The "Code Vault": houses the Python engines (`session_launch.py`, `sdy.py`). |
| `/etc/systemd/system/steamos_diy.service` | **System Service** | The boot heart: manages the exclusive TTY1 graphical session lifecycle. |
| `/usr/share/libalpm/hooks/gamescope-privs.hook` | **Pacman Hook** | Restores `setcap` privileges to Gamescope after every package update. |

---

## 🔗 Compatibility Symlinks & Architecture Links
The v1.2.1 installer creates **15 strategic symbolic links**. These are designed to "spoof" the Steam UI (which expects fixed SteamOS paths) and provide quick-access CLI shortcuts for system management.

### 🛡️ SteamOS UI Shims (Compatibility Layer)
These shims are critical for the Game Mode "Settings" menus to function correctly (e.g., timezone management or system updates) without returning system errors.

| Path (Steam Expects) | Target (DIY Logic in `/usr/local/lib/steamos_diy/`) | Purpose |
| :--- | :--- | :--- |
| `/usr/bin/steamos-polkit-helpers/jupiter-biosupdate` | `helpers/jupiter-biosupdate.py` | Prevents UI errors when Steam checks for firmware/BIOS updates. |
| `/usr/bin/steamos-polkit-helpers/steamos-update` | `helpers/steamos-update.py` | Redirects UI update requests to the DIY logic engine. |
| `/usr/bin/steamos-polkit-helpers/steamos-set-timezone` | `helpers/set-timezone.py` | Enables timezone changes directly from the Deck interface. |
| `/usr/bin/steamos-polkit-helpers/jupiter-dock-updater` | `helpers/jupiter-dock-updater.py` | Dummy shim for official Steam Deck Dock compatibility. |
| `/usr/bin/steamos-session-launch` | `session_launch.py` | **Entry Point:** The primary command that spawns the graphical session. |
| `/usr/bin/jupiter-biosupdate` | `helpers/jupiter-biosupdate.py` | System-wide compatibility alias for binary lookup. |
| `/usr/bin/steamos-update` | `helpers/steamos-update.py` | System-wide compatibility alias for binary lookup. |
| `/usr/bin/steamos-select-branch` | `helpers/steamos-select-branch.py` | Mocks the Beta/Stable update channel selection in Steam UI. |

### 🎮 DIY Command Aliases & System Integration
Direct CLI (Command Line Interface) access for the user and Systemd architecture locking.

| Command / System Path | Target (Source Path) | Purpose |
| :--- | :--- | :--- |
| `/usr/local/bin/sdy` | `sdy.py` | The universal Game Discovery and Launcher engine. |
| `/usr/bin/steamos-session-select` | `session_select.py` | Manual session switcher (Steam ↔ Desktop). |
| `/usr/local/bin/sdy-control-center` | `control_center.py` | Launches the PyQt6 Graphical Dashboard (v1.2.1). |
| `/usr/local/bin/sdy-manager` | `manager.py` | Savegame Manager with JSON-based backup logic. |
| `/etc/systemd/system/graphical.target.wants/steamos_diy.service` | `/etc/systemd/system/steamos_diy.service` | **Arch Lock:** Ensures the DIY service starts on boot. |

> **Technical Note:** All targets physically reside in `/usr/local/lib/steamos_diy/`. The installer uses the `ln -sf` (Symbolic Force) flag to ensure links are atomically updated during every new installation or system repair.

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