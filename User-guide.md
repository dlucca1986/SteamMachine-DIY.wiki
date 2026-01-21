# 📖 User Guide


Welcome to the **SteamMachine-DIY** user guide.

This document covers everything from hardware/software requirements to daily usage.


---


### 📍 Operating System

* **Distro:** Arch Linux or Arch-based distributions (e.g., EndeavourOS, Manjaro).

* **Hardware Architecture:** Full AMD Build Recommended. 

    This project is engineered to leverage AMD's open-source driver stack (Mesa/RADV).

* **Display Manager:** Must use **SDDM** (standard for KDE Plasma).


---


### 🖥️ Desktop Environment

* **KDE Plasma:** The scripts are specifically tuned to switch back to Plasma. 

* **Vulkan-Ready:** Since this is a Full AMD optimization, the session is built to run on Vulkan by default, ensuring maximum performance between the GPU and the Display.


---


### 📦 Installed Packages


- 🚀 [Gamescope](https://github.com/ValveSoftware/gamescope): The micro-compositor formerly known as steamcompmgr.


- 🎮 [Steam](https://github.com/ValveSoftware/steam-runtime): A binary compatible runtime environment for Steam applications.


- 📊 [MangoHud](https://github.com/flightlessmango/MangoHud): An in-game overlay to display system information and cap FPS.


- ⚡ [GameMode](https://github.com/FeralInteractive/gamemode): A daemon that automatically optimizes your system while playing games.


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

Once you have completed the installation and the mandatory Sudoers Setup, your system will gain new capabilities:


* **A. The New Login Entry**: Look for a new session named **"Steam (Gamescope)"** in your SDDM login screen. Selecting this will launch directly into the Gamescope-powered Gaming Mode.


* **B. Seamless Switching**:
    * **From Gaming Mode**: Use the **Power > Switch to Desktop** menu. The system will automatically log you out of Gamescope and launch your KDE Plasma session instantly.
  

 * **From Desktop**: Use the new "Return to Gaming Mode" icon on your desktop or find it in your Applications Menu ("System" category) to jump back into the console interface.


* **C. Automatic Optimizations**:
    * **Refresh Rate**: Locked to 60Hz.
    * **Performance Ready**: GameMode is engaged automatically for maximum CPU priority, and MangoHUD support is pre-configured.
    * **Safety Watchdog**: A dedicated monitor tracks the session startup; if a display error occurs, it automatically rolls back to a safe 720p/60Hz mode
    * **User Tailored**: All settings (HDR, VRR, Resolution) are easily customizable via the ~/.config/steamos-diy/config file.


---


### 🛡️ Why we chose RADV over AMDVLK:
Many users ask which driver they should use. SteamMachine-DIY enforces the use of RADV for the following reasons:

- Official Standard: It is the official driver chosen by Valve for the Steam Deck and SteamOS.

- Full Feature Support: It is currently the only driver that guarantees stable support for Gamescope, HDR colors, and advanced shading features.

- Rock-Solid Stability: It prevents the frequent crashes and flickering often encountered with the AMDVLK driver in Wayland environments.


---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki) :