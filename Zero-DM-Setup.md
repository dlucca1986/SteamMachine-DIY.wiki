[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Logic](https://img.shields.io/badge/Logic-Systemd%20Service%20Architecture-blue.svg)](#)
[![Session](https://img.shields.io/badge/Session-PAM%20Authenticated-blue.svg)](#)

This page outlines the DM-less boot sequence and the direct GPU session handover implementation.

---

## 🏗️ 1. Graphical Target Integration
Traditional desktop environments utilize a Display Manager (DM) to reach `graphical.target`. SteamMachine-DIY bypasses this middleware:

* **Target Configuration**: The installer sets the system default to `graphical.target`.
* **Service Management**: Standard DMs (SDDM, Plasma Login Manager) are **disabled** to prevent resource contention on TTY7 or TTY1. This allows the system to remain "DM-less" while keeping the services available for manual activation if needed.

> [!IMPORTANT]
> **Plasma 6 Migration & `plasmalogin` Manager (PLM)**
>
> With the transition to Plasma 6, the ecosystem introduced `plasmalogin.service` as an alternative to traditional Display Managers.
> * **For New Users**: SteamMachine-DIY (v1.2.2+) automatically detects and disables this service to ensure a seamless boot to Gamescope.
> * **Manual Migration**: If you are switching from SDDM to the native Plasma Login Manager, ensure you update your system's active units.
>
> For detailed configuration and technical background, refer to the official [Arch Wiki: Plasma Login Manager](https://wiki.archlinux.org/title/Plasma_Login_Manager).
* **Service Binding**: The `steamos_diy.service` is linked to `/etc/systemd/system/graphical.target.wants/`, establishing it as the primary provider for the graphical session.

---

## 🚀 2. The Core Service (`steamos_diy.service`)
The `steamos_diy.service` replaces traditional Display Managers to provide a formal, supervised session environment:

* **PAM Integration**: Uses `PAMName=login` to initialize an authenticated user session, granting access to Pipewire, hardware acceleration, and mount points.
* **TTY Lockdown**: Masks `getty@tty1.service` to eliminate terminal conflicts. The service takes exclusive control of `/dev/tty1`, ensuring a flicker-free transition from the bootloader to the Gaming UI.
* **Environment Injection**: Manually manages `XDG_RUNTIME_DIR` to ensure Wayland and Gamescope operate correctly in a standalone environment.
* **Fault Tolerance**: Utilizes systemd's `Restart=always` policy with a `1.0s` delay to ensure immediate UI restoration upon session termination or crash.

---

## 🏎️ 3. Performance Optimization: Removing Plymouth
To minimize boot latency, removing Plymouth is recommended. It introduces middleware that can cause flickering between the kernel and the Gamescope compositor.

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

> [!TIP]
> With **Early KMS** enabled, the transition from BIOS to Gamescope is optimized. Removing splash screens eliminates unnecessary latency during the hand-off.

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
| Feature | Traditional DM (SDDM/GDM) | SteamMachine-DIY |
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