# 📖 User Guide

Welcome to the SteamOS Switcher user guide. This document covers everything from hardware/software requirements to daily usage.

---

## 🛠️ Prerequisites & Requirements

Before installing, ensure your system meets these criteria to guarantee a seamless experience:

### 1. Operating System
* **Arch Linux** or Arch-based distributions (e.g., EndeavourOS, Manjaro).
* **Display Manager:** Must use **SDDM** (standard for KDE Plasma).

### 2. Desktop Environment
* **KDE Plasma:** The scripts are specifically tuned to switch back to Plasma. KDE Plasma 6 is highly recommended for the best Wayland support.

### 3. Essential Packages
Ensure these are installed on your system. You can install them all at once with:
`sudo pacman -S steam gamescope mangohud lib32-mangohud`

* [Gamescope](https://github.com/ValveSoftware/gamescope) the micro-compositor formerly known as steamcompmgr.
* [Steam](https://github.com/ValveSoftware/steam-runtime) A binary compatible runtime environment for Steam applications on Linux.
* [MangoHud](https://github.com/flightlessmango/MangoHud) is an in-game overlay, it can display useful information and cap FPS.

### 4. Optional Packages

* [GameMode](https://github.com/FeralInteractive/gamemode) is a daemon that automatically optimizes your system while playing games.

`sudo pacman -S gamemode`

### 4. Hardware Note
1. Check if your GPU supports Vulkan

Search for your GPU in the [database](http://vulkan.gpuinfo.org/);

If there’s an entry you’re good to go!
Not on the list? That means your GPU is too old to support Vulkan. Without it, DXVK won’t work and performance and compatibility will be worse. However you still can game;

    Skip next steps: 3. Install Vulkan and 4. Install Vulkan driver for your GPU driver.
    Make sure to disable DXVK/D3DVK globally in [Lutris](https://discovery.endeavouros.com/wp-admin/post.php?post=2812&action=edit#heading--linux-gaming-lutris-config) and Steam.

2. Install Vulkan

vulkan-icd-loader
lib32-vulkan-icd-loader

3. Install GPU specific Vulkan

Nvidia

nvidia-utils
lib32-nvidia-utils

AMD AMDVLK

amdvlk
lib32-amdvlk

AMD RADV

vulkan-radeon
lib32-vulkan-radeon

Intel

vulkan-intel
lib32-vulkan-intel
---

## 🎮 Daily Usage

### 1. Entering Gaming Mode
To enjoy the full console experience:
1. **Log out** of your current session.
2. On the **SDDM login screen**, open the **Session** menu (dropdown).
3. Select **"SteamOS"** (or Steam/Gamescope).
4. Log in, and Steam will boot directly into the Handheld UI.

### 2. Switching to Desktop Mode
When you are in Gaming Mode and want to go back to your Desktop:
1. Press the **Steam Button** (or your mapped key).
2. Go to **Power** > **Switch to Desktop**.
3. The system will automatically transition to KDE Plasma.
   * *Note: If the screen stays black or asks for a password, see the [Sudoers Setup](Sudoers-Setup) guide.*

### 🔙 3. Returning to Gaming Mode (One-Click)
Once on the Desktop, look for the **"Return to Gaming Mode"** icon:
* Double-click it to jump straight back into the Steam UI.
* This is a "one-way" shortcut designed to save you time.

---
[⬅️ Back to Home](Home)