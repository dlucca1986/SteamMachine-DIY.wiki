# 🏛️ Agnostic Architecture (System-Integrated Overlay)

> [!TIP]
> This page refers to the **v3.1.0+** Agnostic Architecture.
> The core philosophy of **SteamMachine-DIY v3.1.0** is to provide a "System Overlay" that remains hardware-agnostic.
>
> Instead of forcing specific drivers or vendors, it builds an intelligent environment that adapts to your Arch Linux installation, ensuring a "vanilla" system feel with SteamOS-like power.

---

## 🧩 The Three Pillars of the Architecture

### 1. The Master Global Config (`/etc/default/steamos-diy`)
Everything is centralized. This file is the **Single Source of Truth**.
* **Agnostic Design**: Scripts behave differently based on hardware detected (e.g., specific Gamescope flags for Intel vs. AMD).
* **Persistence**: Stores system-wide defaults and centralized log tags, ensuring the system remains bootable even without user configs.

### 2. Systemd User Units (The Orchestrator)
We use `systemd --user` to manage sessions, replacing legacy scripts with robust unit logic.
* **The Conflict Logic**: Starting Gaming Mode (`steamos-gamemode@.service`) automatically stops Desktop Mode (`steamos-desktop@.service`) via the `Conflicts=` directive.
* **DRI/GPU Cleanup**: Both services use `fuser -k /dev/dri/card*` to force-release the GPU lease, preventing "resource busy" errors during transitions.
* **Wayland Sanitation**: The Desktop service aggressively cleans stale sockets (`rm -f /run/user/UID/wayland-0*`) to ensure KDE Plasma starts fresh.

### 3. FHS-Compliant Pathing (The "Shim" Layer)
We follow the **Filesystem Hierarchy Standard** to mimic SteamOS structure using a sophisticated symlink system. This "deceives" the Steam UI into thinking it's on a Steam Deck while keeping `/usr/bin/` clean from proprietary clutter.

---

## 📂 File System Hierarchy & Logic

### 📂 Core System Files
| Path | Type | Purpose |
| :--- | :--- | :--- |
| `/etc/default/steamos-diy` | **Global Config** | Master settings, hardware flags, and log tags. |
| `/etc/sudoers.d/steamos-diy` | **Security** | Restricted passwordless access for hardware helpers. |
| `/etc/systemd/user/steamos-gamemode@.service` | **User Unit** | Primary Gaming Mode (Gamescope/Steam) orchestrator. |
| `/etc/systemd/system/steamos-desktop@.service` | **System Unit** | Dedicated KDE Plasma Wayland session service. |
| `/etc/systemd/system/steamos-exit-splash.service` | **System Unit** | Manages visual feedback during shutdown/reboot. |
| `/etc/systemd/system/getty@tty1.service.d/` | **Override** | Enforces TTY1 Autologin for DM-Less boot. |
| `/var/log/steamos-diy.log` | **Global Log** | Centralized diagnostic file for all session components. |

### 🔗 Main Application Symlinks
These links map official SteamOS commands to our agnostic logic in `/usr/local/bin/`.

| Binary Path (Steam Expects) | Target (Our Agnostic Logic) | Purpose |
| :--- | :--- | :--- |
| `/usr/bin/steamos-session-launch` | `/usr/local/bin/steamos-session-launch` | Launches Gamescope with dynamic hardware detection. |
| `/usr/bin/steamos-session-select` | `/usr/local/bin/steamos-session-select` | Handles the "Detach & Switch" logic between modes. |
| `/usr/bin/steamos-update` | `/usr/local/bin/steamos-helpers/steamos-update` | Redirects Steam updates to standard `pacman/yay`. |
| `/usr/bin/steamos-set-timezone` | `/usr/local/bin/steamos-helpers/steamos-set-timezone` | Maps Steam UI timezone changes to `timedatectl`. |
| `/usr/bin/sdy` | `/usr/local/bin/sdy` | Universal Game Wrapper for per-game optimizations. |

### 🛡️ Privileged Polkit Helpers (`/usr/bin/steamos-polkit-helpers/`)
Essential for Steam Deck UI feature parity:
* `jupiter-biosupdate` ➔ `/usr/local/bin/steamos-helpers/jupiter-biosupdate` (Agnostic BIOS wrapper).
* `steamos-select-branch` ➔ `/usr/local/bin/steamos-helpers/steamos-select-branch` (Updates channel selector).
* `jupiter-dock-updater` ➔ `/usr/bin/true` (Bypasses official dock firmware checks).

---

## 🛠️ The Core Logic Components

### 🔄 The Session Selector (`steamos-session-select`)
The system's "Gearbox". Handles transitions between TTY1 sessions.
* **Detach Logic**: Uses `systemd-run --user --detached` to ensure the transition survives the termination of the calling session (e.g., exiting Steam).

### 🚀 The Universal Game Wrapper (`sdy`)
An intelligent proxy for Steam games.
* **Dynamic Configs**: Auto-generates per-game configs in `~/.config/steamos-diy/games/`.
* **Diagnostic Markers**: Injects `SDY_REATTIVO_START` into Steam logs for precise error extraction.

---

## 🔄 The Agnostic Boot Flow

1. **BIOS/UEFI** ➔ **GRUB/Dracut/Mkinitcpio** (Early KMS loads GPU drivers).
2. **TTY1 Autologin** ➔ `agetty` logs in the user without a Display Manager.
3. **User Profile Trigger** ➔ Detects TTY1 and starts the Systemd User Unit.
4. **Hardware Detection** ➔ `steamos-session-launch` queries DRM for native resolution.
5. **Gamescope Launch** ➔ Steam starts with optimized hardware parameters.

---

## 🛡️ Safety & Reversibility
* **Minimal Sudoers**: Restricted, passwordless access to specific hardware helpers only.
* **The Uninstaller**: Restores your Arch system to its "vanilla" state by removing the overlay and all symlinks in `/usr/bin/`.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)