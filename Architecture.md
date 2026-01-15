# 🏗️ Architecture & Logic

This document provides full transparency on how the **SteamOS Switcher** works, where files are located, and how the session logic is handled.

---

## 📁 File System Hierarchy

The installer places scripts and configurations in standard Linux directories to ensure compatibility and security.

| Path | Purpose | Description |
| :--- | :--- | :--- |
| `/usr/local/bin/` | **Core Scripts** | Contains the main logic: `os-session-select`, `set-sddm-session`, `gamescope-session`, `jupiter-biosupdate`,`steamos-select-branch`,`steamos-session-select`,`steamos-update` |
| `/usr/share/wayland-sessions/` | **Session Entry** | Adds "SteamOS" as a selectable session in your Login Screen (SDDM). |
| `/etc/sudoers.d/` | **Permissions** | The `steamos-switcher` file that allows passwordless session hopping. |

---

## ⚙️ How the Logic Works

The switcher operates on a **"State-Swap"** logic. Instead of just launching an app, it reconfigures the Display Manager (SDDM) to remember your last choice.

### 🔄 The Switching Cycle:

1. **Initiation:** When you click "Gaming Mode", the script `os-session-select` is triggered.
2. **Preference Write:** The script uses `set-sddm-session` to tell SDDM: *"The next time you start, boot into the Steam Gamescope session."*
3. **Service Restart:** The script triggers `systemctl restart sddm`. This kills the current Desktop session and immediately starts the new one.
4. **Seamless Boot:** Since the preference was saved, you bypass the login screen and land directly into Steam's Big Picture mode.

---

## 📜 Script Breakdown

### 1️⃣ `os-session-select`
The main orchestrator. It detects your current environment and determines if you are trying to enter or exit Gaming Mode.

### 2️⃣ `set-sddm-session`
A specialized tool that modifies the SDDM configuration file (usually found in `/var/lib/sddm/state.conf`). It ensures that the change is persistent.

### 3️⃣ `steam-gamescope-session`
The wrapper that launches Steam. It doesn't just open Steam; it starts **Gamescope** (the micro-compositor) first, providing the authentic SteamOS console experience with proper scaling and performance.

---

## 🛡️ Security & Permissions

We believe in the **Principle of Least Privilege**:

* **Root Access:** `sudo` is only required for modifying SDDM state and restarting the service.
* **Sudoers Rule:** The provided sudoers rule is **restricted** to specific file paths. It does not grant general root access to your user.
* **No Binary Blobs:** All components are plain-text Bash scripts. You can inspect every single line of code before running it.

---

## 🛠️ Uninstallation Logic
We don't leave "trash" behind. The project is designed so that deleting the scripts and the sudoers rule completely reverts your system to its original state.

---

[⬅️ Back to Home](Home)