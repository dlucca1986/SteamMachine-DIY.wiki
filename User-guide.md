
# 📖 User Guide


Welcome to the **SteamOS Switcher** user guide.

This document covers everything from hardware/software requirements to daily usage.


---


### 🛠️ Prerequisites & Requirements


Before installing, ensure your system meets these criteria to guarantee a seamless experience.


### 📍 1. Operating System

* **Distro:** Arch Linux or Arch-based distributions (e.g., EndeavourOS, Manjaro).

* **Hardware Architecture:** Full AMD Build Recommended.   This project is engineered to leverage AMD's open-source driver stack (Mesa/RADV).

* **Display Manager:** Must use **SDDM** (standard for KDE Plasma).


---


### 🖥️ 2. Desktop Environment

* **KDE Plasma:** The scripts are specifically tuned to switch back to Plasma. 

* **Vulkan-Ready:** Since this is a Full AMD optimization, the session is built to run on Vulkan by default, ensuring maximum performance between the GPU and the Display.


---


### 📦 3. Essential Packages


Ensure these are installed on your system. You can install them all at once from your terminal with:


```bash

sudo pacman -S steam gamescope mangohud lib32-mangohud gamemode

```


- 🚀 [Gamescope](https://github.com/ValveSoftware/gamescope): The micro-compositor formerly known as steamcompmgr.


- 🎮 [Steam](https://github.com/ValveSoftware/steam-runtime): A binary compatible runtime environment for Steam applications.


- 📊 [MangoHud](https://github.com/flightlessmango/MangoHud): An in-game overlay to display system information and cap FPS.

- ⚡ [GameMode](https://github.com/FeralInteractive/gamemode): A daemon that automatically optimizes your system while playing games.



---



### ➕ 4. Optional Packages

- [Goverlay](https://github.com/benjamimgois/goverlay): Helps Linux gamers get the most out of their systems by providing an easy-to-use graphical interface to configure MangoHud, vkBasalt, and OptiScaler.

- [LACT](https://github.com/ilya-zlobintsev/LACT): This application allows you to control your AMD, Nvidia or Intel GPU on a Linux system.

- [Bottles](https://github.com/bottlesdevs/Bottles):
Run Windows software and games on Linux.

- [ProtonUp-Qt](https://davidotek.github.io/protonup-qt/): Install and manage Proton-GE for Steam and Wine-GE for Lutris with this graphical user interface. Based on AUNaseef's ProtonUp, made with Python 3 and Qt 6.

- [Lutris](https://lutris.net/): Lutris helps you install and play video games from all eras and from most gaming systems. By leveraging and combining existing emulators, engine re-implementations and compatibility layers, it gives you a central interface to launch all your games.


---


### ⚙️ 5. Hardware & GPU Drivers (Vulkan Setup)


For the Gaming Mode to work, your Graphics Card (GPU) must support Vulkan. This technology allows the SteamOS interface and modern games to run.


### 🔍 Step 1: Check Vulkan Support:


- Search for your GPU in the [Vulkan Hardware Database](http://vulkan.gpuinfo.org/).


- If your GPU is listed, you are ready to proceed! ✅.


- Not on the list? Your GPU might lack native Vulkan support. Without it, Gamescope and DXVK cannot function properly


---

### 🏗️ Step 2: Install Core Vulkan Loader:


Open your terminal and install the essential Vulkan components:


```bash

sudo pacman -S vulkan-icd-loader lib32-vulkan-icd-loader

```


---


### 🏎️ Step 3: Install GPU-Specific Drivers


- AMD Users (RADV - High Performance & Recommended).

This is the driver developed by Valve for SteamOS. It provides the best compatibility with Gamescope, HDR, and Ray Tracing.

Open your terminal and install the amd drivers:

```bash

sudo pacman -S vulkan-radeon lib32-vulkan-radeon

```

- AMD Users (AMDVLK - Alternative).

An alternative driver provided by AMD.

- ⚠️ Note: Using both RADV and AMDVLK simultaneously may cause stability issues or performance conflicts. For this project, RADV is strongly recommended.

Open your terminal and install the amd drivers:

```bash

sudo pacman -S amdvlk lib32-amdvlk

```


### 🔄 6. What to Expect After Installation

Once you have completed the installation and the mandatory Sudoers Setup, your system will gain new capabilities:


* **A. The New Login Entry**: Look for a new session named **"Steam (Gamescope)"** in your SDDM login screen. Selecting this will launch directly into the Gamescope-powered Gaming Mode.


* **B. Seamless Switching**:
    * **From Gaming Mode**: Use the **Power > Switch to Desktop** menu. The system will automatically log you out of Gamescope and launch your KDE Plasma session instantly.
  

 * **From Desktop**: Use the new "Return to Gaming Mode" icon on your desktop or find it in your Applications Menu ("System" category) to jump back into the console interface.


* **C. Automatic Optimizations**:
    * **Refresh Rate**: Locked to 120Hz (if supported).
    * **GameMode**: Activated automatically for maximum CPU priority.
    * **HDR/VRR**: Enabled at the compositor level for AMD hardware.


💡 Tip: If anything goes wrong during the switch, you can always find a detailed log of the session at /tmp/gamescope-session.log. This is the first place to check if you encounter a black screen.

Open your terminal :

```bash

cat /tmp/gamescope-session.log

```


---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamOS-Like-Session-Switcher-for-Linux-Desktop/wiki) :
