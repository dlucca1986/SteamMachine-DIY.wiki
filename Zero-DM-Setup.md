# 🛰️ Boot Sequence & Systemd Architecture

[![Version](https://img.shields.io/badge/Version-1.5.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![Logic](https://img.shields.io/badge/Logic-Systemd%20Service%20Architecture-blue.svg)](#)

This page explains how SteamMachine-DIY achieves a **Display Manager-less boot**. By replacing traditional login managers (GDM/SDDM) with a dedicated systemd service, we ensure a "direct-to-GPU" experience with zero overhead.

---

## 🏗️ 1. The Graphical Target Integration
Traditional desktops rely on a Display Manager (DM) to reach the `graphical.target`. We bypass this by hijacking the boot flow:

* **Target Locking**: The installer sets the system default to `graphical.target`.
* **Service Hijacking**: We disable standard DMs (SDDM, GDM, LightDM) to prevent them from seizing TTY7 or TTY1.
* **Hard Lock**: The `steamos_diy.service` is linked directly into `/etc/systemd/system/graphical.target.wants/`, ensuring it is the primary provider for the graphical session.

---

## 🚀 2. The Core Service (`steamos_diy.service`)
Instead of a fragile autologin script, we use a formal systemd unit for professional session supervision:

* **PAM Integration**: Using `PAMName=login` initializes a real, authenticated user session. This grants the system permission to access sound (Pipewire), hardware acceleration, and mount points without secondary login prompts.
* **TTY Exclusive Control**: The service takes control of `/dev/tty1`, suppressing blinking cursors or kernel logs during the transition to Gamescope.
* **Automatic Recovery**: If a session crashes, systemd's `Restart=always` policy attempts to restore the UI within 2 seconds.

---

## 🏎️ 3. Performance Optimization: Killing Plymouth
For a true "Zero Overhead" boot, we recommend **removing Plymouth**. While it provides a splash screen, it adds complexity and potential flickering between the kernel and Gamescope.

**How to disable/remove Plymouth:**
1. **Remove the package:** `sudo pacman -Rs plymouth`
2. **Clean Hooks:** Remove `plymouth` from the `HOOKS` array in `/etc/mkinitcpio.conf`.
3. **Update Initramfs:** Run `sudo mkinitcpio -P`.
4. **Clean Kernel Params:** Remove the `splash` flag from your bootloader configuration.

> [!TIP]
> With **Early KMS** enabled, the transition from the BIOS logo to Gamescope is so fast that Plymouth actually adds unnecessary latency to the perceived boot time.

---

## 🖥️ 4. Session Handover (Steam ↔ Desktop)
The transition between Gaming Mode and Desktop Mode is managed by the **Session Switcher** logic:

* **State Management**: `session_select.py` performs an atomic update to `/var/lib/steamos_diy/next_session`, writing either `steam` or `desktop`.
* **Clean Exit**: 
    * To exit **Steam**: We send a `-shutdown` signal to the Steam client.
    * To exit **Desktop**: We trigger a logout via DBus using `qdbus6 org.kde.Shutdown /Shutdown logout`.
* **Re-Initialization**: Once the current session exits, `steamos_diy.service` (managed by systemd) detects the termination and immediately restarts, reading the new target from the state file.

---

## 🔄 5. Why this is superior
| Feature | Traditional DM (SDDM/GDM) | SteamMachine-DIY |
| :--- | :--- | :--- |
| **Resources** | High (Background GUI processes) | **Zero** (Only the active session runs) |
| **Input Lag** | Higher (Multiple compositor layers) | **Minimal** (Direct TTY/Gamescope Control) |
| **Boot Speed** | Slower (Wait for DM/Splash) | **Instant** (Parallel Service Start) |

---

## 6.💡 Post-Installation Tips

### Disable Splash Screen
For a true "Console-like" experience and faster boot times, it is highly recommended to disable the KDE Plasma Splash Screen dopo il primo login:
1. Go to **System Settings** > **Colors & Themes** > **Splash Screen**.
2. Select **None** and click **Apply**.
*This prevents visual flickering during the handover between the systemd service and the Wayland compositor.*

---

## 🛡️ Security & Remote Access
* **TTY1 Isolation**: Autologin is strictly hardware-bound to TTY1 and the local seat.
* **Remote Security**: SSH and other network services remain fully protected by standard password/key authentication.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)