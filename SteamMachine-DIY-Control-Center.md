[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Function](https://img.shields.io/badge/Function-System%20Management-orange.svg)](#)

This manual provides a meticulous breakdown of the **Control Center** (`steamos-diy-control`), a **PyQt6** tool,that provides a high-level interface to manage system configurations, hardware diagnostics, and game-specific profiles without ever needing to open a terminal.

---

## 🏗️ SSoT-Native Architecture

The dashboard is designed to be a direct reflection of the **Single Source of Truth**. Instead of using hardcoded paths, it dynamically queries the master configuration:

1.  **Identity Bootstrap**: Upon startup, it reads `/etc/default/steamos-diy` to resolve the `CONSOLE_USER` and environment paths.
2.  **Dynamic Bridge**: It translates user-friendly GUI actions into shell-compatible configuration changes, ensuring perfect synchronization between the Dashboard and the `steamos-session-launch` script.

---

## 📂 Deep Dive: Tab Functionality



### 1. Global Config (The Engine Room)
This tab manages the primary system-wide behavior located in `~/.config/steamOs/config`.
* **Syntax Highlighting**: Features a custom-built highlighter that identifies `GS_` (Gamescope) variables in cyan and `GAME_` (Wrappers) in green.
* **🔍 Dry Run (The Simulator)**: This is a critical debugging tool. It parses the current editor content and simulates the **DGM Engine** logic. It generates the final command line that *would* be executed and writes it to the logs, allowing you to verify flags (like HDR, Resolution, or Refresh Rates) safely.
* **Template View**: Toggle between the active editor and the `config.example` template to quickly read informations.

### 2. System Info & Maintenance
Provides real-time hardware telemetry and critical system tools.
* **Hardware Specs**: Dynamically extracts Kernel version, CPU model, GPU device, and Memory usage using system calls (`glxinfo`, `uname`, `free`).
* **Backup & Restore**: Provides a one-click interface for system maintenance. The "Restore" function intelligently launches a separate terminal (`konsole`) with `sudo` privileges to handle sensitive filesystem operations safely.

### 3. Game Overrides (SDY Integration)
Direct management of the `sdy` discovery engine.
* **🎯 Target Last Game**: This automation scans the system logs to identify the most recently launched game. If the game is unconfigured, it prompts the user to **auto-create** a new profile (`.conf`) based on a standardized template.
* **Profile Editor**: Lists all identified game profiles in the `games/` directory for rapid editing and deployment of per-game wrappers (e.g., forcing MangoHud only for specific titles).
* **Template View**: Toggle between the active editor and the `game.example` template to quickly read informations.

### 4. Session Logs (Real-time Diagnostics)
A built-in log viewer designed for rapid troubleshooting.
* **ANSI Filtering**: Automatically strips complex shell escape codes for clean reading.
* **Semantic Highlighting**: Uses a regex-based engine to color-code `ERROR` and `CRITICAL` events in red, and engine tags like `[LAUNCHER]` or `[SDY]` in blue.
* **Maintenance**: Includes tools to copy logs to the clipboard or wipe the log file for a fresh debugging session.

---

## 🛠️ Internal Transformation Logic

The Control Center replicates the **Dynamic Gamescope Mapping (DGM)** logic used in the Bash launcher:

```python
# Pseudo-logic of the DGM Parser in the Control Center
if key.startswith("GS_"):
    flag = key.replace("GS_", "--").replace("_", "-")
    if value == "1":
        dynamic_flags.append(flag)
    elif value != "0":
        dynamic_flags.append(f"{flag} {value}")
```
This ensures that the **Dry Run** simulation is 100% accurate compared to what will actually happen at the next system boot.

---

## 📊 Troubleshooting Workflow

| Goal | Recommended Action |
| :--- | :--- |
| **Debug a Crash** | Open **Session Logs** and look for red `ERROR `tags. |
| **Verify Resolution** | Use **Dry Run** in the Global Config tab and check the generated command. |
| **Add a Game Profile** | Launch the game once, then use **Target Last Game** in the Overrides tab. |


---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)