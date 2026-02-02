# 🏛️ Agnostic Architecture (System-Integrated Overlay)

> [!TIP]
> This page refers to the **v3.1.0+** Agnostic Architecture.

The core philosophy of **SteamMachine-DIY v3.1.0** is to provide a "System Overlay" that remains hardware-agnostic. Instead of forcing specific drivers, it builds an intelligent environment that adapts to your Arch Linux installation, ensuring a "vanilla" system feel with SteamOS-like power.

---

## 🧩 The Three Pillars of the Architecture

### 1. The Master Global Config (`/etc/default/steamos-diy`)
Everything is centralized. This file is the "Single Source of Truth."
* **Agnostic Design**: Scripts behave differently based on hardware detected (e.g., specific Gamescope flags for Intel vs. AMD).
* **Persistence**: Stores system-wide defaults and centralized log tags, ensuring the system remains bootable even without user configs.

### 2. Systemd User Units (The Orchestrator)
We use `systemd --user` to manage sessions, replacing legacy `.xinitrc` scripts.
* **The Conflict Logic**: Using the `Conflicts=` directive, starting Gaming Mode automatically stops Desktop Mode. This force-clears the DRI (GPU) lease, preventing the common "black screen" or "resource busy" errors.
* **Session Isolation**: Units run via `dbus-run-session` to provide a stable, private bus for Steam.

### 3. FHS-Compliant Pathing (The "Shim" Layer)
We follow the **Filesystem Hierarchy Standard** to mimic SteamOS structure:
* **Non-Intrusive**: Logic resides in `/usr/local/bin/` (higher $PATH priority) rather than touching `/usr/bin/` directly.
* **Agnostic Redirection**: Steam calls "Deck-specific" commands, which our architecture intercepts and translates into standard Arch Linux commands.

---

## 🛠️ The Core Logic Components



### 🔄 The Session Selector (`steamos-session-select`)
This is the "Gearbox." It handles the transition between environments.
* **Detach Logic**: Uses `systemd-run --user --detached` to ensure the switch survives the termination of the calling session (e.g., when clicking "Switch to Desktop").

### 🚀 The Universal Game Wrapper (`sdy`)
An intelligent proxy for Steam games.
* **Dynamic Configs**: Auto-generates per-game configs in `~/.config/steamos-diy/games/`.
* **Command Injection**: Allows per-game prefixes (like `mangohud`) or arguments without touching Steam launch options.
* **Diagnostic Markers**: Injects `SDY_REATTIVO_START` into Steam logs for precise error tracking.

---

## 📁 File System Hierarchy

| Path | Type | Purpose |
| :--- | :--- | :--- |
| `/etc/default/steamos-diy` | **Global Config** | Master settings and log tags. |
| `/usr/local/bin/steamos-session-launch` | **Master Binary** | Intelligent orchestrator for Gamescope/Steam. |
| `/usr/local/bin/steamos-session-select` | **Selector** | Handles the "Desktop/Steam" switch logic. |
| `/usr/local/bin/sdy` | **Wrapper** | Per-game optimization and diagnostic markers. |
| `/etc/systemd/user/steamos-gamemode@.service` | **User Unit** | The primary Gaming Mode orchestrator. |
| `/etc/systemd/system/steamos-exit-splash.service` | **System Unit** | Manages shutdown/reboot visual feedback. |
| `/etc/systemd/system/getty@tty1.service.d/` | **Override** | Enforces TTY1 Autologin for DM-Less boot. |
| `/etc/sudoers.d/steamos-diy` | **Security** | Passwordless access to specific hardware helpers. |

---

## 🔄 The Agnostic Boot Flow

1. **BIOS/UEFI** ➔ **GRUB/Dracut/Mkinitcpio** (Early KMS loads GPU drivers).
2. **TTY1 Autologin** ➔ `agetty` logs in the user without a Display Manager.
3. **User Profile Trigger** ➔ Detects TTY1 and starts the Systemd User Unit.
4. **Hardware Detection** ➔ `steamos-session-launch` queries DRM for native resolution.
5. **Gamescope Launch** ➔ Steam starts with optimized hardware parameters.

---

## 🛠️ Hardware Abstraction Layer (HAL)

| Component | Agnostic Logic |
| :--- | :--- |
| **GPU Drivers** | Works with any Mesa-compliant driver (AMD/Intel). |
| **Resolution** | Dynamically queried from `/sys/class/drm/` at every boot. |
| **Input** | Uses `libinput` and `evdev` through Gamescope for universal support. |
| **Audio** | Bridges to Pipewire/PulseAudio session via D-Bus detection. |

---

## 🛡️ Safety & Reversibility
* **Minimal Sudoers**: Restricted access to specific hardware helpers only.
* **The Uninstaller**: Restores your Arch system to its "vanilla" state by removing the overlay and breaking symlinks.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)