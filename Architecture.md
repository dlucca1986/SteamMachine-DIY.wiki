[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Logic](https://img.shields.io/badge/Logic-Atomic%20State%20Control-green.svg)](#)

This page provides a deep dive into the **SteamMachine-DIY framework**. It explores the interaction between the centralized configuration, the atomic session management, and the compatibility layers that transform Arch Linux into a **high-performance gaming console**.

---

## 🧩 The Three Pillars of the SSOT Architecture

### 1. The Master Global Config (`/etc/default/steamos_diy.conf`)
This file is the **Single Source of Truth (SSOT)**. It centralizes system-level identity and environment logic.
* **Global Identity**: Defines `CONSOLE_USER` and `REAL_UID`, the anchor points for all session permissions.
* **Path Derivation**: Core system paths (Logs, State, Logic) are defined here, ensuring the framework remains hardware-agnostic and portable.

### 2. The Python Session Manager (`session_launch.py`)
A robust, high-level manager that replaces fragile shell loops with structured logic.
* **State-Driven Execution**: Monitors the `next_session` state file to decide whether to launch **Gamescope** (Gaming Mode) or **KDE Plasma** (Desktop Mode).
* **Atomic State Updates**: Uses `os.replace` for all state transitions. This "atomic move" ensures the system state never becomes corrupted during a power loss.

### 3. FHS-Compliant Shim Layer
We adhere to the **Filesystem Hierarchy Standard** while providing the compatibility Steam expects via a clean symlink system.
* **Steam Deception**: Maps legacy SteamOS paths to our agnostic Python helpers.
* **Zero Pollution**: All custom logic is isolated. Removing these symlinks restores the system to a "vanilla" Arch Linux state.

---

## 📂 File System Hierarchy & Logic

### 📂 Core System Files
These are the fundamental components of the SSOT architecture.

| Path | Type | Purpose |
| :--- | :--- | :--- |
| `/etc/default/steamos_diy.conf` | **Master Config** | **SSOT**: System identity (User/UID), global paths, and logs. |
| `~/.config/steamos_diy/config.yaml` | **User Manifesto** | YAML-based configuration for Gamescope flags and user overrides. |
| `/var/lib/steamos_diy/next_session` | **State File** | **Atomic**: Stores the target for the next session (steam/plasma). |
| `/usr/local/lib/steamos_diy/` | **Logic Core** | Directory containing the Python logic (`session_launch.py`, `sdy.py`). |
| `/etc/systemd/system/steamos_diy.service` | **System Service** | Manages the TTY1 boot sequence and the session lifecycle. |
| `/usr/share/libalpm/hooks/gamescope-privs.hook` | **Pacman Hook** | Automatically restores `setcap` privileges after Gamescope updates. |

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

## 🛠️ The Core Logic Components

### 🔄 Dynamic Parameter Mapping (DPM)
The launcher features a translation engine that bridges the gap between the YAML Manifesto and Gamescope flags:
1. **Extraction**: Parses `config.yaml` to isolate user-defined flags (e.g., FSR, HDR, Sharpness).
2. **Translation**: Automatically maps YAML keys into optimized command-line arguments.
3. **Execution**: Dynamically assembles the `gamescope` command string at runtime.

### 🚀 The `sdy` Discovery Engine
An intelligent proxy for Steam games that eliminates hardcoded launch options via recursive profile discovery.
* **Recursive Search**: Climbs the directory tree to find a `.yaml` profile based on `SteamAppId` or folder name.
* **Environment Injection**: Injects per-game wrappers (MangoHud, GameMode, custom variables) dynamically into the execution shell.

---

## 🔄 The SSOT Boot Flow

1. **Firmware (UEFI/BIOS)** ➔ **Bootloader** (GRUB/systemd-boot).
2. **Kernel Init (Early KMS)** ➔ Graphics drivers load early for a flicker-free transition.
3. **Systemd Service** ➔ `steamos_diy.service` starts on TTY1, bypassing traditional Display Managers.
4. **Environment Initialization** ➔ The service sets `XDG_RUNTIME_DIR` and initializes the session via **PAM**.
5. **Logic Load** ➔ The launcher sources `/etc/default/steamos_diy.conf` to identify the user and paths.
6. **Session Loop** ➔ Launcher reads the atomic state and starts either Gamescope or Plasma.

---

## 💡 Tech Tip: Early KMS (Kernel Mode Setting)
To achieve a professional "Console-like" experience and avoid monitor flickering, your graphics drivers should load as early as possible.

#### **Method A: For Systems using `mkinitcpio` (Standard Arch)**
Edit `/etc/mkinitcpio.conf`:

```bash
sudo nano /etc/mkinitcpio.conf
```

and add your driver to the `MODULES` array:

* **AMD**: `MODULES=(amdgpu)` | **Intel**: `MODULES=(i915)` | **NVIDIA (NVK)**: `MODULES=(nouveau)`

*Then run: `sudo mkinitcpio -P`*

#### **Method B: For Systems using `dracut` (EndeavourOS Default)**
Create `/etc/dracut.conf.d/kms.conf`:

```bash
sudo nano /etc/dracut.conf.d/kms.conf
```
and add:

```bash
#force_drivers+=" amdgpu "    # For AMD
# force_drivers+=" i915 "     # For Intel
# force_drivers+=" nouveau "  # For NVIDIA (NVK)
```
(Uncomment only the one relevant to your hardware)

Then run: `sudo dracut-rebuild `(or `sudo reinstall-kernels` on EndeavourOS)

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)