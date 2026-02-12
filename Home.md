# 👋 Welcome to the SteamMachine-DIY Wiki

[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)

---

## 🧭 Project Navigation (SSOTH Architecture)

*This documentation covers the **v1.0.0** architecture, featuring the Single Source of Truth logic, Atomic State management, and Full Open-Source driver integration.*

### 🏗️ Core Architecture & Setup
* 📖 **[Project Overview](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Project-Overview)**: General project overview, hardware requirements, and a first look at dynamic mapping and core features.
* 🏗️ **[Architecture](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Architecture)**: How we prevent file corruption using atomic writes and loop-based session transitions.
* ⚡ **[Zero-DM Boot & TTY1](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Zero-DM-Setup)**: Technical details on bypassing SDDM/GDM for direct Gamescope GPU access via TTY1.
* 🚀 **[Installer Workflow](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Installer-Workflow)**: Explanation of the `install.sh` logic, dynamic user detection, and system linking.

### 🎮 Gaming & Compatibility
* 🎮 **[Steamos-sesion-launch](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Steamos%E2%80%90Session%E2%80%90Launch)**: The core supervisor loop that orchestrates session transitions, dynamic Gamescope mapping, and atomic state persistence.
* 🎮 **[Universal Game Wrapper (sdy)](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Universal-Game-Wrapper-(sdy))**: How the discovery engine works, climbing directory levels, and managing per-game `.conf` overrides.
* 🚀 **[Compatibility Shims](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Compatibility-Shims)**: How we "trick" the Steam UI using `jupiter-biosupdate`, `steamos-update`, and `steamos-select-branch`.
* ⚙️ **[Dynamic Gamescope Mapping](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Dynamic-Gamescope-Mapping)**: A guide on using the `GS_` prefix in your config to inject flags into the launcher.

### 🛠️ Tools & Maintenance
* 🛠️ **[SteamMachine-DIY Control Center](https://github.com/dlucca1986/SteamMachine-DIY/wiki/SteamMachine%E2%80%90DIY-Control-Center)**: Using the Python/PyQt6 companion app to manage settings and monitor real-time logs.
* 🔍 **[Troubleshooting & Logs](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Troubleshooting)**: Decoding the session logs, solving GPU DRI locks, and handling TTY handovers.
* ❓ **[Frequently Asked Questions](https://github.com/dlucca1986/SteamMachine-DIY/wiki/FAQ)**: Quick answers for the SSOTH version.

---

### ❓ General Resources
* 🔗 **[Useful Links & Resources](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Useful-Links-&-Resources)**: Community tools, guides, and credits.

---

### 🌟 Project Goals
This project was born from a simple desire: **The seamless experience of SteamOS, with the absolute freedom of Arch Linux and the transparency of Full Open-Source drivers.**

---
*Found a bug or have a suggestion? Feel free to open an Issue on the [Main Repository](../../).*