[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Logic](https://img.shields.io/badge/Logic-Atomic%20State%20Control-green.svg)](#)

This page provides a deep dive into the **SteamMachine-DIY framework**. It explores the interaction between the centralized configuration, the atomic session management, and the compatibility layers that transform Arch Linux into a **high-performance gaming console**.

---

## 🧩 The Three Pillars of the SSOTH Architecture

### 1. The Master Global Config (`/etc/default/steamos-diy`)
Everything is centralized. This file is the **Single Source of Truth**.
* **Global Identity**: Defines the `CONSOLE_USER` and `USER_ID` that the entire system orbits around.
* **Path Derivation**: All critical paths (Logs, Configs, Next-Session) are dynamically built from this file, ensuring the overlay works on any machine regardless of the username.
* **KISS Design**: It uses standard shell exports, making it compatible with any script or binary in the project.

### 2. The Atomic Session Loop (steamos-session-launcher)
A robust shell-based **Session Manager** that replaces complex service managers.
* **The "While True" Loop**: A persistent launcher monitors the `next_session` state. When one session (Steam or Plasma) ends, it immediately evaluates the next target.
* **Atomic Transitions**: Session switching uses the `tmp + mv` technique. This ensures that even a sudden power loss during a "Switch to Desktop" won't leave the system in an undefined state.
* **Visual Handover**: The `ssoth_banner` function provides professional TTY1 feedback, clearing the screen and showing a clean ASCII UI between transitions.

### 3. FHS-Compliant "Shim" Layer
We follow the **Filesystem Hierarchy Standard** to mimic the SteamOS structure using a clean symlink system.
* **Steam Deception**: We map expected SteamOS paths to our agnostic helpers in `/usr/local/bin/`.
* **Zero Pollution**: The system remains "vanilla" Arch. Deleting the symlinks and the master config effectively removes the overlay.

---

## 📂 File System Hierarchy & Logic

### 📂 Core System Files
| Path | Type | Purpose |
| :--- | :--- | :--- |
| `/etc/default/steamos-diy` | **Master Config** | SSOTH: Identity, environment variables, and global paths. |
| `~/.config/steamOs/config` | **User Config** | Dynamic `GS_` mapping and user-specific overrides. |
| `~/.config/steamOs/backups` | **User Backup** | The default directory where backups are stored. |
| `~/.config/steamOs/next_session` | **State File** | Stores the target for the next session (Atomic). |
| `/usr/local/bin/steamos-session-launch` | **Launcher** | The core loop manager and Gamescope orchestrator. |
| `/usr/local/bin/steamos-session-select` | **Dispatcher** | Trigger session switches between Steam and Desktop. |
| `/usr/local/bin/sdy` | **Discovery** | The Universal Game Wrapper (Discovery Engine). |
| `/usr/local/bin/steamos-diy-control` | **Control Center** | PyQt6 Dashboard for SteamOS-DIY. |
| `/usr/local/bin/backup_system` | **Control Center** | Internal utility used by the Dashboard for system backups. |
| `/usr/local/bin/restore_system` | **Control Center** | Internal utility used by the Dashboard for system restore. |

---

### 🔗 Main Application Symlinks (The Compatibility Layer)
Steam expects specific binaries to exist. We provide them via symlinks to our agnostic logic.

| Binary Path (Steam Expects) | Target (Our Agnostic Logic) | Purpose |
| :--- | :--- | :--- |
| `/usr/bin/steamos-session-select` | `/usr/local/bin/steamos-session-select` | Manages the transition between Steam and Plasma. |
| `/usr/bin/steamos-update` | `/usr/local/bin/steamos-helpers/steamos-update` | Informs Steam that the system is up to date. |
| `/usr/bin/jupiter-biosupdate` | `/usr/local/bin/steamos-helpers/jupiter-biosupdate` | Prevents BIOS update errors on non-Valve hardware. |
| `/usr/bin/steamos-set-timezone` | `/usr/local/bin/steamos-helpers/steamos-set-timezone` | Handles timezone synchronization with the UI. |

---

### 🛡️ Privileged Polkit Helpers
Certain Steam UI functions expect specific scripts in the `steamos-polkit-helpers` subfolder.

| Path in `/usr/bin/steamos-polkit-helpers/` | Logic Description |
| :--- | :--- |
| `steamos-set-timezone` | Maps UI timezone changes to the system `timedatectl`. |
| `jupiter-biosupdate` | Proxy shim to prevent hardware-specific BIOS errors. |
| `steamos-update` | Proxy shim to ensure the "System Update" button doesn't hang. |

> **💡 Implementation Note:** This structure ensures that the Steam UI remains fully responsive. Without these shims, the "System" menu might display "Checking for updates..." infinitely.

---

## 🛠️ The Core Logic Components

### 🔄 Dynamic Gamescope Mapping (DGM)
The launcher implements a sophisticated mapping engine that bridges the gap between simple shell variables and complex compositor flags:
1. **Extraction**: It parses the user config, isolating variables starting with `GS_`.
2. **Translation**: It strips the prefix and converts underscores into hyphens (e.g., `GS_max_scale` ➔ `--max-scale`).
3. **Execution**: It assembles the final `gamescope` command string dynamically.

> [!TIP]
> **Master the GS_ Prefix:** To learn how to customize your resolution, filters, and performance flags, check out the:
>
> 🔍 **[Dynamic Gamescope Mapping Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Dynamic-Gamescope-Mapping)**

---

### 🚀 The `sdy` Discovery Engine
An intelligent proxy for Steam games that eliminates the need for hardcoded launch options through a recursive discovery logic.
* **Recursive Search**: It climbs up to 3 directory levels to find a `.conf` file based on either the executable name or the parent folder name.
* **Environment Injection**: It sources game-specific profiles directly into the execution shell, allowing for tailored wrappers (MangoHud, GameMode, etc.).



> [!TIP]
> **Fine-tune your Games:** For detailed instructions on creating per-game overrides and using the discovery engine, see:
>
> 🔍 **[Universal Game Wrapper (sdy) Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Universal-Game-Wrapper-(sdy))**

---

## 🔄 The SSOTH Boot Flow

1. **Firmware (UEFI/BIOS)** ➔ **Bootloader** (GRUB or systemd-boot).
2. **Kernel Init (Early KMS)** ➔ Graphics drivers load early in the initramfs for a flicker-free transition.
3. **TTY1 Autologin** ➔ `agetty` logs in the `CONSOLE_USER` automatically without a DM.
4. **Profile Trigger** ➔ `~/.bash_profile` detects TTY1 and executes `steamos-session-launch`.
5. **Master Config Load** ➔ Launcher sources `/etc/default/steamos-diy`.
6. **Session Loop** ➔ Launcher reads `next_session` and starts Steam or Plasma.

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

## 🛡️ Safety & Reversibility
* **Zero Display Manager**: By bypassing SDDM/GDM, we eliminate a huge layer of complexity and potential Wayland crashes.
* **The Uninstaller**: Restores your Arch system to its original state by removing the SSOTH Master config and deleting the `/usr/bin/` symlinks.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)