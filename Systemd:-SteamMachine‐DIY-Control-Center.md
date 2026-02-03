# 🛠️ SteamMachine-DIY Control Center

> The **Control Center** (`steamos-diy-control`) is the graphical heart of the project.
> Built with **PyQt6**, it acts as a professional command hub that orchestrates hardware configurations, manages per-game profiles, and provides deep system diagnostics.

---

## 🚀 1. Core Logic: The Master Bridge

The Control Center is designed to be **Agnostic**. Upon startup, it parses the system master file at `/etc/default/steamos-diy` to identify all critical paths and synchronize the environment:

* **Configuration Directory**: `~/.config/steamos-diy`
* **Game Profiles**: `~/.config/steamos-diy/games`
* **Global Log**: `/var/log/steamos-diy.log`
* **Steam Logs**: `console-linux.txt` (used for intelligent game synchronization).

---

## ⚙️ 2. Key Modules & Tabs

### 📺 Gamescope (Main Configuration)
This tab is the primary editor for your global compositor settings.
* **SmartTextEdit with Autocomplete**: An intelligent editor that suggests parameters like `hdr-enabled`, `fsr`, `refresh`, and `fps-limit` as you type.
* **ConfHighlighter**: Custom syntax highlighting that distinguishes between variables, numeric values, and comments for error-free editing.
* **Safety Toggle**: An "Open Example" button allows you to view `config.example` for reference without overwriting your active setup.

### 🎮 Sdy Config (Game Profiles)
This module manages the individual configuration files created by the `sdy` wrapper.
* **Target Last Game**: A powerful feature that parses the Steam log for the `SDY_REATTIVO_START` marker. It instantly identifies and opens the configuration for the last game you played.
* **Profile Management**: Allows editing of per-game environment variables and launch arguments (e.g., MangoHud toggles or specific performance prefixes).

### 📊 System Info
Provides a hardware and software "Snapshot" of your machine:
* **Live Monitoring**: Tracks memory usage in real-time.
* **Hardware Audit**: Uses `lspci` to report detailed information on the GPU, Audio, and Network controllers.

### 📋 System Logs
A dedicated diagnostic console that handles the **Global Log**:
* **LogHighlighter**: Automatically colors log levels. `[ERROR]` and `[CRITICAL]` tags are highlighted in **red**, while `[LAUNCH]` and `gamescope` events are **blue**.
* **Real-time Filter**: A search bar to instantly isolate issues by keyword (e.g., "failed", "init", or "driver").
* **Ansi Strip**: Automatically cleans terminal escape codes (colors) from the raw log for clear reading.

---

## 🖥️ 3. Desktop Integration

To ensure the Control Center is easily accessible from the **KDE Plasma** desktop, a specialized `.desktop` entry is provided:

* **Name**: `SteamOS-DIY Control`
* **Command**: `/usr/local/bin/steamos-diy-control`
* **Window Management**: Uses `StartupWMClass=SteamOS-DIY Control` to ensure KWin correctly manages window rules, resizing, and taskbar grouping.

---

## 🔍 4. Technical Requirements

The Control Center relies on the following stack:

* **Runtime**: Python 3.10+
* **GUI Framework**: PyQt6
* **System Dependencies**: `lspci` (pciutils), `free` (procps-ng).

> [!NOTE]
> These dependencies are automatically handled during the **[Systemd Installer](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Systemd:-Installer-Workflow-(v3.1.0))** phase of the setup.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)