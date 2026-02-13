[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 🛠️ General Questions

### 1. Why did we move away from SDDM/GDM (Zero-DM)?
Traditional Display Managers (DMs) can conflict with Gamescope's need to claim the primary display socket (`:0`). By using a **TTY auto-login** combined with `.bash_profile` to trigger the session, we achieve:
* **Deterministic Boot**: The system starts the session via shell script right after login, without the overhead of an intermediate login manager.
* **Reliable GPU Handover**: Avoids "socket busy" errors by ensuring the TTY is cleared before switching between Steam and Desktop.
* **Clean State**: Eliminates background X11/DM processes that can interfere with Wayland performance.

### 2. Can I use this on NVIDIA GPUs?
Yes, NVIDIA GPUs are now supported via the **vulkan-nouveau** (NVK) driver stack.

> [!IMPORTANT]
> While NVIDIA support is active, the experience may not be as polished as on AMD/Intel (Mesa) hardware.
> Users might encounter minor stability issues or limitations with specific Gamescope features like HDR or advanced frame-pacing.
> For the best experience, we still recommend AMD hardware.

### 3. What happens if I already have GPU drivers installed?
The installer includes a **Hardware & Driver Audit** phase to ensure it doesn't break your existing setup:
* **NVIDIA Users**: If proprietary drivers are detected, the installer will **automatically skip** the open-source driver installation to avoid conflicts.
* **AMD/Intel Users**: If any Vulkan drivers (`vulkan-radeon`, `vulkan-intel`) are already present, the script will skip the driver step entirely. This ensures that custom choices (like `git` drivers or alternative versions) are respected.
* **Fresh Install**: If no drivers are found, it will suggest and install the best open-source stack for your hardware (using **vulkan-nouveau** for NVIDIA).
* **Safe Updates**: By using `pacman -S --needed`, the installer ensures that existing packages are never downgraded or unnecessarily reinstalled.

In short: the installer is safe to run on already configured systems as it prioritizes your existing driver choices.

### 4. How do I access the terminal if the UI is frozen?
Since we don't have a Desktop Environment running behind Steam, use the Linux Virtual Terminals:
* Press `Ctrl + Alt + F2` to switch to **TTY2**.
* Login with your username and password.

---

## 🎮 Gaming & Steam Mode

### 5. Steam says "Update Error" or "BIOS Update Failed".
This is normal on DIY hardware. We include **SteamOS Compatibility Shims** (`jupiter-biosupdate`, `steamos-update`) that trick the UI. These scripts do nothing but return a "Success" code to keep the Steam UI happy.

### 6. Does `sdy` work with non-Steam games?
Yes! If you add a "Non-Steam Game" to your library, you can still use `sdy %command%` in the launch options to apply per-game prefixes or arguments.

### 7. How do I actually apply my custom game overrides?
To make Steam use your custom configurations created in the Dashboard, you must use the **Universal Game Wrapper**. 
* Go to your game's **Properties** in Steam.
* In the **Launch Options**, type: `sdy %command%`.
This tells the system to check for a matching `.conf` file in `~/.config/steamOs/games/` before launching the game.

---

## 🖥️ Dashboard & Remote Logic

### 8. What is the "Atomic Write" technique?
To ensure system reliability, the Control Center uses **Atomic File Operations**. When you save a configuration or change the next boot session, the data is first written to a temporary file (`.tmp`) and then moved to the final destination. This prevents file corruption if the system loses power exactly during a write operation.

### 9. What is the "Dry Run" feature for?
In the Global Config tab, the **Dry Run** button parses your current settings and generates the exact `gamescope` command line that would be executed at boot. It writes this to the logs without restarting the session, allowing you to debug your variables (like `GS_W` or `GS_FPS`) safely before applying them.

### 10. How do I switch to Desktop Mode?
The system is designed to make switching between modes seamless:
1. **From Steam (Gaming Mode)**: Use the standard "Switch to Desktop" button within the Steam Power menu.
2. **From the Desktop**: Use the **"Return to Gaming Mode"** icon located on your desktop to instantly reboot into the Steam UI.

This ensures a console-like experience without needing to manually use the command line.

---

## 🔊 Audio & Peripherals

### 11. Why is there no sound in Gaming Mode?
This project is designed to work with **Pipewire**. Ensure that `pipewire-alsa`, `pipewire-pulse`, and `wireplumber` are correctly installed. Gamescope requires a functional Pipewire stack to route audio correctly.

### 12. Does Sleep/Wake work like the Steam Deck?
Yes, it uses the standard `systemd-suspend` logic. Success depends on your hardware's S3 or S0ix (Modern Standby) support. Some third-party USB-C docks may require manual re-connection after wake-up.

---

## 🛠️ System & Updates

### 13. Will a system update (e.g., pacman -Syu) break the DIY setup?
Since we use a transparent approach based on **Standard Bash Logic** and **Agnostic Paths**, updates are generally safe. The project doesn't lock system files, so a standard update won't overwrite your session settings. 

The only thing to watch for is **Kernel updates**: if you change or update your kernel, make sure to rebuild your **Early KMS** (initramfs) to ensure Gamescope continues to claim the GPU correctly at boot.

### 14. Where are the configuration files?
The project uses a two-layer configuration system to keep the system stable:

1. **System Master Config (SSoT)**: Located at `/etc/default/steamos-diy`. This file defines system-level paths and user identities. **We recommend not touching this file manually** unless you are an advanced user, as it is the "Source of Truth" for the entire project.
2. **User Config**: Located at `~/.config/steamOs/config`. This is where you customize your experience (Gamescope variables, performance tweaks, etc.). 

For your convenience, the **User Config** is fully editable via the **Global Config** tab in the Control Center Dashboard, complete with syntax highlighting and safe saving.

### 15. Something is not working. Where can I find the logs?
Diagnostic is built-in. You can check the logs in two ways:
1. **Via Dashboard**: Open the "Session Logs" tab in the Control Center to see the output from Gamescope and the session launcher.
2. **Via Filesystem**: The log file is physically located at the path defined in your Master Config (usually `~/.config/steamOs/session.log`).
If you ask for help on GitHub, please always attach the output of these logs.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)