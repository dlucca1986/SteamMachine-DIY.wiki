### 🏗️ Architecture & Logic

This document provides full transparency on how **SteamMachine-DIY** works, our use of symbolic links, and the tactical purpose of each system component.

---

## 📁 File System Hierarchy & Logic

To ensure Steam's advanced features work seamlessly, we mimic the SteamOS structure using a clean separation between system binaries and custom logic.

| Path | Type | Purpose |
| :--- | :--- | :--- |
| `/usr/local/bin/` | **Directory** | **Master Source**: Core logic (`os-session-select`, `set-sddm-session`, `steamos-session-launch`, `steamos-session-select`). |
| `~/.config/steamos-diy/` | **Directory** | **User Space**: Stores user preferences (`config`) and session logs. |
| `/usr/local/bin/steamos-helpers/` | **Directory** | **Compatibility Shims**: Scripts to unlock Steam UI features (`jupiter-biosupdate`, `steamos-update`, `steamos-select-branch`, `steamos-session-select`, `steamos-set-timezone`). |
| `/usr/bin/steamos-polkit-helpers/` | **Symlink** | **Steam Bridge**: Points to our helpers to satisfy Steam's hardcoded privileged calls. |
| `/usr/share/steamos-switcher/` | **Directory** | **Data Store**: Contains templates like `GameMode.desktop`. |
| `/usr/share/wayland-sessions/steamos-switcher.desktop` | **File** | **Session Entry**: Enables the "SteamOS Switcher" entry in the SDDM login menu. |
| `/etc/sudoers.d/steamos-switcher` | **Config** | **Security**: Grants NOPASSWD access for seamless, passwordless switching. |
| `/etc/pacman.d/hooks/gamescope-capabilities.hook` | **Hook** | **Persistence**: Restores performance capabilities after every `gamescope` update. |
| `/var/lib/sddm/state.conf` | **Config** | **State Persistence**: Ensures SDDM remembers the correct session after a switch. |
| `/etc/sddm.conf.d/10-wayland.conf` | **Config** | **Display Server**: Forces SDDM to run on Wayland to prevent X11 socket conflicts. |
| `/etc/sddm.conf.d/zz-steamos-autologin.conf` | **Config** | **Dynamic Autologin**: Managed override to enable/disable passwordless boot. |

---

## 📜 Detailed Component Breakdown

### 📂 User Configuration: `~/.config/steamos-diy/`
- `config`: The main configuration file. Users can define `TARGET_WIDTH`, `REFRESH_RATE`, `ENABLE_HDR`, and inject `CUSTOM_ARGS`.
- `config.broken`: Created automatically by the Watchdog if a session crashes, preserving faulty settings for troubleshooting.
- **Logs**: Real-time diagnostics are written to `/tmp/steamos-diy.log`.

---

### 📂 Core Binaries: `/usr/local/bin/`

#### 1️⃣ os-session-select
- **What it does**: The primary logic gate. It handles the graceful termination of Steam to ensure **Cloud Sync** completion before switching sessions.
- **Why**: Steam requires a reliable way to save progress before the session ends. This script orchestrates the cleanup phase.

#### 2️⃣ set-sddm-session
- **What it does**: A privileged helper that writes the target session into the SDDM autologin configuration.
- **Why**: Writing to `/etc/` requires root privileges. This script allows a "passwordless" transition via dedicated sudoers rules.

#### 3️⃣ steamos-session-launch
- **What it does**: The entry point for Gaming Mode. It performs a hardware check against the DRM kernel and starts the **Watchdog**.
- **Watchdog**: Monitors the session for **5 seconds**. If Gamescope crashes, it triggers an **Emergency Naked Recovery** (native resolution) to prevent user lockout.

#### 4️⃣ steamos-session-select
- **What it does**: A compatibility wrapper that redirects Steam's internal "Switch to Desktop" request to our central `os-session-select` logic.
- **Why**: Steam hardcodes this specific name. By intercepting it, we ensure a clean exit.

---

### 📂 Compatibility Shims: `/usr/local/bin/steamos-helpers/`
*Mirrored to `/usr/bin/steamos-polkit-helpers/` to satisfy hardcoded Steam paths.*

- **jupiter-biosupdate & steamos-update**: Intercept firmware/update checks and return a "Success" signal to prevent UI hangs.
- **steamos-select-branch**: Simulates SteamOS update channels to unlock the "System" settings menu.
- **steamos-set-timezone**: Bridges timezone requests to ensure the UI clock stays accurate.
- **steamos-session-select**: A crucial shim that Steam calls specifically to trigger the "Switch to Desktop" action. It acts as the bridge between the Steam UI and our backend transition logic.

---

## ⚙️ The Switching Mechanism (Step-by-Step)

1. **Trigger**: User clicks "Return to Gaming Mode" (Desktop) or "Switch to Desktop" (Steam).
2. **Persistence**: `set-sddm-session` updates the autologin config for the next boot.
3. **Execution**: The script restarts SDDM via a detached `systemd-run` unit. 
4. **Auto-Login**: SDDM reloads, identifies the new target, and launches the session immediately.

---

## 🛡️ Security & Integrity
* **Maximum Transparency**: Every component is a human-readable Bash script.
* **Granular Sudo**: Access is strictly limited to the session-switching binaries via `/etc/sudoers.d/`.
* **Persistence**: The **Pacman Hook** ensures that system updates don't break advanced features like HDR or VRR.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)