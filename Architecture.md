# 🏗️ Architecture & Logic

This document provides full transparency on how the **SteamOS Switcher** works, why we use symbolic links, and the purpose of every directory used.

---

## 📁 File System Hierarchy & Symbolic Links

To ensure Steam's advanced features work on Arch Linux, we must mimic the SteamOS directory structure. We use **Symbolic Links** (symlinks) to redirect Steam's hardcoded calls to our custom scripts without cluttering your system.

| Path | Type | Purpose |
| :--- | :--- | :--- |
| `/usr/local/bin/os-session-select` | Script | The main orchestrator of the switch. |
| `/usr/local/bin/set-sddm-session` | Script | Updates SDDM `state.conf` to change the default boot session. |
| `/usr/local/bin/gamescope-session` | Script | Launches the Gamescope compositor with Steam Big Picture. |
| `/usr/bin/os-session-select` | **Symlink** | Redirects to `/usr/local/bin/os-session-select`. |
| `/usr/bin/set-sddm-session` | **Symlink** | Redirects to `/usr/local/bin/set-sddm-session`. |
| `/usr/share/wayland-sessions/steam.desktop` | File | The entry that appears in the SDDM session menu. |
| `/etc/sudoers.d/steamos-switcher` | Config | Security rule for passwordless switching. |

### 📂 The `steamos-polkit-helpers` Folder
Path: `/usr/bin/steamos-polkit-helpers/`

Steam looks into this specific directory to execute privileged actions. We populate this folder with scripts that "bridge" Steam's requests to your Arch Linux system:
* **Purpose:** It acts as a compatibility layer.
* **Contents:** Scripts like `steamos-update`, `jupiter-biosupdate`, and `steamos-set-timezone`.
* **Benefit:** This prevents "Permission Denied" errors within the Steam Deck UI.

---

## 🔗 Why we use Symbolic Links?

You might wonder why we don't just put everything in `/usr/bin/`. There are three key reasons:

1. **System Cleanliness:** By keeping the actual scripts in `/usr/local/bin/`, we follow Linux standards that separate user-installed scripts from system-managed binaries.
2. **Steam Compatibility:** Steam is hardcoded to look for commands in `/usr/bin/steamos-session-select`. The symlink allows Steam to find what it needs while the actual logic stays safely in your "local" folder.
3. **Easy Maintenance:** If you update the main script, all symlinks are automatically updated.

---

## 📜 Script Breakdown (The "Fake" Scripts)

To unlock the full SteamOS experience, we use "Shim" or "Dummy" scripts:

* **`jupiter-biosupdate`**: Steam checks for this to confirm it's running on Valve-certified environment. We provide a dummy version to unlock hardware-specific menu settings.
* **`steamos-update`**: Instead of a broken link, this script can be pointed to `pacman` or simply tell Steam "System is up to date" to keep the UI clean.
* **`steamos-select-branch`**: This allows the UI to show the "Beta/Stable" channel options without crashing.

---

## ⚙️ The Switching Mechanism (Step-by-Step)

1. **Trigger:** You click "Switch to Desktop" inside Steam.
2. **Redirection:** Steam calls `/usr/bin/steamos-session-select`.
3. **Symlink:** The system redirects that call to our script in `/usr/local/bin/os-session-select`.
4. **Execution:** The script updates SDDM state and restarts the display manager.
5. **Result:** You land back in KDE Plasma.

---

## 🛡️ Security & Integrity

* **Human Readable:** Every file is a Bash script. No compiled binaries.
* **Audit Ready:** You can inspect any script with `cat`.
* **Minimal Sudo:** Only the bare minimum commands (restarting SDDM and writing its state) are authorized in `sudoers.d`.

---

[⬅️ Back to Home](https://github.com/dlucca1986/SteamOS-Like-Session-Switcher-for-Linux-Desktop/wiki)