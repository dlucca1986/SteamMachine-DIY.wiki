# 👋 Welcome to the SteamMachine-DIY Wiki (AMD & Intel Only).


[![Version](https://img.shields.io/badge/Version-3.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)


Welcome to the official documentation! This project is designed to bring the seamless "Steam Deck experience" to your Arch-based Linux desktop or laptop. 

Whether you are here to understand how it works or to fix a specific issue, you'll find everything you need in the sections below.

---

## 🧭 Navigation

Select a topic to learn more:

### 📖 [User Guide](User-Guide):
The daily manual: how to switch modes, how to use the desktop shortcut, and what to expect during your gaming sessions.

### 🛠️ [The Installer Workflow](The-Installer-Workflow):
This page provides a transparent technical explanation of every action performed by the SteamOS Switcher installer. 

### 🔑 [Sudoers Setup](Sudoers-Setup):
Technical details about the passwordless switching logic automatically configured by the installer.

### 🏗️ [Architecture](Architecture):
A deep dive into how the project works. Learn about the folder/script structure and how we interact with SDDM safely.

### 🚀 [Steamos-Session-Launch](Steamos-Session-Launch):
A deep dive into the intelligent launcher that manages Gamescope, hardware detection, and the safety "Watchdog" to prevent black screens.

### ❓ [Frequently Asked Questions](Frequently-Asked-Questions):
Quick answers to common questions.

### 🛠️ [Troubleshooting](Troubleshooting):
Solutions for common issues like session hangs, black screens, or missing desktop icons.

### 🔗 [Useful Links & Resources](Useful-Links-&-Resources): 
A curated list of tools, guides, and communities to help you get the most out of your DIY Steam Machine.




# 👋 Welcome to the SteamMachine-DIY Wiki

[![Version](https://img.shields.io/badge/Version-3.1.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Welcome to the official documentation! This project is designed to bring the seamless "Steam Deck experience" to your Arch-based Linux desktop or laptop.

> ⚠️ **Important:** The project has been upgraded to **Version 3.1.0 (Agnostic System Overlay)**. 
> Please select the documentation below that matches your installed version.

---

## 🧭 Navigation

### 🚀 [NEW] Agnostic System Overlay (Main Branch)
*Recommended for new installations. Features Systemd integration, TTY1 Autologin, and Hardware-Agnostic logic.*

* 📖 **[Agnostic: User Guide](Agnostic-User-Guide)**: Daily use, switching modes, and using the `sdy` wrapper.
* 🏗️ **[Agnostic: Architecture](Agnostic-Architecture)**: Deep dive into the System Overlay, `/etc/default/steamos-diy` master config, and Systemd services.
* ⚡ **[Agnostic: Zero-DM Setup](Agnostic-Zero-DM)**: Technical details on TTY1 Autologin and bypassing SDDM/GDM.
* 🛠️ **[Agnostic: Troubleshooting](Agnostic-Troubleshooting)**: Solving issues with TTY1 handovers, GPU DRI locks, and logs.

---

### 🏛️ [LEGACY] Original Version (Legacy Branch)
*For older installations using the manual script-based approach and SDDM.*

* 📖 **[Legacy: User Guide](User-Guide)**: The original manual for version 3.0.0 and below.
* 🏗️ **[Legacy: Architecture](Architecture)**: How the project worked with folder-based scripts and SDDM.
* 🛠️ **[Legacy: Installer Workflow](The-Installer-Workflow)**: Explanation of the original `install.sh` logic.
* 🔑 **[Legacy: Sudoers Setup](Sudoers-Setup)**: Technical details about the original passwordless switching logic.

---

### ❓ General Resources
* ❓ **[Frequently Asked Questions](Frequently-Asked-Questions)**: Quick answers for all versions.
* 🔗 **[Useful Links & Resources](Useful-Links-&-Resources)**: Community tools, guides, and credits.

---

### 🌟 Project Goals
This project was born from a simple desire: **The seamless experience of SteamOS, with the absolute freedom of Arch Linux.**

I wanted a system that feels like a console when I'm gaming, but remains a standard, uncompromised Linux desktop when I'm working. This switcher is a tribute to the incredible work put in by **Valve**, the community, and their partners.

---
*Found a bug or have a suggestion? Feel free to open an Issue on the [Main Repository](../../).*