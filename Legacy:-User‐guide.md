# 📖 User Guide

Welcome to the **SteamMachine-DIY** user guide. This document covers everything from hardware requirements to daily operation.

> [!IMPORTANT]
> ### 🚀 Using Version 3.1.0 or newer?
> The User Guide has been updated to reflect the new architecture and the hardware-agnostic logic.
>
> 👉 If you are using the new **(v3.1.0+) version**, please refer to the **[Agnostic: User Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Agnostic-User-Guide)** page.

---

> [!CAUTION]
> ### 🏛️ LEGACY DOCUMENTATION
> This page refers to Version 3.0.0 (Script-based / SDDM). If you are using the new Systemd-native version (v3.1.0+), please refer to the link above

---

### 📍 System Requirements

* **Distribution:** Arch Linux (or any Arch-based distro).
* **Hardware Architecture:** AMD & Intel Open Source Graphics only.
    * *Note: This project is engineered to leverage the high-performance Mesa driver stack (RADV for AMD, ANV for Intel).*
* **Display Manager:** **SDDM** is required (standard for KDE Plasma).
* **Desktop Environment:** **KDE Plasma** (The scripts are specifically tuned for Plasma session handover).

---

### 🖥️ Graphics Stack & Performance

* **Vulkan-Native:** Built for the Mesa open-source stack. The session defaults to Vulkan (RADV/ANV), ensuring a direct, high-performance path between the GPU and your display.
* **Mesa Drivers over Proprietary:** We enforce the use of open-source drivers because:
    * **Valve Standard:** RADV is the official driver chosen by Valve for the Steam Deck and SteamOS.
    * **Feature Parity:** Full support for Gamescope, HDR, and Color Management.
    * **Stability:** Eliminates flickering and crashes often found in AMDVLK or proprietary stacks.

---

### 🔄 What to Expect After Installation

#### 1. The New Login Entry
Look for the **"SteamOS Switcher"** entry in your SDDM login screen. Selecting this will launch you directly into the Gamescope-powered Gaming Mode.

#### 2. Seamless Switching
* **From Gaming Mode:** Navigate to `Power` > `Switch to Desktop`. The system will gracefully close Steam and transition to KDE Plasma instantly.
* **From Desktop:** Use the **"Return to Gaming Mode"** icon on your desktop or find it in the "System" category of your Applications Menu.

#### 3. Intelligent Session Management
* **Hardware Auto-Detection:** On the first run, the system queries the DRM kernel interface to detect your monitor's native resolution and refresh rate, preventing "Out of Range" errors and ensuring optimal clarity.
* **Safety Watchdog (The Parachute):** If a session crash occurs during the first **2 seconds** of execution (e.g., due to unsupported display settings), the **Emergency Recovery** kicks in. It automatically relaunches the session in **Safe Mode**, bypassing your custom configuration to ensure you always reach the Steam UI.
* **User Tailored:** All key features are easily customizable via a single file: `~/.config/steamos-diy/config`. You can instantly toggle:
    * **HDR** (High Dynamic Range)
    * **VRR** (Adaptive Sync / FreeSync)
    * **Mangoapp** (Performance Overlay)
    * **Resolution & Refresh Rate**

#### 4. Native Optimizations
* **Performance:** `Feral GameMode` support is pre-installed and active. To leverage it for specific titles, simply add `gamemoderun %command%` to the game's Launch Options within Steam.
* **Overlays:** Forget complex environment variables. You can now toggle the **MangoHud** system overlay directly by setting `ENABLE_MANGOAPP=1` in your configuration file.

---

### 📦 Installed Packages

* 🚀 [Gamescope](https://github.com/ValveSoftware/gamescope): The micro-compositor formerly known as steamcompmgr.
* 🎮 [Steam](https://github.com/ValveSoftware/steam-runtime): A binary compatible runtime environment for Steam applications.
* 📊 [MangoHud](https://github.com/flightlessmango/MangoHud): An in-game overlay to display system information and cap FPS.
* ⚡ [GameMode](https://github.com/FeralInteractive/gamemode): A daemon that automatically optimizes your system while playing games.
* 🧩 [xorg-xwayland](https://wiki.archlinux.org/title/Wayland#Xwayland): An X server that runs under Wayland for compatibility with native X11 applications.

---

### ➕ Optional Packages

* [Goverlay](https://github.com/benjamimgois/goverlay): Graphical interface to configure MangoHud, vkBasalt, and OptiScaler.
* [LACT](https://github.com/ilya-zlobintsev/LACT): Control your AMD, Nvidia, or Intel GPU on Linux.
* [Bottles](https://github.com/bottlesdevs/Bottles): Run Windows software and games on Linux.
* [ProtonUp-Qt](https://davidotek.github.io/protonup-qt/): Install and manage Proton-GE and Wine-GE.
* [Lutris](https://lutris.net/): Central interface to launch all your games and emulators.

---

### 🛡️ Why we choose Open Source Drivers (Mesa)

SteamMachine-DIY enforces the use of **RADV (AMD)** and **ANV (Intel)** for the following reasons:

1.  **Official Standard:** RADV is the official driver chosen by Valve for the Steam Deck and SteamOS.
2.  **Full Feature Support:** Stable support for Gamescope, HDR colors, and advanced shading features.
3.  **Rock-Solid Stability:** Prevents frequent crashes and flickering often encountered with AMDVLK in Wayland environments.

---

⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)