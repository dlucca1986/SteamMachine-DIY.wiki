[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Logic](https://img.shields.io/badge/Logic-Systemd%20Service%20Architecture-blue.svg)](#)
[![Session](https://img.shields.io/badge/Session-PAM%20Authenticated-blue.svg)](#)

This page outlines the DM-less boot sequence and the direct GPU session handover implementation.

---

## 🏗️ 1. Graphical Target Integration
The framework replaces traditional Display Managers (DM) by integrating a dedicated service directly into the boot sequence.

* **Target Configuration**: The system default is set to `graphical.target`, with standard DMs (e.g., SDDM, Plasma Login Manager) disabled to prevent resource contention.
* **Core Service** (`steamos_diy.service`): This unit acts as the primary session provider, linked to `graphical.target.wants`/ to manage the TTY1 lifecycle.
* **PAM Integration**: Uses `PAMName=login` to initialize an authenticated user session, granting access to Pipewire, hardware acceleration, and mount points.
* **TTY Control**: The service masks `getty@tty1.service` to take exclusive control of `/dev/tty1`, ensuring a direct transition to the graphical environment.

> [!IMPORTANT]
> **Plasma 6.x Migration to Plasma Login Manager (PLM)**
>
> With the transition to Plasma 6, the ecosystem introduced `plasmalogin.service` as an alternative to traditional Display Managers (SDDM).
> * **For New Users**: SteamMachine-DIY Installer (v1.2.2+) automatically detects and disables this service.
>
> For technical background, please refer to the official: **[Arch Wiki: Plasma Login Manager](https://wiki.archlinux.org/title/Plasma_Login_Manager)**.

---

## 🚀 2. Operational Environment
The `steamos_diy.service` establishes the necessary environment for standalone Wayland execution:

* **Environment Management**: Explicitly handles `XDG_RUNTIME_DIR` to ensure Gamescope and Wayland functionality outside of a standard desktop session.
* **Fault Tolerance**: Implements a `Restart=always` policy with a `1.0s` delay for automatic session restoration upon termination or crash.

---

## 🏎️ 3. Performance Optimization: Removing Plymouth
To minimize boot latency, removing Plymouth is recommended.

### **Step 1: Initramfs Configuration**

#### **A. Systems using `mkinitcpio` (Standard Arch)**
1. Edit `/etc/mkinitcpio.conf` and remove `plymouth` from the `HOOKS` array.
2. Rebuild: `sudo mkinitcpio -P`

#### **B. Systems using `dracut` (EndeavourOS / Modern Defaults)**
1. Remove package: `sudo pacman -Rs plymouth`.
2. Rebuild: `sudo dracut-rebuild` (or `sudo reinstall-kernels`).

### **Step 2: Bootloader Parameters**
Remove the `splash` flag from the kernel command line.

#### **If using GRUB:**
1. Edit `/etc/default/grub` and remove `splash` from `GRUB_CMDLINE_LINUX_DEFAULT`.
2. Update config: `sudo grub-mkconfig -o /boot/grub/grub.cfg`.

#### **If using systemd-boot:**
1. Edit the entry file in `/boot/loader/entries/*.conf` (or `/etc/kernel/cmdline`).
2. Remove `splash` from the `options` line.
3. Run `sudo reinstall-kernels`.

---

## 🖥️ 4. Session Handover (Steam ↔ Desktop)
The transition logic is managed via `session_select.py`:

* **State Persistence**: Performs an atomic update to `/var/lib/steamos_diy/next_session`.
* **Session Termination**:
    * **Steam**: Sends a `-shutdown` signal to the Steam client.
    * **Desktop**: Triggers a logout via DBus: `qdbus6 org.kde.Shutdown /Shutdown logout`.
* **Re-Initialization**: Upon session exit, `steamos_diy.service` detects termination and restarts, reading the target from the state file.

---

## 🔄 5. Architecture Comparison
| Feature | Traditional DM (SDDM/PLM) | SteamMachine-DIY |
| :--- | :--- | :--- |
| **Resources** | Background GUI processes | Negligible |
| **Input Latency** | Higher (Multiple layers) | Minimal (Direct TTY Control) |
| **Boot Speed** | Slower (Wait for DM/Splash) | Instant (Parallel Service Start) |

---

## 💡 6. Post-Installation Tips
### Disable Plasma Splash Screen
To prevent visual artifacts during the handover to the Wayland compositor:
1. Navigate to **System Settings** > **Colors & Themes** > **Splash Screen**.
2. Select **None** and click **Apply**.

---

## 🛡️ Security & Remote Access
* **Isolation**: Autologin is strictly hardware-bound to TTY1 and the local seat.
* **Remote Access**: SSH and other network services remain fully protected by standard authentication protocols.

---
**[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)**.