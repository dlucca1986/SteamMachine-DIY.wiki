### 🏗️ Architecture & Logic

This document provides full transparency on how the **SteamMachine-DIY** works, our use of symbolic links, and the tactical purpose of each system component.


---


## 📁 File System Hierarchy & Logic

To ensure Steam's advanced features work seamlessly, we mimic the SteamOS structure using a clean separation between system binaries and custom logic.

| Path | Type | Purpose |
| :--- | :--- | :--- |
| `/usr/local/bin/` | **Directory** | **Master Source**: Core logic (`os-session-select`, `set-sddm-session`, `steamos-session-launch`, `steamos-session-select`). |
| `~/.config/steamos-diy/` | **Directory** | **User Space**: Stores user preferences, the parameters guide for steamos-session-launch. |
| `/usr/local/bin/steamos-helpers/` | **Directory** | **Compatibility Shims**: Original scripts to unlock Steam UI features (`jupiter-biosupdate`, `steamos-update`, etc.). |
| `/usr/bin/steamos-polkit-helpers/` | **Symlink** | **Steam Bridge**: Points to our helpers to satisfy Steam's hardcoded privileged calls. |
| `/usr/share/steamos-switcher/GameMode.desktop` | File | **Template**: Source shortcut for the "Return to Gaming Mode" desktop icon. |
| `/usr/share/wayland-sessions/steamos-switcher.desktop` | File | **Session Entry**: Enables the "SteamOS Switcher" entry in the SDDM login menu. |
| `/etc/sudoers.d/steamos-switcher` | Config | **Security**: Grants NOPASSWD access for seamless, passwordless switching. |
| `//var/lib/sddm/state.conf` | Config | **State Persistence**: Syncs the SDDM interface with the chosen session. |
| `/etc/sddm.conf.d/10-wayland.conf` | Config | **Compatibility**: Display Server: Forces SDDM to run on Wayland to prevent X11 socket conflicts with Gamescope. |
| `/etc/sddm.conf.d/zz-steamos-autologin.conf` | Config | **Dynamic Autologin**: Managed override to enable/disable passwordless boot. |



---


## 📜 Detailed Component Breakdown

### 📂 User Configuration: `~/.config/steamos-diy/` : 
This directory is created in the user's home folder to allow non-privileged customization.

- `config`: The main configuration file. Users can define `TARGET_WIDTH`, `REFRESH_RATE`, `ENABLE_HDR`, and inject `CUSTOM_ARGS`.

- `README_PARAMETERS.txt`: A built-in reference guide that explains every available toggle and safe value.

- `config.broken`: Created automatically by the Watchdog if a session crashes, preserving the faulty settings for troubleshooting.


---


### 📂 Core Binaries: `/usr/local/bin/` :
This is the core repository for the project's logic. These binaries are globally accessible and managed with root permissions to ensure system-wide stability.


## 1️⃣ os-session-select
- **What it does**: The primary logic gate. It determines the target environment and handles the graceful termination of Steam to ensure **Cloud Sync** completion before logout.
- **Why**: Steam requires a reliable entry point to call the "Switch to Desktop" command. This script orchestrates the entire preparation phase.

## 2️⃣ set-sddm-session
- **What it does**: A privileged helper that writes the target session into the SDDM autologin configuration. It triggers a detached restart of the Display Manager.
- **Why**: Writing to `/etc/` and restarting services requires root privileges. This script allows a "passwordless" transition via dedicated sudoers rules.

## 3️⃣ steamos-session-launch
- **What it does**: The primary entry point for the Gaming Mode. It performs a 3-step initialization:

  - **Scrubbing**: Cleans user arguments to prevent session-breaking flags.

  - **Hardware Check**: Queries the DRM kernel to ensure resolution doesn't exceed monitor limits.

  - **Watchdog**: Monitors the session for 5 seconds. If Gamescope crashes, it renames the config and triggers a Naked Recovery using native hardware negotiation.

- **Why**: It creates the "Micro-Compositor" environment required for the handheld-optimized Steam UI and to ensure the user is never locked out of their system due to a display configuration error.

## 4️⃣ steamos-session-select
- **What it does**: A compatibility wrapper that redirects Steam's internal "Switch to Desktop" request to the central session manager.
- **Why**: Steam hardcodes this specific script name to exit Gaming Mode. By forwarding the call to `os-session-select "plasma"`, we ensure the autologin is removed and Cloud Sync is completed using our centralized logic.

---


### 📂 Compatibility Shims: `/usr/local/bin/steamos-helpers/`
*These shims are mirrored to `/usr/bin/steamos-polkit-helpers/` to satisfy hardcoded paths.*

## 5️⃣ jupiter-biosupdate & steamos-update
- **What they do**: Intercept Steam's calls for firmware or system updates and return a "Success" signal.
- **Why**: Prevents the UI from hanging or crashing on standard Arch Linux when Steam attempts to query Valve-specific update servers.

## 6️⃣ steamos-select-branch
- **What it does**: Simulates SteamOS update channels (Stable, Beta, Main).
- **Why**: Unlocks the "System" settings menu, allowing for a smooth navigation experience without interface freezes.

## 7️⃣ steamos-set-timezone & steamos-select-session
- **What they do**: Bridge timezone requests and redirect legacy session calls to our modern `os-session-select` logic.
- **Why**: Provides the final layer of UI integration, making the "Console Mode" fully functional.


---


## ⚙️ The Switching Mechanism (Step-by-Step)

1. **Trigger**: You click "Return to Gaming Mode" (Desktop) or "Switch to Desktop" (Steam).
2. **Logic**: `os-session-select` identifies the target and ensures data (Cloud Sync) is safe.
3. **Persistence**: `set-sddm-session` updates `/etc/sddm.conf.d/zz-steamos-autologin.conf` to set the next boot target.
4. **Execution**: The script restarts SDDM via a detached `systemd-run` unit to ensure the process survives the session close.

- **Technical Note**: We use `systemd-run --scope` to detach the restart command from the current session. This ensures the command survives the session termination.
5. **Auto-Login**: SDDM reloads, reads the new state, and launches the chosen session immediately.


---


## 🛡️ Security & Integrity:

* **Maximum Transparency**: Every file is a human-readable Bash script. No hidden binaries.
* **Safe Permissions**: The installer sets executable bits only on necessary scripts.
* **Localized Sudo**: Sudoers rules are strictly limited to the specific paths required for the switch, maintaining system-wide security.
* **Separation of Concerns**: System logic stays in /usr/, while user preferences stay in $HOME

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)