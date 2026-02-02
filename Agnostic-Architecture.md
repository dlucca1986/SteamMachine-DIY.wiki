# 🏛️ Agnostic Architecture (System-Integrated Overlay)

> [!TIP]
> This page refers to the **v3.1.0+** Agnostic Architecture.

The core philosophy of **SteamMachine-DIY v3.1.0** is to provide a "System Overlay" that remains hardware-agnostic. This means the project doesn't force a specific driver or vendor, but instead builds an intelligent environment that adapts to your Arch Linux installation.

---

## 🧩 The Three Pillars of the Architecture

The system is built on three fundamental layers that ensure stability and performance:

### 1. The Master Global Config (`/etc/default/steamos-diy`)
Instead of hardcoding paths or settings into scripts, everything is centralized.
* **Why Agnostic?**: It allows the same script to behave differently based on the hardware detected during installation (e.g., setting different base Gamescope flags for Intel vs. AMD).
* **Persistence**: System-wide defaults are stored here, ensuring that even if a user deletes their local config, the system remains bootable.

### 2. Systemd User Units (The Orchestrator)
We use the power of `systemd --user` to manage sessions. This is a cleaner approach than old-school `.xinitrc` scripts.
* **Service Encapsulation**: Gaming Mode (`steamos-gamemode.service`) and Desktop Mode are treated as independent units.
* **The Conflict Logic**: Using the `Conflicts=` directive, Systemd ensures that launching one session gracefully kills the other, freeing up the GPU (DRM Master Lease) for the incoming process.

### 3. FHS-Compliant Pathing (The "Shim" Layer)
Steam expects certain paths to exist (like official Steam Deck binaries). Our architecture follows the **Filesystem Hierarchy Standard**:
* **Binaries**: Stored in `/usr/local/bin/steamos-helpers/`.
* **Symlinks**: We create controlled links in `/usr/bin/` only where strictly necessary for Steam UI compatibility.
* **Result**: Your system remains "clean" Arch Linux, but the Steam UI thinks it's running on a Steam Deck.

---

## 📁 File System Hierarchy & Logic

To ensure Steam's advanced features work seamlessly, we mimic the SteamOS structure while maintaining a clean separation between core system binaries and custom user logic. This "Shim Layer" ensures that official Steam updates don't break the host system.

| Path | Type | Purpose |
| :--- | :--- | :--- |
| `/etc/default/steamos-diy` | **Global Config** | The "Single Source of Truth". Stores system-wide hardware defaults and log tags. |
| `/usr/local/bin/steamos-session-launch` | **Master Binary** | The intelligent orchestrator (v3.1.0) that handles Gamescope and Steam. |
| `/etc/systemd/user/steamos-gamemode.service` | **Systemd Unit** | Defines the Gaming Mode session and its conflicts with the Desktop environment. |
| `/usr/bin/steamos-polkit-helpers/*` | **Privileged Helpers** | Agnostic scripts for power management, screen brightness, and Wi-Fi control. |
| `/etc/sudoers.d/steamos-diy` | **Security Policy** | Grants restricted, passwordless access to specific hardware helpers only. |
| `~/.config/steamos-diy/config` | **User Override** | Optional file for user-specific tweaks (HDR, Custom Res, Refresh Rate). |
| `/var/log/steamos-diy.log` | **Global Log** | Centralized diagnostic file for both Launcher and Steam error extraction. |

---

### 🧠 The "Shim" Philosophy
Steam expects certain commands to exist (like `steamos-reboot` or `steamos-control-pxe`). Instead of modifying your system binaries, we use **Symlinks** and **Wrappers**:

1.  **Non-Intrusive Integration**: We place our logic in `/usr/local/bin/` (which has priority in the `$PATH`) rather than touching `/usr/bin/` directly whenever possible.
2.  **Agnostic Redirection**: When Steam calls a "Deck-specific" function, our architecture intercepts it and translates it into a standard Arch Linux command (e.g., calling `systemctl` instead of a proprietary SteamOS binary).
3.  **Clean Uninstallation**: Since we track every link and file in this hierarchy, running the `uninstall.sh` script restores your Arch Linux filesystem to its original state without leaving "orphan" scripts behind.

---

## 🔄 The Agnostic Boot Flow

This diagram explains how the system moves from power-on to the UI:

1.  **BIOS/UEFI** ➔ **GRUB/Systemd-Boot** (Early KMS loads `amdgpu` or `i915`).
2.  **TTY1 Autologin** ➔ `agetty` logs in the user without a Display Manager.
3.  **User Profile Trigger** ➔ Detects TTY1 and starts the Systemd User Unit.
4.  **Hardware Detection** ➔ `steamos-session-launch` queries DRM for native resolution.
5.  **Gamescope Launch** ➔ Steam starts with the optimized hardware parameters.

---

## 🛠️ Hardware Abstraction Layer (HAL)

| Component | Agnostic Logic |
| :--- | :--- |
| **GPU Drivers** | Works with any Mesa-compliant driver (AMD/Intel). |
| **Resolution** | Dynamically queried from `/sys/class/drm/` at every boot. |
| **Input** | Uses `libinput` and `evdev` through Gamescope for universal controller support. |
| **Audio** | Bridges to the user's Pipewire/PulseAudio session via D-Bus detection. |

---

## 🛡️ Safety & Reversibility
Architecture-agnostic also means "System-Safe". 
* **Minimal Sudoers**: Only specific helpers have passwordless access via `/etc/sudoers.d/steamos-diy`.
* **The Uninstaller**: Because we use a structured overlay, the uninstaller knows exactly which files to remove and which links to break, returning your Arch system to its "vanilla" state.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)