# 📖 User Guide (v3.1.0+)


> Welcome to the new era of **SteamMachine-DIY**.
>
> Version 3.1.0 introduces a modular, DM-less architecture designed for speed, stability, and hardware independence.

---

### 📍 System Requirements

* **Distribution**: Arch Linux / EndeavourOS (or any Arch-based distro).
* **Graphics Stack**: AMD (RADV) & Intel (ANV) Open Source drivers via **Mesa**.
    * *Note: This project is engineered for the high-performance Mesa stack used by Valve.*
* **Display Manager**: **NONE** (Zero-DM). The system boots directly from TTY1 for maximum performance.
* **Desktop Environment**: **KDE Plasma** (Optimized for the new Systemd transition logic).

---

### 🚀 What’s New in v3.1.0?

#### 1. Zero-DM Boot (Fastest Startup)
Forget the login screen. The system now uses **TTY1 Autologin**. 
* **Gaming Mode by Default**: Upon power-on, the system launches directly into the Steam Deck UI.
* **No Conflicts**: By bypassing SDDM/GDM, Gamescope gains exclusive access to the GPU (DRM Master), ensuring the lowest possible input lag.

#### 2. The "Return to Desktop" Logic
* **From Steam**: Navigate to `Power` > `Switch to Desktop`. Our new `steamos-session-select` logic will gracefully stop the gaming session and start a full KDE Plasma Wayland environment.
* **From Desktop**: Use the **"Return to Gaming Mode"** icon. Systemd will handle the "Conflict" by killing the desktop and reviving the Steam session instantly.

#### 3. Intelligent Hardware Detection
On every boot, the system queries your kernel's DRM interface. It automatically detects:
* Native Monitor Resolution.
* Maximum Refresh Rate.
* HDR / VRR Capabilities.
* **Safety Watchdog**: If your custom settings cause a crash, the **10-Second Watchdog** will intervene and relaunch Steam in **Safe Mode** (Native Res @ 60Hz) so you never get stuck.

#### 4. SteamOS-DIY Control Center (The Hub)
Introducing our native Python-based dashboard. No more editing text files manually for basic diagnostics.
* **Real-time Monitoring**: Watch CPU, GPU, and RAM usage directly from the desktop.
* **Hardware Audit**: Instant access to PCI and GPU details to verify your drivers and hardware state.
* **Log Viewer**: Integrated diagnostic logs to troubleshoot session transitions without opening a terminal.

---

### ⚙️ Customizing Your Experience

All your personal tweaks live in one place: `~/.config/steamos-diy/config`. 
You can easily toggle features without touching system files:

| Variable | Effect |
| :--- | :--- |
| `ENABLE_HDR=1` | Enables High Dynamic Range (Compatible hardware required). |
| `ENABLE_VRR=1` | Enables Variable Refresh Rate (FreeSync/Adaptive Sync). |
| `ENABLE_MANGOAPP=1` | Activates the Steam Performance Overlay (MangoHUD). |
| `TARGET_WIDTH/HEIGHT` | Forces a specific resolution (e.g., for 4K TVs). |

---

### 🎮 The `sdy` Game Wrapper
Every game you launch through Steam is automatically optimized by our **Universal Wrapper**.
* **Auto-Configs**: It creates a dedicated `.conf` file for every game in `~/.config/steamos-diy/games/`.
* **Advanced Tweaks**: Want to use `mangohud` or `gamemoderun` only for one specific game? Just edit its config file. No need to mess with Steam Launch Options anymore.

---

### 📦 Essential Core Packages
* 🚀 [Gamescope](https://github.com/ValveSoftware/gamescope): The micro-compositor formerly known as steamcompmgr.
* 🎮 [Steam](https://github.com/ValveSoftware/steam-runtime): A binary compatible runtime environment for Steam applications.
* 📊 [MangoHud](https://github.com/flightlessmango/MangoHud): An in-game overlay to display system information and cap FPS.
* ⚡ [GameMode](https://github.com/FeralInteractive/gamemode): A daemon that automatically optimizes your system while playing games.
* 🖥️ [PyQt6](https://www.riverbankcomputing.com/software/pyqt/): Powers the **SteamOS-DIY Control Center** graphical interface.
* 🧩 [xorg-xwayland](https://wiki.archlinux.org/title/Wayland#Xwayland): An X server that runs under Wayland for compatibility with native X11 applications.

---

### ➕ Optional Packages

* [Goverlay](https://github.com/benjamimgois/goverlay): Graphical interface to configure MangoHud, vkBasalt, and OptiScaler.
* [LACT](https://github.com/ilya-zlobintsev/LACT): Control your AMD, Nvidia, or Intel GPU on Linux.
* [Bottles](https://github.com/bottlesdevs/Bottles): Run Windows software and games on Linux.
* [ProtonUp-Qt](https://davidotek.github.io/protonup-qt/): Install and manage Proton-GE and Wine-GE.
* [Lutris](https://lutris.net/): Central interface to launch all your games and emulators.

---

⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)