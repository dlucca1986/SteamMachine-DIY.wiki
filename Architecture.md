# 🏗️ Architecture & Logic

This document provides full transparency on how the **SteamOS Switcher** works, why we use symbolic links, and the purpose of every directory used.

---

## 📁 File System Hierarchy & Symbolic Links

To ensure Steam's advanced features work on Arch Linux, we must mimic the SteamOS directory structure. We use **Symbolic Links** (symlinks) to redirect Steam's hardcoded calls to our custom scripts in `/usr/local/bin` without cluttering your system binaries.

| Path | Type | Purpose |
| :--- | :--- | :--- |
| `/usr/local/bin/` | **Directory** | **Master Source**: Contains all original scripts and logic. |
| `/usr/bin/os-session-select` | **Symlink** | Redirects to `/usr/local/bin/os-session-select` (Global execution). |
| `/usr/bin/steamos-update` | **Symlink** | Redirects to `/usr/local/bin/steamos-update`. |
| `/usr/bin/jupiter-biosupdate` | **Symlink** | Redirects to `/usr/local/bin/jupiter-biosupdate`. |
| `/usr/bin/steamos-select-branch` | **Symlink** | Redirects to `/usr/local/bin/steamos-select-branch`. |
| `/usr/bin/steamos-polkit-helpers/` | **Directory** | Compatibility folder for Steam's privileged UI actions. |
| `/usr/share/wayland-sessions/steam.desktop` | File | Enables the "SteamOS" entry in the SDDM login screen. |
| `/usr/share/steamos-switcher/` | **Directory** | System backup for the `GameMode.desktop` shortcut. |
| `/etc/sudoers.d/steamos-switcher` | Config | Security rule for passwordless session switching. |
| `/etc/sddm.conf.d/steamos-switcher.conf` | Config | Dynamic State: Stores the last selected session for autologin. |



---


## 📜 Detailed Script & Component Breakdown:

## 1️⃣ os-session-select (The Orchestrator):

- What it does: It acts as the "switcher's brain". It detects if you are currently in a Plasma session or a Gamescope session and prepares the transition to the other one.

- Why: Steam needs a single command to call when the user clicks "Switch to Desktop". This script handles the entire logic of choosing the right destination.

## 2️⃣ set-sddm-session (The State Manager):

- What it does: It writes the target session (e.g., steam.desktop or plasma.desktop) into /etc/sddm.conf.d/steamos-switcher.conf.

- Why: Without this, SDDM wouldn't know which session to launch after a restart. This script ensures that the "Automatic Login" always lands on the mode you just selected.

## 3️⃣ gamescope-session (The Launcher):

- What it does: It starts the Gamescope compositor with specific parameters (resolution, refresh rate) and then launches Steam in SteamOs mode.

- Why: This is what provides the actual "Console Experience". It creates the optimized environment where Steam runs exactly like it does on a Steam Deck.

## 4️⃣ steamos-update (The Updater Shim):

- What it does: A script that intercepts Steam's request to check for system updates.

- Why: On a standard Arch Linux system, Steam's built-in update button would fail or throw errors. This script "satisfies" the UI, preventing crashes and keeping the interface clean.

## 5️⃣ jupiter-biosupdate (The Hardware Spoofer):

- What it does: A dummy script that returns a "success" signal when called.

- Why: Steam checks for this specific Valve binary to enable hardware-related menus (like TDP control or display settings). Having this script unlocks features in the UI that are otherwise hidden.

## 6️⃣ steamos-select-branch (The Channel Shim):

- What it does: Simulates the ability to switch between "Stable", "Beta", software branches.

- Why: Prevents the Steam UI from hanging when the user enters the "System" settings menu.

## 7️⃣ steamos-polkit-helpers (The Bridge):

- What it does: A collection of small scripts located in /usr/bin/.

- Why: Steam is hardcoded to look for "helpers" in this specific path to perform actions like rebooting or changing timezones. We provide these wrappers so Steam can communicate correctly with your Arch Linux base.



---

### 📂 The `steamos-polkit-helpers` Folder
Path: `/usr/bin/steamos-polkit-helpers/`

Steam looks into this specific directory to execute privileged actions within the Gaming Mode UI. We populate this folder with scripts that "bridge" Steam's requests to your Arch Linux system:
* **Purpose:** It acts as a compatibility layer (Shim).

---

## 🔗 Why we use Symbolic Links?

We follow the Linux standard of keeping user-installed scripts separated from core system binaries:

1. **System Cleanliness:** The actual logic stays in `/usr/local/bin/`.
2. **Steam Compatibility:** Since Steam is hardcoded to look for commands in `/usr/bin/`, the symlinks "point" Steam to our scripts without moving them.
3. **Seamless Updates:** Updating the master script in `/usr/local/bin/` instantly updates the behavior across the entire system.

---

## 📜 Script Breakdown (Compatibility Shims)

To unlock the full "Console" experience, we use these scripts to satisfy Steam's hardware checks:

* **`jupiter-biosupdate`**: Steam checks for this to verify it's running on a Valve-like environment. Our dummy version unlocks specific UI settings.
* **`steamos-update`**: Prevents errors when Steam checks for system updates, allowing the UI to remain functional.
* **`steamos-select-branch`**: Allows the user to see the update channel options (Stable/Beta) without the interface crashing.

---

## ⚙️ The Switching Mechanism (Step-by-Step)

1. **Trigger:** You click the "GameMode" icon on your Desktop or "Switch to Desktop" in Steam.
2. **Logic:** `os-session-select` identifies the target environment.
3. **Persistence:** `set-sddm-session` modifies `/etc/sddm.conf.d/steamos-switcher.conf` to make the change permanent across reboots.
4. **Execution:** The script restarts SDDM via `systemctl`.
5. **Auto-Login:** SDDM reloads, reads the new state, and launches the chosen session (Plasma or Steam) immediately.

---

## 🛡️ Security & Integrity

* **Maximum Transparency:** Every file is a human-readable Bash script. No hidden binaries.
* **Safe Permissions:** The installer correctly sets `+x` (executable) only where necessary.
* **Localized Sudo:** The `sudoers` rule is limited to the specific paths required for the switch, maintaining your system's overall security.

---

[⬅️ Back to Home](https://github.com/dlucca1986/SteamOS-Like-Session-Switcher-for-Linux-Desktop/wiki)