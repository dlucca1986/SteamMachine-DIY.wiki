[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![Code Style: PEP8](https://img.shields.io/badge/Code%20Style-PEP8-brightgreen.svg)](https://www.python.org/dev/peps/pep-0008/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)
[![Launcher](https://img.shields.io/badge/Launcher-Session%20Supervisor-blue.svg)](#)

This page provides a detailed technical breakdown of the system supervisor. The `steamos-session-launch` is the intelligent heart of the project, operating as a **Python-driven Session Manager** that ensures seamless transitions in a **Zero-DM** environment directly from the systemd service.

---

## 🏗️ Deep Technical Architecture

### 1. SSoT Master Initialization
The launcher relies on the **Single Source of Truth** (`/etc/default/steamos_diy.conf`). Upon startup, it injects system-wide variables directly into the environment:
* **Path Derivation**: Defines the location of the next session state, user YAML configs, and binary handlers (Steam, Gamescope, Plasma).
* **Environmental Integrity**: The supervisor validates the SSoT before execution; if the config is missing, it halts to prevent undefined system states.

### 2. Dynamic Gamescope Mapping (DGM)
The Python-based engine replaces fragile shell parsers with a structured **YAML Manifesto** reader.

#### **The Transformation Logic**
The script reads the configuration defined in the SSoT (usually `~/.config/steamos_diy/config.yaml`) and builds the execution string:
* **Flag Injection**: It parses the `flags` list from the YAML file and appends them to the `gamescope` command.
* **Environment Overrides**: Custom variables defined in `env_vars` are injected into the session's environment (e.g., MangoHud or resolution overrides).
* **Safe Execution**: Uses the `subprocess` module with argument arrays, eliminating shell injection risks.

### 3. Atomic State Management
To prevent filesystem corruption during power loss, the supervisor uses **Atomic Writes**:
* **Hardware Sync**: The supervisor writes the target state to a temporary file, flushes it to the hardware buffer using `os.fsync()`, and then performs an atomic `replace()`.
* **State Persistence**: The target for the next boot is always read from `/var/lib/steamos_diy/next_session`.

---

## 🔄 Session Lifecycle & Transitions

### **1. Gaming Mode (Steam) ➔ Desktop**
* **Trigger**: When "Switch to Desktop" is selected, `session_select.py` performs an atomic update to the state file and sends a `-shutdown` signal to the Steam client.
* **Handover**: The supervisor detects the clean exit, identifies the new `desktop` intent, and launches the Wayland compositor.

### **2. Desktop Mode (Plasma) ➔ Steam**
* **The Logout Flow**: A standard logout from Plasma triggers a DBus shutdown signal (`org.kde.Shutdown`).
* **Automatic Return**: Once the process terminates, the supervisor loop checks the state file. If the intent is `steam`, it returns to Gaming Mode.

### **3. "Sticky" Sessions (Persistence)**
* **Persistence Logic**: If the system is rebooted while in Desktop mode, the state file remains set to `desktop`.
* **Result**: Upon the next power cycle, the launcher reads the last saved state and returns you to the Desktop.

---

## 🎮 Steam Mode Arguments
The launcher executes Steam using specific flags to ensure the full "Deck Experience". In `session_launch.py`, the command is constructed as follows:

`steam_cmd = [os.getenv("bin_steam", "steam"), "-gamepadui", "-steamos3"]`

#### Why these flags?
* **`-gamepadui`**: Forces Steam to start with the modern Deck interface (New Big Picture) instead of the classic desktop client.
* **`-steamos3`**: This is the "magic" flag. It enables SteamOS-specific features within the UI, such as:
    * System update channels (Beta/Preview/Stable).
    * Enhanced power management settings.
    * Correct mapping of the "Steam" and "Quick Access" buttons.
    * Proper display of Deck-verified badges.

> **Note:** These flags work in tandem with the **Shim Layer** (symlinks). While the flags enable the UI options, our shims ensure that when you click "Check for Updates", the system actually talks to our DIY logic instead of failing.

---

## 🛡️ Watchdog & Crash Recovery (The 5-Second Rule)
The supervisor acts as a fail-safe manager to prevent infinite boot-loops.

* **Validation Window**: Every session must persist for at least **5 seconds** (configurable via `VALIDATION_TIMEOUT`) to be considered "Stable".
* **Emergency Recovery**:
    * If a session crashes under the timeout, the supervisor flags a `CRASH_DETECTION`.
    * It automatically forces the next session to **Desktop Mode** as a safe-mode fallback.

---

## 📊 Logging & Diagnostics
The system utilizes a hierarchical logging system controlled by `LOG_LEVEL`.

| Tag | Source | Purpose |
| :--- | :--- | :--- |
| `[CORE]` | `session_launch.py` | Handles loop management, atomic writes, and crash recovery. |
| `[STEAM]` | `session_launch.py` | Logs Gamescope arguments and Steam client events. |
| `[SYSTEM]` | `session_select.py` | Records session switch requests (signals to Steam/Plasma). |

### 🛠️ Need Help?
Check the journal for logs: `journalctl -u steamos_diy.service -f`

* 🆘 **[Troubleshooting Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Troubleshooting)**
---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)