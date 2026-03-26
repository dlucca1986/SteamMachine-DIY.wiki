# 👋 Welcome to the SteamMachine-DIY Wiki

[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code Style: PEP8](https://img.shields.io/badge/Code%20Style-PEP8-brightgreen.svg)](https://www.python.org/dev/peps/pep-0008/)
[![Language: Python](https://img.shields.io/badge/Language-Python-3776AB.svg?logo=python&logoColor=white)](#)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)

---

## 🧭 Project Navigation

*This documentation covers the **v1.0.0** architecture, featuring the Single Source of Truth (SSoT) logic, Atomic State management, and Full Open-Source driver integration.*

### 🏗️ Core Architecture & Setup
* 📖 **[Project Overview](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Project-Overview)**: General vision, hardware requirements, and a first look at dynamic mapping features.
* 🚀 **[Installer Workflow](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Installer-Workflow)**: Technical breakdown of the `install.sh` logic, dynamic user detection, and system linking.
* 🏗️ **[Architecture & Stability](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Architecture)**: How we prevent file corruption using **Atomic Writes** and loop-based session transitions.
* 🛠️ **[The Utilities Engine (utils.py)](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Utilities-Engine)**: Deep dive into the shared logic layer providing Atomic I/O, SSoT parsing, and standardized notification systems.
* ⚡ **[Zero-DM Boot & TTY1](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Zero-DM-Setup)**: Deep dive on bypassing SDDM/GDM for direct **Gamescope** GPU access via TTY1.

### 🎮 Gaming & Compatibility
* 🎮 **[SteamOS Session Launch](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Steamos-Session-Launch)**: The core supervisor loop (`session_launch.py`) that orchestrates session transitions and atomic state persistence.
* ⚙️ **[Dynamic Gamescope Mapping](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Dynamic-Gamescope-Mapping)**: How the launcher injects custom Gamescope arguments directly from your YAML configurations.
* 🎮 **[Universal Game Wrapper (sdy)](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Universal-Game-Wrapper-(sdy))**: The discovery engine logic: directory climbing, AppID matching, and per-game `.yaml` overrides.

### 🛠️ Tools & Maintenance
* 🛠️ **[SteamMachine-DIY Control Center](https://github.com/dlucca1986/SteamMachine-DIY/wiki/SteamMachine-DIY-Control-Center)**: Managing settings and monitoring real-time logs via the PyQt6 companion app.
* 📦 **[Backup & Recovery](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Backup-&-Recovery)**: Using the surgical backup tool to preserve system state, configs, and symbolic links.
* 🔍 **[Troubleshooting & Logs](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Troubleshooting)**: Decoding `qlog` tags, solving GPU DRI locks, and handling TTY handovers.
* ❓ **[Frequently Asked Questions](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Frequently-Asked-Questions)**: Quick answers for the SSoT-based architecture.

---

### ❓ General Resources
* 🔗 **[Useful Links & Resources](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Useful-Links-&-Resources)**: Community tools, external guides, and credits.

---

### 🤝 Join the Project
This project is open-source and community-driven! 

* 💡 **Have an idea?** **[Open a Feature Request](https://github.com/dlucca1986/SteamMachine-DIY/issues)**.
* 🐛 **Found a bug?** **[Report it here](https://github.com/dlucca1986/SteamMachine-DIY/issues)**.
* 🚀 **Want to contribute?** Feel free to fork the repository and submit a Pull Request!

---
*Maintained by **Daniele Lucca (Lelo)** | **[Back to Repository](https://github.com/dlucca1986/SteamMachine-DIY)**.