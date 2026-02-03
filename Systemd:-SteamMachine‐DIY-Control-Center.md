# 🛠️ SteamMachine-DIY Control Center

> The **Control Center** (`steamos-diy-control`) is the graphical heart of the project. 
> Built with **PyQt6**, it acts as a professional command hub that orchestrates hardware configurations, manages per-game profiles, and provides deep system diagnostics.

---

## 🚀 1. Core Logic: The Master Bridge

The Control Center is designed to be **Agnostic**. It acts as a "Graphical Interface for Configuration Files," ensuring that what you see in the UI is exactly what is written in the system files.



Upon startup, it parses the master file at `/etc/default/steamos-diy` to synchronize the environment:
* **Config Sync**: Changes in the UI are written to `/etc/default/steamos-diy` and `~/.config/steamos-diy`.
* **Real-time Awareness**: If you edit a file manually, the Control Center detects the change and updates the UI.

---

## ⚙️ 2. Key Modules & Tabs

### 📺 Gamescope (Main Configuration)
This is your **Global Cockpit**. It manages how your Steam Machine talks to your TV.
* **Smart Editor**: Includes a custom **ConfHighlighter** and **Autocomplete** that suggests flags like `hdr-enabled`, `fsr`, or `fps-limit`.
* **Pro-Toggles**: Dedicated switches to enable **HDR**, **VRR**, and the **MangoHud** overlay.
* **Compatibility Injection**: Activating the "Enhanced Input" toggle automatically injects the `--xwayland-count 2` flag and the `STEAM_MULTIPLE_XWAYLANDS=1` variable for perfect Mouse/Keyboard support.

### 🎮 Sdy Config (Game Profiles)
This module manages the individual configuration files created by the `sdy` wrapper.
* **Target Last Game**: A killer feature! It parses the Steam logs for the `SDY_REATTIVO_START` marker to instantly open the config file of the game you just closed.
* **Equipment & Instructions**: Easily add "Equipment" (e.g., `gamemoderun`) or "Instructions" (e.g., `-novid`) to specific games.

### 📊 System Info & Hardware Audit
A "Snapshot" of your machine’s health:
* **Live Monitoring**: Real-time RAM and CPU usage tracking.
* **Hardware Snapshot**: Uses `lspci` to report detailed info on your GPU and Audio controllers—perfect for verifying if your drivers are correctly loaded.

### 📋 System Logs (Diagnostic Console)
Stop using `grep` in the terminal. The integrated log viewer handles everything:
* **LogHighlighter**: Errors are **Red**, launches are **Blue**, and warnings are **Yellow**.
* **Ansi Strip**: Automatically cleans messy terminal escape codes for a clean, readable output.
* **Real-time Filter**: Isolate issues instantly by typing "failed" or "init" in the search bar.

---

## 🖥️ 3. Desktop & System Integration

The Control Center is fully integrated into the **KDE Plasma** and **SteamOS** ecosystem:

* **App Menu**: Found under "Settings" or "Games" via the `steamos-diy-control.desktop` entry.
* **CLI Access**: Can be launched from any terminal using the `sdy-control` alias.
* **Window Rules**: Optimized for Gamescope and KWin, ensuring the window always opens with the correct scale and focus.

---

## 🔍 4. Technical Stack

To maintain a lightweight and fast footprint, the Control Center relies on:
* **Framework**: Python 3.10+ & PyQt6.
* **System Tools**: `lspci` (pciutils), `free` (procps-ng).
* **Automated Setup**: All dependencies are handled by the **[Systemd Installer](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Systemd:-Installer-Workflow-(v3.1.0))**.

---

## ⚠️ The Golden Rule of SteamMachine-DIY
> **Files and GUI are one.**
> You have the freedom to choose: use the Control Center for comfort, or the terminal for precision. The system will stay in sync regardless of your choice.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)