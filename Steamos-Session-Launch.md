[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code Style: PEP8](https://img.shields.io/badge/Code%20Style-PEP8-brightgreen.svg)](https://www.python.org/dev/peps/pep-0008/)
[![Language: Python](https://img.shields.io/badge/Language-Python-3776AB.svg?logo=python&logoColor=white)](#)

This page details the system supervisor, a Python-based session manager that governs transitions in a Display Manager-less environment.

---

## 🏗️ Technical Architecture

### 1. SSoT Initialization
The launcher utilizes the **Single Source of Truth (SSoT)** configuration located at `/etc/default/steamos_diy.conf`.
* **I/O Strategy**: To optimize boot performance, the supervisor reads the configuration once at startup and caches the values.
* **State Integrity**: All transitions are managed in memory to prevent reliance on slow disk I/O during critical boot sequences.
* **Error Handling**: If the SSoT configuration is unreachable, the supervisor terminates with a `CRITICAL` error to prevent an undefined system state.

### 2. Dynamic Gamescope Mapping (DGM)
The launcher utilizes a **YAML-based configuration** to generate execution arguments, replacing fragile shell scripts.

#### **Transformation Logic**
The `get_gamescope_args()` function constructs the execution command:
* **Flag Injection**: Parses the `flags` list from the YAML and appends them to the `gamescope` command.
* **Environment Overrides**: Injects custom variables (e.g., `MANGOHUD=1`) into the session environment.
* **Safe Execution**: Uses `subprocess.Popen` with argument arrays to prevent shell-injection vulnerabilities.

### 3. Atomic State Management
To ensure data integrity during power loss, the supervisor uses `write_atomic()`:
* **Hardware Sync**: Writes data to a temporary `.tmp` file, calls `os.fsync()` to force physical disk persistence, and performs an atomic `replace()`.
* **State Persistence**: The target session is tracked in `/var/lib/steamos_diy/next_session`.

---

## 🔄 Session Lifecycle

### **Transition Logic**
* **Gaming Mode ➔ Desktop**: Triggered by the UI, the supervisor updates the state file, detects process termination, and launches the Wayland compositor.
* **Desktop Mode ➔ Gaming**: Upon user logout from Plasma, the supervisor re-evaluates the state file and cycles back to the Steam environment.
* **Session Persistence**: The state file is modified only upon explicit user request or crash, ensuring the system returns to the last active session after a reboot.

---

## 🎮 Steam Execution Arguments
The launcher executes Steam with specific flags to ensure full functionality:
`steam_cmd = [bin_steam, "-gamepadui", "-steamos3"]`

* **`-gamepadui`**: Enables the Deck-optimized interface.
* **`-steamos3`**: Activates SteamOS-specific features, including system update channels and controller mapping.

---

## 🛡️ Watchdog & Recovery
The supervisor uses an event-driven mechanism to monitor process health and prevent boot loops.

* **Kernel-Level Monitoring**: Replaces polling loops with `proc.wait()`. This ensures immediate reaction to process failures with minimal CPU overhead.
* **Validation Window**: Governed by `VALIDATION_TIMEOUT` in the SSoT configuration:
    * **Standard (5.0s)**: Balanced compatibility.
    * **Aggressive (3.0s)**: Optimized for NVMe/SSD storage.
* **Emergency Recovery**: If a crash occurs within the validation window, the supervisor updates the state to `desktop` via an atomic write, ensuring the user retains GUI access to inspect logs.

---

## 📊 Diagnostics
The launcher utilizes the `qlog` system. Session logs can be monitored via journalctl:
`journalctl -u steamos_diy.service -f`

* **Core Tags**: `[CORE]`, `[STEAM]`, `[SYSTEM]`.
* **Configuration**: Logging verbosity is defined by `LOG_LEVEL` in `steamos_diy.conf`.

---
**[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)**.