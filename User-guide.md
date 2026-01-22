# 📖 User Guide


Welcome to the **SteamMachine-DIY** user guide.

This document covers everything from hardware/software requirements to daily usage.


---


### 📍 Operating System

* **Distro:** Arch Linux or Arch-based distributions (e.g., EndeavourOS, Manjaro).

* **Hardware Architecture:** AMD & Intel Open Source Build.
  * This project is engineered to leverage the high-performance Mesa driver stack (RADV for AMD, ANV for Intel).

* **Display Manager:** Must use **SDDM** (standard for KDE Plasma).


---


### 🖥️ Desktop Environment

* **KDE Plasma:** The scripts are specifically tuned to switch back to Plasma. 

* **Vulkan-Ready:** Since this project is built for the Mesa open-source stack, the session runs on Vulkan by default (using RADV for AMD or ANV for Intel), ensuring maximum performance between the GPU and the Display.


---


### 📦 Installed Packages


- 🚀 [Gamescope](https://github.com/ValveSoftware/gamescope): The micro-compositor formerly known as steamcompmgr.


- 🎮 [Steam](https://github.com/ValveSoftware/steam-runtime): A binary compatible runtime environment for Steam applications.


- 📊 [MangoHud](https://github.com/flightlessmango/MangoHud): An in-game overlay to display system information and cap FPS.


- ⚡ [GameMode](https://github.com/FeralInteractive/gamemode): A daemon that automatically optimizes your system while playing games.

- 🧩 [xorg-xwayland](https://wiki.archlinux.org/title/Wayland#Xwayland) : Is an X server that runs under Wayland and provides compatibility for native X11 applications that are yet to provide Wayland support.


---


### ➕ Optional Packages

- [Goverlay](https://github.com/benjamimgois/goverlay): Helps Linux gamers get the most out of their systems by providing an easy-to-use graphical interface to configure MangoHud, vkBasalt, and OptiScaler.

- [LACT](https://github.com/ilya-zlobintsev/LACT): This application allows you to control your AMD, Nvidia or Intel GPU on a Linux system.

- [Bottles](https://github.com/bottlesdevs/Bottles):
Run Windows software and games on Linux.

- [ProtonUp-Qt](https://davidotek.github.io/protonup-qt/): Install and manage Proton-GE for Steam and Wine-GE for Lutris with this graphical user interface. Based on AUNaseef's ProtonUp, made with Python 3 and Qt 6.

- [Lutris](https://lutris.net/): Lutris helps you install and play video games from all eras and from most gaming systems. By leveraging and combining existing emulators, engine re-implementations and compatibility layers, it gives you a central interface to launch all your games.


---


### 🔄 What to Expect After Installation


* **A. The New Login Entry**: Look for a new session named **"SteamOS Switcher"** in your SDDM login screen. Selecting this will launch directly into the Gamescope-powered Gaming Mode.


* **B. Seamless Switching**:

    * **From Gaming Mode**: Use the Power > Switch to Desktop menu. The system will automatically exit Gamescope and launch your KDE Plasma session instantly.
  
    * **From Desktop**: Use the new "Return to Gaming Mode" icon on your desktop or find it in your Applications Menu ("System" category) to jump back into the console interface.


* **C. Intelligent Session Management**:
    * **Resilient Boot (The Parachute)**: The launcher starts in Safe Mode **(1080p@60Hz)** by default. If it detects a user config, it seamlessly transitions to your custom settings.

    * **Hardware-Aware Scaling**:The script queries the DRM kernel interface to ensure your requested resolution never exceeds the physical limits of your monitor, preventing "Out of Range" errors.

    * **Safety Watchdog**: If a display driver crash occurs during the first **5 seconds**, the system triggers an **Emergency Naked Recovery**. It renames your current configuration to `config.broken` for inspection and launches a failsafe session using native hardware negotiation to ensure you can always return to the UI.

    * **User Tailored**: All settings (HDR, VRR, Resolution) are easily customizable via the ~/.config/steamos-diy/config file.

* **D. Native Optimizations**:

    * **Performance**: `Feral GameMode` is automatically engaged (`GAMEMODE_AUTO=1`).

    * **Overlays**: `MangoHUD` is pre-configured and ready for use (`STEAM_USE_MANGOAPP=1`).


---


### 🛡️ Why we choose Open Source Drivers (Mesa):

SteamMachine-DIY enforces the use of RADV (AMD) and ANV (Intel) via the Mesa driver stack for the following reasons:

- Official Standard: RADV is the official driver chosen by Valve for the Steam Deck and SteamOS.

- Full Feature Support: These drivers guarantee stable support for Gamescope, HDR colors, and advanced shading features that are often broken or missing in proprietary stacks.

- Rock-Solid Stability: It prevents the frequent crashes and flickering often encountered with the AMDVLK driver in Wayland environments.


---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki) :