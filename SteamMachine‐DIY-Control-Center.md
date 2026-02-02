# 🛠️ SteamMachine-DIY Control Center

The **Control Center** (`control_center.py`) is a professional GUI utility built with PyQt6. It acts as the central command hub for your DIY Steam Machine, allowing you to manage system configurations, per-game profiles, and real-time diagnostics from a single interface.

---

## 🚀 1. Core Interface Modules

The application is organized into four specialized tabs designed for complete system management:

### 📺 Gamescope (Main Config)
This tab manages the master configuration file located at `/etc/default/steamos-diy`.
* **Smart Editor**: Features an **Intelligent Autocompleter** for Gamescope arguments (e.g., `fsr`, `nis`, `fps-limit`).
* **Syntax Highlighting**: Color-coded variables and comments for better readability.
* **Example Toggle**: Instantly switch between your active config and a reference `config.example`.

### 📊 System Info
Provides a real-time overview of your hardware and software state:
* **Software**: Displays OS version, Kernel, and current Session type (Wayland/X11).
* **Hardware**: Monitors Memory usage and provides detailed device reports (GPU/Network/Audio) via `lspci`.

### 🎮 Sdy Config (Per-Game Profiling)
Directly manages your `sdy` wrapper configurations:
* **Dynamic Targeting**: Includes a "Target Last Game" button that uses the **SDY Marker** to automatically open the configuration of the game you just closed.
* **Profile Editor**: Edit and save specific prefixes (like `mangohud`) or extra arguments for individual games.
* **Auto-List**: Scans `~/.config/steamos-diy/games/` to list all existing game profiles.

### 📋 System Logs
A powerful diagnostic viewer for the global log file:
* **Live Filtering**: Search through logs in real-time to isolate specific errors or tags.
* **Smart Highlighting**: Automatically colors `[ERROR]`, `[LAUNCH]`, and `[CRITICAL]` tags to make troubleshooting instant.
* **Log Management**: Tools to copy the entire log to the clipboard or clear it for a fresh debug session.

---

## ⚙️ 2. Intelligent Features

### 🧠 Smart Autocompletion
The editor is aware of the most common Gamescope and system variables. When typing, it will suggest parameters like:
* `hdr-enabled`, `force-composition`, `prefer-output`
* `MESA_DISK_CACHE_SINGLE_FILE`, `vblank_mode`, `mangohud`

### 🔄 Steam Integration (Diagnostic Sync)
The Control Center reads the Steam `console-linux.txt` log. By searching for the `SDY_REATTIVO_START` marker, it can perfectly synchronize your system settings with the last game executed in Steam.

---

## 🛠️ 3. Execution & Paths

The Control Center respects the **Agnostic Master File** and uses the following paths:

| Component | Path |
| :--- | :--- |
| **Master Config** | `/etc/default/steamos-diy` |
| **User Configs** | `~/.config/steamos-diy` |
| **Game Profiles** | `~/.config/steamos-diy/games/` |
| **Global Log** | `/var/log/steamos-diy.log` |

### Manual Launch
If you need to run the Control Center from the terminal:
```bash
python /usr/local/bin/steamos-control-center
```

> [!NOTE]
> ### 📦 Requirements
> The Control Center requires Python 3.10+ and the PyQt6 library. These dependencies are automatically handled during the [Systemd Installation].

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)