
# 📖 User Guide


Welcome to the **SteamOS Switcher** user guide. This document covers everything from hardware/software requirements to daily usage.


---


### 🛠️ Prerequisites & Requirements


Before installing, ensure your system meets these criteria to guarantee a seamless experience.


### 📍 1. Operating System

* **Distro:** Arch Linux or Arch-based distributions (e.g., EndeavourOS, Manjaro).

* **Display Manager:** Must use **SDDM** (standard for KDE Plasma).


### 🖥️ 2. Desktop Environment

* **KDE Plasma:** The scripts are specifically tuned to switch back to Plasma. 


---


### 📦 3. Essential Packages


Ensure these are installed on your system. You can install them all at once with:


```bash

sudo pacman -S steam gamescope mangohud lib32-mangohud

```


- 🚀 [Gamescope](https://github.com/ValveSoftware/gamescope): The micro-compositor formerly known as steamcompmgr.


- 🎮 [Steam](https://github.com/ValveSoftware/steam-runtime): A binary compatible runtime environment for Steam applications.


- 📊 [MangoHud](https://github.com/flightlessmango/MangoHud): An in-game overlay to display system information and cap FPS.



---



### ➕ 4. Optional Packages


- ⚡ [GameMode](https://github.com/FeralInteractive/gamemode): A daemon that automatically optimizes your system while playing games.

To install:

```bash

sudo pacman -S gamemode

```


---



### ⚙️ 5. Hardware & GPU Drivers (Vulkan Setup)


For the Gaming Mode to work, your Graphics Card (GPU) must support Vulkan. This technology allows the SteamOS interface and modern games to run.


### 🔍 Step 1: Check Vulkan Support:


- Search for your GPU in the [Vulkan Hardware Database](http://vulkan.gpuinfo.org/).


- If there’s an entry,.... You’re good to go!!


- Not on the list??? 

- Your GPU is too old to support Vulkan. 

- Without it, DXVK won’t work and performance will be worse.


---

### 🏗️ Step 2: Install Core Vulkan Loader:


Open your terminal and install the essential Vulkan components:


```bash

sudo pacman -S vulkan-icd-loader lib32-vulkan-icd-loader

```


---


### 🏎️ Step 3: Install GPU-Specific Drivers


Install the driver that matches your hardware:


- NVIDIA Users

Open your terminal and install the nvidia drivers:

```bash

sudo pacman -S nvidia-utils lib32-nvidia-utils

```

⚠️ Note: Remember to enable [DRM KMS](https://wiki.archlinux.org/title/NVIDIA#DRM_kernel_mode_setting) to avoid black screens.


- AMD Users (RADV - Recommended)


Open your terminal and install the amd drivers:


```bash

sudo pacman -S vulkan-radeon lib32-vulkan-radeon

```

- AMD Users (AMDVLK - Alternative)

Open your terminal and install the amd drivers:

```bash

sudo pacman -S amdvlk lib32-amdvlk

```

- Intel Users

Open your terminal and install the intel drivers:

```bash

sudo pacman -S vulkan-intel lib32-vulkan-intel

```

---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamOS-Like-Session-Switcher-for-Linux-Desktop/wiki) :
