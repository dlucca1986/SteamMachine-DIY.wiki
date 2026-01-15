# 📖 User Guide

Welcome to the **SteamOS Switcher** user guide. This document covers everything from hardware/software requirements to daily usage.

---

## 🛠️ Prerequisites & Requirements

Before installing, ensure your system meets these criteria to guarantee a seamless experience.

### 📍 1. Operating System
* **Distro:** Arch Linux or Arch-based distributions (e.g., EndeavourOS, Manjaro).
* **Display Manager:** Must use **SDDM** (standard for KDE Plasma).

### 🖥️ 2. Desktop Environment
* **KDE Plasma:** The scripts are specifically tuned to switch back to Plasma. 
* **Recommendation:** **KDE Plasma 6** is highly recommended for the best Wayland support.

---

## 📦 3. Essential Packages

Ensure these are installed on your system. You can install them all at once with:

```bash
sudo pacman -S steam gamescope mangohud lib32-mangohud
```

🚀 [Gamescope](https://github.com/ValveSoftware/gamescope): The micro-compositor formerly known as steamcompmgr.

🎮 [Steam](https://github.com/ValveSoftware/steam-runtime): A binary compatible runtime environment for Steam applications.

📊 [MangoHud](https://github.com/flightlessmango/MangoHud): An in-game overlay to display system information and cap FPS.
