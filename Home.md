# 👋 Welcome to the SteamOS Switcher Wiki

Welcome to the official documentation! This project is designed to bring the seamless "Steam Deck experience" to your Arch-based Linux desktop or laptop. 

Whether you are here to understand how it works or to fix a specific issue, you'll find everything you need in the sections below.

---

## 🧭 Navigation

Select a topic to learn more:

### 📖 [User Guide](User-Guide):
The daily manual: how to switch modes, how to use the desktop shortcut, and what to expect during your gaming sessions.

### 🔑 [Sudoers Setup](Sudoers-Setup):
**Essential Step!** Learn how to enable passwordless switching so you can jump between Desktop and Gaming mode without typing your password every time.

### 🏗️ [Architecture](Architecture):
A deep dive into how the project works. Learn about the "Master/Helper" script structure and how we interact with SDDM safely.

### ❓ [Frequently Asked Questions](Frequently-Asked-Questions):
Quick answers to common questions about hardware compatibility (AMD/NVIDIA), Cloud Sync, and feature unlocking.

### 🛠️ [Troubleshooting](Troubleshooting):
Solutions for common issues like session hangs, black screens, or missing desktop icons.

---


### 🌟 Project Goals

The goal of this switcher is to be:
1. **Seamless:** Switching should feel like a console experience.
2. **Transparent:** No hidden binaries, just clean Bash scripts.
3. **Safe:** No overwriting of system files; we use modular configuration files (`/etc/sddm.conf.d/`).

---
*Found a bug or have a suggestion? Feel free to open an Issue on the [Main Repository](../../).*