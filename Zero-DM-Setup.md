[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Logic](https://img.shields.io/badge/Logic-Systemd%20Service%20Architecture-blue.svg)](#)
[![Session](https://img.shields.io/badge/Session-PAM%20Authenticated-blue.svg)](#)

This page explains how SteamMachine-DIY achieves a **Display Manager-less boot**. By replacing traditional login managers (GDM/SDDM) with a dedicated systemd service, we ensure a "direct-to-GPU" experience with zero overhead and professional session handling.

---

## 🏗️ 1. The Graphical Target Integration
Traditional desktops rely on a Display Manager (DM) to reach the `graphical.target`. We bypass this by hijacking the boot flow:

* **Target Locking**: The installer sets the system default to `graphical.target`.
* **Service Hijacking**: We disable standard DMs (SDDM, GDM, LightDM, LXDM) to prevent them from seizing TTY7 or TTY1.
* **Hard Lock**: The `steamos_diy.service` is linked directly into `/etc/systemd/system/graphical.target.wants/`, ensuring it is the primary provider for the graphical session.

---

## 🚀 2. The Core Service (`steamos_diy.service`)
Instead of a fragile autologin script or a bloated Display Manager, we use a formal systemd unit for professional session supervision:

* **PAM Integration**: Using `PAMName=login` initializes a real, authenticated user session. This grants the system permission to access sound (Pipewire), hardware acceleration, and mount points without secondary login prompts.
* **Getty Masking & TTY Lockdown**: By masking `getty@tty1.service`, the installer eliminates terminal conflicts. This service takes exclusive control of `/dev/tty1`, ensuring a completely flicker-free transition from the bootloader to the Gaming UI.
* **Environment Injection**: The unit manually handles `XDG_RUNTIME_DIR`, allowing Wayland and Gamescope to function correctly in a standalone system-level environment.
* **Automatic Recovery**: If a session crashes, systemd's `Restart=always` policy, combined with a `0.1s` restart delay, ensures the UI is restored almost instantly, preventing system hangs.

---

## 🏎️ 3. Performance Optimization: Killing Plymouth
For a true "Zero Overhead" boot, we recommend **removing Plymouth**. While it provides a splash screen, it adds a redundant middleware layer that adds latency and potential flickering between the kernel and the Gamescope compositor.

### **Step 1: Cleanup Initramfs Logic**
Depending on your distribution and toolchain, perform one of the following:

#### **A. For Systems using `mkinitcpio` (Standard Arch)**
1. **Edit hooks:** `sudo nano /etc/mkinitcpio.conf` and remove `plymouth` from the `HOOKS` array.
2. **Rebuild:** `sudo mkinitcpio -P`

#### **B. For Systems using `dracut` (EndeavourOS / Modern Defaults)**
1. **Remove package:** `sudo pacman -Rs plymouth` (Dracut will automatically exclude it from the next build if it is no longer installed).
2. **Rebuild:** `sudo dracut-rebuild` (or `sudo reinstall-kernels` depending on the distro).

### **Step 2: Cleanup Bootloader Params**
You must remove the `splash` flag from your kernel command line.

#### **If using GRUB:**
1. Edit `/etc/default/grub` and remove `splash` from `GRUB_CMDLINE_LINUX_DEFAULT`.
2. Update config: `sudo grub-mkconfig -o /boot/grub/grub.cfg`

#### **If using systemd-boot:**
1. Edit your entry file in `/boot/loader/entries/*.conf` (or `/etc/kernel/cmdline`).
2. Remove the `splash` flag from the options.

> [!TIP]
> With **Early KMS** enabled, the transition from the BIOS logo to Gamescope is so fast that Plymouth actually adds unnecessary latency to the perceived boot time.

---

## 🖥️ 4. Session Handover (Steam ↔ Desktop)
The transition between Gaming Mode and Desktop Mode is managed by the **Session Switcher** logic:

* **State Management**: `session_select.py` performs an atomic update to `/var/lib/steamos_diy/next_session`, writing either `steam` or `desktop`.
* **Clean Exit**: 
    * To exit **Steam**: We send a `-shutdown` signal to the Steam client.
    * To exit **Desktop**: We trigger a logout via DBus using `qdbus6 org.kde.Shutdown /Shutdown logout`.
* **Re-Initialization**: Once the current session exits, `steamos_diy.service` detects the termination and immediately restarts, reading the new target from the state file.

---

## 🔄 5. Why this is superior
| Feature | Traditional DM (SDDM/GDM) | SteamMachine-DIY |
| :--- | :--- | :--- |
| **Resources** | High (Background GUI processes) | **Zero** (Only the active session runs) |
| **Input Lag** | Higher (Multiple compositor layers) | **Minimal** (Direct TTY/Gamescope Control) |
| **Boot Speed** | Slower (Wait for DM/Splash) | **Instant** (Parallel Service Start) |

---

## 💡 6. Post-Installation Tips

### Disable Plasma Splash Screen
For a true "Console-like" experience, it is highly recommended to disable the KDE Plasma Splash Screen after your first login:
1. Go to **System Settings** > **Colors & Themes** > **Splash Screen**.
2. Select **None** and click **Apply**.
*This prevents visual flickering during the handover between the systemd service and the Wayland compositor.*

---

## 🛡️ Security & Remote Access
* **TTY1 Isolation**: Autologin is strictly hardware-bound to TTY1 and the local seat.
* **Remote Security**: SSH and other network services remain fully protected by standard password/key authentication.

---
**[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)**.