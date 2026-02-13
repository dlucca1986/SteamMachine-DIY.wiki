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
Yes, NVIDIA GPUs are now supported using the **open-source kernel drivers** (`nvidia-open`). 

> [!IMPORTANT]
> While NVIDIA support is active, the experience may not be as polished as on AMD/Intel (Mesa) hardware.
> Users might encounter minor stability issues or limitations with specific Gamescope features like HDR or advanced frame-pacing.
> For the best experience, we still recommend AMD hardware.

### 3. How do I access the terminal if the UI is frozen?
Since we don't have a Desktop Environment running behind Steam, use the Linux Virtual Terminals:
* Press `Ctrl + Alt + F2` to switch to **TTY2**.
* Login with your username and password.
* Use the system diagnostic tools to debug.

---

## 🎮 Gaming & Steam Mode

### 4. Steam says "Update Error" or "BIOS Update Failed".
This is normal on DIY hardware. We include **SteamOS Compatibility Shims** (`jupiter-biosupdate`, `steamos-update`) that trick the UI. These scripts do nothing but return a "Success" code to keep the Steam UI happy.

### 5. Why is my resolution stuck at 720p?
You are likely in **Safe Mode**. This happens if the Watchdog detected a boot failure. 
* **Fix**: Check your global config at `/etc/default/steamos-diy` and ensure your monitor supports the target resolution.

### 6. Does `sdy` work with non-Steam games?
Yes! If you add a "Non-Steam Game" to your library, you can still use `sdy %command%` in the launch options to apply per-game prefixes or arguments.

---

## 🖥️ Dashboard & Remote Logic (New in v1.1.0)

### 7. What is the "Atomic Write" technique?
To ensure system reliability, the Control Center uses **Atomic File Operations**. When you save a configuration or change the next boot session, the data is first written to a temporary file (`.tmp`) and then moved to the final destination. This prevents file corruption if the system loses power exactly during a write operation.

### 8. What is the "Dry Run" feature for?
In the Global Config tab, the **Dry Run** button parses your current settings and generates the exact `gamescope` command line that would be executed at boot. It writes this to the logs without restarting the session, allowing you to debug your variables (like `GS_W` or `GS_FPS`) safely before applying them.

### 9. How do I switch to Desktop Mode?
You have three ways:
1. Use the **"Switch to Desktop"** button within the Steam UI.
2. Use the **Control Center Dashboard** (Desktop Mode tab).
3. Use the CLI: `steamos-session-select desktop`.

---

## 🔊 Audio & Peripherals

### 10. Why is there no sound in Gaming Mode?
This project is designed to work with **Pipewire**. Ensure that `pipewire-alsa`, `pipewire-pulse`, and `wireplumber` are correctly installed. Gamescope requires a functional Pipewire stack to route audio correctly.

### 11. Does Sleep/Wake work like the Steam Deck?
Yes, it uses the standard `systemd-suspend` logic. Success depends on your hardware's S3 or S0ix (Modern Standby) support. Some third-party USB-C docks may require manual re-connection after wake-up.

---

## 🛠️ System & Updates

### 12. Will a system update (e.g., pacman -Syu) break the DIY setup?
Since we use standard **Systemd Units** and **Agnostic Paths**, updates are generally safe. The only thing to watch for is Kernel updates; make sure to rebuild your **Early KMS** if you change kernels.

### 13. Where is the main configuration file?
Everything is centralized in one place:
`sudo nano /etc/default/steamos-diy`
Or you can use the **Global Config** tab in the Control Center for a GUI experience with syntax highlighting.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)