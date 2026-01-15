* 1. > 1. # 📖 User Guide

* 1. > 1. Welcome to the SteamOS Switcher user guide. This document covers everything from hardware/software requirements to daily usage.

* 1. > 1. ---

* 1. > 1. ## 🛠️ Prerequisites & Requirements

* 1. > 1. Before installing, ensure your system meets these criteria to guarantee a seamless experience:

* 1. > 1. ### 1. Operating System
* 1. > 1. * **Arch Linux** or Arch-based distributions (e.g., EndeavourOS, Manjaro).
* 1. > 1. * **Display Manager:** Must use **SDDM** (standard for KDE Plasma).

* 1. > 1. ### 2. Desktop Environment
* 1. > 1. * **KDE Plasma:** The scripts are specifically tuned to switch back to Plasma. KDE Plasma 6 is highly recommended for the best Wayland support.

* 1. > 1. ### 3. Essential Packages
* 1. > 1. Ensure these are installed on your system. You can install them all at once with:
* 1. > 1. `sudo pacman -S steam gamescope mangohud lib32-mangohud`

* 1. > 1. * [Gamescope](https://github.com/ValveSoftware/gamescope) the micro-compositor formerly known as steamcompmgr.
* 1. > 1. * [Steam](https://github.com/ValveSoftware/steam-runtime) A binary compatible runtime environment for Steam applications on Linux.
* 1. > 1. * [MangoHud](https://github.com/flightlessmango/MangoHud) is an in-game overlay, it can display useful information and cap FPS.

* 1. > 1. ### 4. Optional Packages

* 1. > 1. * [GameMode](https://github.com/FeralInteractive/gamemode) is a daemon that automatically optimizes your system while playing games.

* 1. > 1. `sudo pacman -S gamemode`

* 1. > 1. ###5. Hardware & GPU Drivers (Vulkan Setup)

* 1. > 1. For the "Gaming Mode" to work, your Graphics Card (GPU) must support Vulkan. This is the technology that allows the SteamOS interface and modern games to run.

* 1. > 1. Check if your GPU supports Vulkan

* 1. > 1. * Search for your GPU in the [database](http://vulkan.gpuinfo.org/);
* 1. > 1. If there’s an entry you’re good to go!
* 1. > 1. Not on the list? That means your GPU is too old to support Vulkan. Without it, DXVK won’t work and performance and compatibility will be worse. However you still can game;

* 1. > 1. Step 2: Install Core Vulkan Loader

* 1. > 1. Open your terminal and install the essential Vulkan components:
* 1. > 1. sudo pacman -S vulkan-icd-loader lib32-vulkan-icd-loader

* 1. > 1. Step 3: Install GPU-Specific Drivers
* 1. > * 1. 
* 1. > 1. Install the driver that matches your hardware:

* 1. > 1.     NVIDIA Users:
* 1. > 1. sudo pacman -S nvidia-utils lib32-nvidia-utils
* 1. > 1. (Note: Remember to enable [DRM KMS](https://www.google.com/search?q=https://wiki.archlinux.org/title/NVIDIA%23Kernel_mode_setting) to avoid black screens).
* 1. > 1. AMD Users (RADV - Recommended):
* 1. > 1. sudo pacman -S vulkan-radeon lib32-vulkan-radeon
* 1. > 1. AMD Users (AMDVLK - Alternative):
* 1. > 1. sudo pacman -S amdvlk lib32-amdvlk
* 1. > 1. Intel Users:
* 1. > 1. sudo pacman -S vulkan-intel lib32-vulkan-intel
* 1. > 1. ---
* 1. > 1. [⬅️ Back to Home](Home)
***
> 1. * __