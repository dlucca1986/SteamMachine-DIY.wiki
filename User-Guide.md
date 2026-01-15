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

###5. Hardware & GPU Drivers (Vulkan Setup)

For the "Gaming Mode" to work, your Graphics Card (GPU) must support Vulkan. This is the technology that allows the SteamOS interface and modern games to run.

Check if your GPU supports Vulkan

* Search for your GPU in the [database](http://vulkan.gpuinfo.org/);
If there’s an entry you’re good to go!
Not on the list? That means your GPU is too old to support Vulkan. Without it, DXVK won’t work and performance and compatibility will be worse. However you still can game;

Step 2: Install Core Vulkan Loader

Open your terminal and install the essential Vulkan components:
sudo pacman -S vulkan-icd-loader lib32-vulkan-icd-loader

Step 3: Install GPU-Specific Drivers

Install the driver that matches your hardware:

    NVIDIA Users:
sudo pacman -S nvidia-utils lib32-nvidia-utils
(Note: Remember to enable [DRM KMS](https://www.google.com/search?q=https://wiki.archlinux.org/title/NVIDIA%23Kernel_mode_setting) to avoid black screens).
AMD Users (RADV - Recommended):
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