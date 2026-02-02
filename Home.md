# 👋 Welcome to the SteamMachine-DIY Wiki

[![Version](https://img.shields.io/badge/Version-3.1.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Welcome to the official documentation! This project is designed to bring the seamless "Steam Deck experience" to your Arch-based Linux desktop or laptop.

> ⚠️ **Important:** The project has been upgraded to **Version 3.1.0**. 
> Please select the documentation below that matches your installed version.

---

## 🧭 Navigation

### 🚀 [NEW] System-Integrated Overlay (Main Branch)
*Recommended for new installations. Features **Systemd native services**, TTY1 Direct Autologin, and centralized system configuration.*

* 📖 **[Systemd: User Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Systemd:-User-Guide-(v3.1.0-))**: Daily use, switching modes, and using the `sdy` wrapper.
* 🏗️ **[Systemd: Architecture](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Systemd:-Architecture-(v3.1.0-))**: Deep dive into the System Overlay, `/etc/default/steamos-diy` master config, and service units.
* 🛠️ **[Systemd: Installer Workflow](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Systemd:-Installer-Workflow-(v3.1.0))**: Explanation of the `install.sh` logic.
* ⚡ **[Systemd: Zero-DM Setup](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Systemd:-Zero-DM-(v3.1.0-))**: Technical details on TTY1 Autologin and bypassing SDDM/GDM.
* 🎮 **[Systemd: Universal Game Wrapper](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Systemd:-Universal-Game-Wrapper)**:  An intelligent wrapper designed to sit between Steam and your games. It handles environment injection, per-game configurations, and advanced diagnostics without ever touching Steam's internal files.
* 🛠️ **[Systemd: SteamMachine-DIY Control Center](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Systemd:-SteamMachine%E2%80%90DIY-Control-Center)**: A specialized Python-based utility that acts as the brain of the system. It orchestrates hardware configurations, manages the Safe Mode state, and provides a bridge between the system services and the user interface.
* 🔑 **[Systemd: Sudoers](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Systemd:-Sudoers-(v3.1.0-))**: Technical details about the passwordless switching logic.
* 🚀 **[Systemd: Steamos-Session-Launch](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Systemd:-Steamos-Session-Launch-(v3.1.0-))**: A deep dive into the intelligent launcher that manages Gamescope, hardware detection, and the safety "Watchdog" to prevent black screens.
* 🛠️ **[Systemd: Troubleshooting](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Systemd:-Troubleshooting-(v3.1.0-))**: Solving issues with TTY1 handovers, GPU DRI locks, and logs.
* ❓ **[Systemd: Frequently Asked Questions](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Systemd:-Frequently-Asked-Questions-(v3.1.0-))**: Quick answers for Systemd version.

---

### 🏛️ [LEGACY] Original Version (Legacy Branch)
*For older installations using the manual script-based approach and SDDM.*

* 📖 **[Legacy: User Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Legacy:-User%E2%80%90guide)**: The original manual for version 3.0.0 and below.
* 🏗️ **[Legacy: Architecture](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Legacy:-Architecture)**: How the project worked with folder-based scripts and SDDM.
* 🛠️ **[Legacy: Installer Workflow](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Legacy:-The-Installer-Workflow)**: Explanation of the original `install.sh` logic.
* 🔑 **[Legacy: Sudoers Setup](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Legacy:-Sudoers-Setup)**: Technical details about the original passwordless switching logic.
* 🚀 **[Legacy: Steamos-Session-Launch](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Legacy:-Steamos-Session-Launch)**: A deep dive into the intelligent launcher that manages Gamescope, hardware detection, and the safety "Watchdog" to prevent black screens.
* 🛠️ **[Legacy: Troubleshooting](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Legacy:-Troubleshooting)**: This page helps you diagnose and fix common issues with the SteamMachine-DIY.
* ❓ **[Legacy: Frequently Asked Questions](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Legacy:-Frequently-Asked-Questions)**: Quick answers for Legacy version.

---

### ❓ General Resources
* 🔗 **[Useful Links & Resources](Useful-Links-&-Resources)**: Community tools, guides, and credits.

---

### 🌟 Project Goals
This project was born from a simple desire: **The seamless experience of SteamOS, with the absolute freedom of Arch Linux.**

---
*Found a bug or have a suggestion? Feel free to open an Issue on the [Main Repository](../../).*