[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Support](https://img.shields.io/badge/Support-Community%20Knowledge-blue.svg)](#)
[![Status](https://img.shields.io/badge/Status-Verified%20Solutions-brightgreen.svg)](#)


This page provides answers to common questions about the **SteamMachine-DIY** architecture, its philosophy, and technical implementation. It serves as a quick reference for understanding the Zero-DM approach and managing the Python-based logic.

---

## 🛠️ General Questions

### 1. Why did we move away from SDDM/GDM (Zero-DM)?
Traditional Display Managers (DMs) can conflict with Gamescope's need to claim the primary display. By replacing the DM with a dedicated **systemd service** (`steamos_diy.service`), we achieve:
* **Deterministic Boot**: The Python logic starts immediately after TTY auto-login.
* **Clean Handover**: We ensure the GPU is fully released before switching between Steam and Plasma.
* **Minimal Overhead**: No background X11/DM processes consuming resources.

### 2. Is NVIDIA supported?
Yes, NVIDIA GPUs are supported via the **NVK (Vulkan-Nouveau)** driver stack.
> [!IMPORTANT]
> For the best experience (HDR, advanced frame-pacing), AMD (Mesa/RADV) remains the recommended hardware. Proprietary NVIDIA drivers are **not compatible** with the Gamescope-session logic and will be skipped by the installer.

### 3. How do I access the terminal if the UI is frozen?
Since there is no Desktop Environment behind Steam Mode, use the Linux Virtual Terminals:
* Press `Ctrl + Alt + F2` to switch to **TTY2**.
* Login and use the `sdy-mode-desktop` alias to recover.
> [!TIP]
>
> **Looking for more commands?** If you need the full list of terminal shortcuts for emergency recovery, check out the **[Diagnostic Aliases](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Troubleshooting#3-diagnostic-aliases-terminal-power-user)** in the Troubleshooting page.

---

## 🎮 Gaming & Steam Mode

### 4. How do I apply custom game overrides?
To use the per-game YAML profiles created in the Control Center, you must use the **SDY Wrapper**:
1. Go to the game's **Properties** in Steam.
2. In **Launch Options**, type: `sdy %command%`.
The system will automatically identify the game (via AppID or executable name) and apply the specific tweaks from `~/.config/steamos_diy/games.d/`.

### 5. Does `sdy` work with non-Steam games?
Absolutely. `sdy` is binary-agnostic. It scans the executable path and looks for a matching YAML profile. You can use it with Heroic, Lutris, or standalone binaries.

### 6. Steam shows "Update Error" or "BIOS Update Failed".
This is expected on non-Valve hardware. We provide **Compatibility Shims** that intercept these calls and return a "Success" code to keep the Steam UI stable and happy.

---

## 💻 Logic & Control Center

### 7. What is the "Atomic Write" technique?
To prevent file corruption during power loss, the Python engine writes data to a `.tmp` file, performs a hardware sync (`fsync`), and then replaces the target file. This ensures your `config.yaml` or `next_session` files are always valid.

### 8. How do I switch to Desktop Mode?
1. **From Steam**: Use the "Switch to Desktop" button in the Steam Power menu.
2. **From the Dashboard**: Use the "Switch to Desktop" button in the Control Center.
The logic handles the termination signals and ensures a clean transition to KDE Plasma.

---

## 🔊 Audio & Peripherals

### 9. Why is there no sound?
This project is optimized for **Pipewire**. Ensure `pipewire-alsa`, `pipewire-pulse`, and `wireplumber` are active. Gamescope requires a functional Pipewire node to route audio from the containerized session to your hardware.

---

## 🛠️ System & Updates

### 10. Will a system update (`pacman -Syu`) break the setup?
The project uses a **non-destructive** approach. We don't modify core system binaries. Standard updates are safe. 
* **Tip**: If you update the Kernel, ensure your **Early KMS** is rebuilt so the driver loads before the `steamos_diy` service starts.

### 11. Where are the configuration files?
We follow a strict **SSOT (Single Source of Truth)** hierarchy:
1. **System Level**: `/etc/default/steamos_diy.conf` (Defines paths for binaries and global log levels).
2. **User Level**: `~/.config/steamos_diy/config.yaml` (Your Gamescope and Global Environment settings).
3. **Game Level**: `~/.config/steamos_diy/games.d/*.yaml` (Per-game specific overrides).

### 12. Where can I find the logs for debugging?
We use the **System Journal**. Use the following command or check the **Logs** tab in the Control Center:
```bash
journalctl -u steamos_diy.service -f
````

---
**[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)**.