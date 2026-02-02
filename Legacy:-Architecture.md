# 🏗️ Architecture & Logic

> [!IMPORTANT]
> ### 🚀 Using Version 3.1.0 or newer?
> You are in the right place! This page covers the new **Systemd-native architecture**, Zero-DM boot, and the hardware-agnostic logic.
> 
> 👉 **[Agnostic: Architecture](Agnostic-Architecture)**
> *(Currently viewing the most up-to-date documentation)*

---

> [!CAUTION]
> ### 🏛️ LEGACY DOCUMENTATION
> This page refers to **Version 3.0.0 and below** (Manual scripts/SDDM).
> If you are using the old version, please refer to the **[Legacy Launcher](Legacy-Launcher)** page.


This document provides full transparency on how **SteamMachine-DIY** operates, our strategic use of symbolic links, and the tactical purpose of each system component.

---

## 📁 File System Hierarchy & Logic

To ensure Steam's advanced features work seamlessly, we mimic the SteamOS structure while maintaining a clean separation between core system binaries and custom user logic.

| Path | Type | Purpose |
| :--- | :--- | :--- |
| `/usr/local/bin/` | **Directory** | **Master Source**: Core logic (`os-session-select`, `set-sddm-session`, `steamos-session-launch`). |
| `/usr/local/bin/steamos-helpers/` | **Directory** | **Compatibility Shims**: Scripts to unlock Steam UI features (Updates, Timezone, Branching). |
| `/usr/bin/steamos-polkit-helpers/` | **Symlink** | **Steam Bridge**: Points to our helpers to satisfy Steam's hardcoded privileged calls. |
| `/usr/bin/steamos-session-select` | **Symlink** | **Main Hook**: Redirects Steam's internal "Switch to Desktop" command to our logic. |
| `~/.config/steamos-diy/` | **Directory** | **User Space**: Stores hardware preferences (`config`) and reference guide (`config.example`). |
| `/var/log/steamos-diy.log` | **File** | **Global Log**: Centralized session and error tracking (World-writable 666). |
| `/usr/share/wayland-sessions/` | **Entry** | **Session Entry**: Enables the "SteamOS Switcher" in the SDDM login menu. |
| `/etc/sudoers.d/steamos-switcher` | **Config** | **Security**: Grants `NOPASSWD` access for seamless, passwordless switching. |
| `/etc/sddm.conf.d/10-wayland.conf` | **Config** | **Display Server**: Forces SDDM to Wayland to prevent X11 socket conflicts. |
| `/etc/sddm.conf.d/zz-steamos-autologin.conf` | **Config** | **Dynamic Autologin**: Managed override to enable/disable passwordless boot. |

---

## 📜 Detailed Component Breakdown

### 📂 Core Binaries: `/usr/local/bin/`

#### 1️⃣ `os-session-select`
The primary logic gate. It handles the graceful termination of Steam to ensure **Cloud Sync** completion before switching sessions. Steam requires a reliable way to save progress; this script orchestrates the cleanup phase before triggering the handover.

#### 2️⃣ `set-sddm-session`
A privileged helper that writes the target session into the SDDM autologin configuration. Since writing to `/etc/` requires root privileges, this script allows a "passwordless" transition via dedicated sudoers rules.

#### 3️⃣ `steamos-session-launch`
The entry point for Gaming Mode. It performs a hardware check against the DRM kernel and starts the **Watchdog**. If Gamescope crashes within the first **2 seconds**, it triggers an **Emergency Recovery** (failsafe resolution) to prevent user lockout.

---

### 📂 Compatibility Shims: `steamos-helpers/`
*Mirrored to `/usr/bin/steamos-polkit-helpers/` to satisfy hardcoded SteamOS paths.*

* **`jupiter-biosupdate` & `steamos-update`**: Intercept firmware/update checks and return a "Success" signal to prevent UI hangs.
* **`steamos-select-branch`**: Simulates SteamOS update channels to unlock the "System" settings menu.
* **`steamos-set-timezone`**: Bridges timezone requests to ensure the UI clock stays accurate.

---


## 🔗 Session Management:
*Located in `/usr/bin/` to handle UI-to-System transitions.*

* **`steamos-session-select`**: The crucial bridge Steam calls to trigger the "Switch to Desktop" action. It connects the Steam UI to our backend transition logic.

---

## ⚙️ The Switching Mechanism (Step-by-Step)

1.  **Trigger**: User clicks "Return to Gaming Mode" (Desktop) or "Switch to Desktop" (Steam UI).
2.  **Persistence**: `set-sddm-session` updates the SDDM autologin configuration for the next boot.
3.  **Execution**: The script restarts SDDM via a detached `systemd-run` unit to avoid graphical deadlocks.
4.  **Auto-Login**: SDDM reloads, identifies the new target session, and launches it immediately without user intervention.

---

## 🛡️ Security & Integrity

* **Maximum Transparency**: Every component is a human-readable Bash script.
* **Granular Sudo**: Access is strictly limited to session-switching binaries via `/etc/sudoers.d/`.
* **Persistence**: The installer sets up **Capabilities** on the Gamescope binary (via `setcap`) to ensure performance features like HDR or VRR work without root.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)