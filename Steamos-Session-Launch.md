[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![Code Style: PEP8](https://img.shields.io/badge/Code%20Style-PEP8-brightgreen.svg)](https://www.python.org/dev/peps/pep-0008/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)
[![Launcher](https://img.shields.io/badge/Launcher-Session%20Supervisor-blue.svg)](#)

This page provides a detailed technical breakdown of the system supervisor. The `steamos-session-launch` is the intelligent heart of the project, operating as a **Python-driven Session Manager** that ensures seamless transitions in a **Zero-DM** environment directly from the systemd service.

---

## 🏗️ Deep Technical Architecture

### 1. SSoT Master Initialization
The launcher relies on the **Single Source of Truth** (`/etc/default/steamos_diy.conf`). Upon startup, the `load_ssot()` function injects system-wide variables directly into the environment:
* **Path Derivation**: Defines the location of the state file (`next_session`), user YAML configs, and binary handlers.
* **Environmental Integrity**: If the SSoT configuration is missing or unreadable, the supervisor halts with a `CRITICAL` error to prevent undefined system states.

### 2. Dynamic Gamescope Mapping (DGM)
The Python-based engine replaces fragile shell parsers with a structured **YAML Manifesto** reader.



#### **The Transformation Logic**
The `get_gamescope_args()` function builds the execution array:
* **Flag Injection**: It parses the `flags` list from the YAML and appends them to the `gamescope` command.
* **Environment Overrides**: Custom variables defined in `env_vars` (like `MANGOHUD=1`) are injected into the session's environment before launch.
* **Safe Execution**: Uses `subprocess.Popen` with argument arrays, eliminating shell-injection vulnerabilities.

### 3. Atomic State Management
To prevent filesystem corruption during power loss, the supervisor uses **Atomic Writes** via the `write_atomic()` function:
* **Hardware Sync**: It writes to a `.tmp` file, flushes data to the physical disk using `os.fsync()`, and then performs an atomic `replace()`.
* **State Persistence**: The intent for the next boot is persistently tracked in `/var/lib/steamos_diy/next_session`.

---

## 🔄 Session Lifecycle & Transitions

### **1. Gaming Mode (Steam) ➔ Desktop**
* **Trigger**: When "Switch to Desktop" is selected in the UI, the state file is updated.
* **Handover**: The supervisor detects the exit code, identifies the `desktop` intent in the state file, and proceeds to launch the Wayland compositor.

### **2. Desktop Mode (Plasma) ➔ Steam**
* **Automatic Return**: Once the Plasma process terminates (via logout), the supervisor loop re-evaluates the state file. If the intent is `steam`, it cycles back to Gaming Mode.

### **3. "Sticky" Sessions (Persistence)**
* **Persistence Logic**: The state file is only modified upon explicit user request or crash recovery.
* **Result**: Rebooting while in Desktop mode ensures the system returns directly to the Desktop on the next power cycle.

---

## 🎮 Steam Mode Arguments
The launcher executes Steam using specific flags to ensure the full "Deck Experience":

`steam_cmd = [os.getenv("bin_steam", "steam"), "-gamepadui", "-steamos3"]`

#### Why these flags?
* **`-gamepadui`**: Forces the modern Deck/Big Picture interface.
* **`-steamos3`**: Enables SteamOS-specific features (System update channels, Deck-verified badges, and proper "Quick Access" button mapping).

---

## 🛡️ Watchdog & Crash Recovery (Dynamic Validation)
The supervisor acts as a fail-safe manager to prevent infinite boot-loops via an active monitoring loop.

* **Validation Window**: Controlled by `VALIDATION_TIMEOUT` in `/etc/default/steamos_diy.conf`. 
    * **Standard**: 5.0s (Best for compatibility).
    * **Aggressive**: 3.0s (Optimized for fast NVMe drives).
* **Stability Check**: The launcher monitors the PID. If the process terminates before the timeout expires, the session is flagged as unstable.
* **Emergency Recovery**:
    * If a crash occurs during the validation window, the supervisor triggers `EMERGENCY_RECOVERY`.
    * It performs an **Atomic Write** to set the next session to `desktop`.
    * This prevents "Black Screen Loops," ensuring the user always returns to a functional GUI (Plasma) to inspect logs or re-run the installer.

---

## 📊 Logging & Diagnostics
The system utilizes a hierarchical logging system (`qlog`) controlled by the `LOG_LEVEL` defined in your SSoT.

| Tag | Level | Purpose |
| :--- | :--- | :--- |
| `[CORE]` | `INFO/ERROR` | Loop management, atomic writes, and crash recovery events. |
| `[STEAM]` | `INFO` | Logs the full constructed Gamescope/Steam command string. |
| `[SYSTEM]` | `INFO` | Records termination signals (SIGTERM/SIGINT) and cleanups. |

### 🛠️ Need Help?
Check the live logs via journalctl:
`journalctl -u steamos_diy.service -f`

* 🆘 **[Troubleshooting Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Troubleshooting)**

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)