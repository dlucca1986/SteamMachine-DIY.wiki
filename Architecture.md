[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Session](https://img.shields.io/badge/Logic-Atomic%20State-orange.svg)](#)
[![Framework](https://img.shields.io/badge/Framework-SSoT%20Architecture-blue.svg)](#)


This page provides an overview into the **SteamMachine-DIY framework**. It documents the interaction between the configuration, session management, and compatibility layers.

---

## 🛠️ The Core Logic Components

### 0. Core Engine (`utils.py`)
The framework's base component. It centralizes all critical functions: atomic writes, hardware-safe logging (`qlog`/`jlog`), SSoT variable resolution, and permission enforcement (`fix_ownership`). No script runs without importing this engine.

> [!IMPORTANT]
> **TESTING BRANCH ONLY:** This feature is currently available exclusively in the `testing` branch for validation.
>

---

### 1. SSoT (Single Source of Truth)
Located at `/etc/default/steamos_diy.conf`. It defines system-wide variables (binaries, user identities, paths, and log levels). All Python scripts source this file to ensure hardware-agnostic behavior.

### 2. Session Launcher (`session_launch.py`)
Managed by `steamos_diy.service`, it decides whether to boot into Steam (Gaming Mode) or KDE Plasma (Desktop Mode) based on the state file.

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

| Path | Type | Purpose |
| :--- | :--- | :--- |
| `/etc/default/steamos_diy.conf` | **Master Config** | **SSoT**: System identity (User/UID) and global paths injected by the installer. |
| `~/.config/steamos_diy/` | **User Config** | Directory containing YAML manifests for Gamescope flags and user presets. |
| `/var/lib/steamos_diy/next_session` | **State File** | **Atomic**: Persistence flag determining if the next boot loads Steam or Desktop. |
| `/usr/local/lib/steamos_diy/` | **Logic Core** | Stores framework logic and Python engines (`session_launch.py`, `sdy.py`). |
| `/etc/systemd/system/steamos_diy.service` | **System Service** | Manages the TTY1 graphical session lifecycle. |
| `/usr/share/libalpm/hooks/gamescope-privs.hook` | **Pacman Hook** | Restores `setcap` privileges to Gamescope after every package update. |

---

## 🔗 Architecture & Compatibility Layer

The v1.2.1 installer synchronizes **11 strategic symbolic links**. These fulfill two distinct roles:

* **SteamOS UI Shims**: "Spoof" the environment to satisfy Steam's requirement for fixed SteamOS paths. These prevent UI errors in Game Mode by redirecting system requests (updates, BIOS, timezone) to the steamos_diy logic.

* **Management Shortcuts**: Provide clean, system-wide CLI access to the framework’s core binaries and user tools.

| Path (Steam Expects) | Target (DIY Logic in `/usr/local/lib/steamos_diy/`) | Purpose |
| :--- | :--- | :--- |
| `/usr/bin/steamos-polkit-helpers/jupiter-biosupdate` | `helpers/jupiter-biosupdate.py` | Prevents UI errors when Steam checks for firmware. |
| `/usr/bin/steamos-polkit-helpers/steamos-update` | `helpers/steamos-update.py` | Redirects UI update requests to the DIY engine. |
| `/usr/bin/steamos-polkit-helpers/steamos-set-timezone` | `helpers/set-timezone.py` | Enables timezone changes directly from the Deck interface. |
| `/usr/bin/steamos-polkit-helpers/jupiter-dock-updater` | `helpers/jupiter-dock-updater.py` | Dummy shim for official Steam Deck Dock compatibility. |
| `/usr/bin/steamos-session-launch` | `session_launch.py` | **Entry Point:** Primary command to spawn the graphical session. |
| `/usr/bin/steamos-session-select` | `session_select.py` | Logic to toggle between Steam and Desktop modes. |
| `/usr/bin/jupiter-biosupdate` | `helpers/jupiter-biosupdate.py` | System-wide compatibility alias for binary lookup. |
| `/usr/bin/steamos-update` | `helpers/steamos-update.py` | System-wide compatibility alias for binary lookup. |
| `/usr/bin/steamos-select-branch` | `helpers/steamos-select-branch.py` | Mocks the Beta/Stable update channel selection in Steam UI. |
| `usr/local/bin/sdy` | `sdy.py` | CLI wrapper for game execution. |
| `/usr/local/bin/sdy-control-center` | `control_center.py` | CLI entry point for the Dashboard. |

---

## 💡 Tech Tip: Early KMS (Kernel Mode Setting)
To achieve a professional "Console-like" experience and avoid monitor flickering, your graphics drivers should load as early as possible.

#### **Method A: For Systems using `mkinitcpio` (Standard Arch)**
Edit `/etc/mkinitcpio.conf` and add your driver to the `MODULES` array:
* **AMD**: `MODULES=(amdgpu)` | **Intel**: `MODULES=(i915)` | **NVIDIA (NVK)**: `MODULES=(nouveau)`

**Run**: `sudo mkinitcpio -P`

#### **Method B: For Systems using `dracut` (EndeavourOS Default)**
Create `/etc/dracut.conf.d/kms.conf` and add:
`force_drivers+=" amdgpu "` (Use `i915` or `nouveau` if needed).

**Run**: `sudo dracut-rebuild` , or sudo `reinstall-kernels`

---
**[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)**.