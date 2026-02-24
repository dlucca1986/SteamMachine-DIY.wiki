# 👋 Welcome to the SteamMachine-DIY Wiki

[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![Code Style: PEP8](https://img.shields.io/badge/Code%20Style-PEP8-brightgreen.svg)](https://www.python.org/dev/peps/pep-0008/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)

---

## 🧭 Project Navigation

*This documentation covers the **v1.0.0** architecture, featuring the Single Source of Truth logic, Atomic State management, and Full Open-Source driver integration.*

### 🏗️ Core Architecture & Setup
* 📖 **[Project Overview](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Project-Overview)**: General project overview, hardware requirements, and a first look at dynamic mapping and core features.
* 🚀 **[Installer Workflow](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Installer-Workflow)**: Explanation of the `install.sh` logic, dynamic user detection, and system linking.
* 🏗️ **[Architecture](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Architecture)**: How we prevent file corruption using atomic writes and loop-based session transitions.
* ⚡ **[Zero-DM Boot & TTY1](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Zero-DM-Setup)**: Technical details on bypassing SDDM/GDM for direct Gamescope GPU access via TTY1.

### 🎮 Gaming & Compatibility
* 🎮 **[Steamos-sesion-launch](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Steamos-Session-Launch)**: The core supervisor loop that orchestrates session transitions, dynamic Gamescope mapping, and atomic state persistence.
* ⚙️ **[Dynamic Gamescope Mapping](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Dynamic-Gamescope-Mapping)**: Learn how the launcher injects custom Gamescope arguments directly from your YAML configuration for a tailored session.
* 🎮 **[Universal Game Wrapper (sdy)](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Universal-Game-Wrapper-(sdy))**: How the discovery engine works, climbing directory levels, and managing per-game `.conf` overrides.

### 🛠️ Tools & Maintenance
* 🛠️ **[SteamMachine-DIY Control Center](https://github.com/dlucca1986/SteamMachine-DIY/wiki/SteamMachine-DIY-Control-Center)**: Using the Python/PyQt6 companion app to manage settings and monitor real-time logs.
* 🔍 **[Troubleshooting & Logs](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Troubleshooting)**: Decoding the session logs, solving GPU DRI locks, and handling TTY handovers.
* ❓ **[Frequently Asked Questions](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Frequently-Asked-Questions)**: Quick answers for the SSOTH version.

---

### ❓ General Resources
* 🔗 **[Useful Links & Resources](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Useful-Links-&-Resources)**: Community tools, guides, and credits.

---

### 🤝 Join the Project
This project is open to everyone! If you are a developer, a Linux enthusiast, or a gamer who wants to help, I would be happy to have you on board.

* 💡 **Have an idea?** [Open a Feature Request](https://github.com/dlucca1986/SteamMachine-DIY/issues)
* 🐛 **Found a bug?** [Report it here](https://github.com/dlucca1986/SteamMachine-DIY/issues)
* 🚀 **Want to contribute?** Feel free to fork the repository and submit a Pull Request!

---
*Maintained by **Daniele Lucca (Lelo)** | [Back to Repository](https://github.com/dlucca1986/SteamMachine-DIY)*