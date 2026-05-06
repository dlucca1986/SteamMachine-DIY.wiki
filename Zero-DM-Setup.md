[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Logic](https://img.shields.io/badge/Logic-Systemd%20Service%20Architecture-blue.svg)](#)
[![Session](https://img.shields.io/badge/Session-PAM%20Authenticated-blue.svg)](#)

This page outlines the DM-less boot sequence and the direct GPU session handover implementation.

---

## 🔄 1. The Startup Sequence (Boot Flow)

The system bypasses traditional login managers to initialize the graphical environment directly:

1.  **Unit Initialization**: `systemd` triggers `steamos_diy.service` on TTY1 as part of the `graphical.target`.
2.  **Configuration Sourcing**: The launcher reads global variables from the SSoT file (`/etc/default/steamos_diy.conf`).
3.  **State Identification**: The engine queries `/var/lib/steamos_diy/next_session` to determine the target environment.
4.  **Session Execution**:
    *   **Gaming Mode**: Generates Gamescope parameters ➔ Spawns Steam ➔ Activates Watchdog.
    *   **Desktop Mode**: Spawns a native KDE Plasma session.
5.  *   **Session Transition**: `session_select.py` updates the state file and sends a termination signal to the active session. The Launcher (`session_launch.py`) detects the session exit, handles the notification delay, and terminates. Finally, `systemd` triggers an automatic **Unit Restart**.

---

## 🏗️ 2. Core Implementation

The framework achieves a "zero-footprint" boot by integrating directly into the systemd hierarchy.

### Systemd & TTY Control
*   **Targeting**: The unit is linked to `graphical.target.wants/`. Standard DMs (SDDM, PLM) are disabled to avoid resource conflicts.
*   **TTY Exclusive Access**: The service masks `getty@tty1.service` to take direct control of `/dev/tty1`, preventing login prompts from flickering during boot.
*   **PAM Authentication**: By using `PAMName=login`, the service initializes a full authenticated session, ensuring proper permissions for **Pipewire**, **DRI/GPU acceleration**, and device mounting.

### Environment & Recovery
*   **Runtime Context**: The service manages `XDG_RUNTIME_DIR` manually to support Wayland/Gamescope outside of a standard desktop environment.
*   **Fault Tolerance**: A `Restart=always` policy with a `1-second` delay ensures the session recovers automatically from crashes or unexpected terminations.

> [!IMPORTANT]
> **Plasma 6 & PLM (Plasma Login Manager)**
>
> Modern Plasma 6.x environments may use `plasmalogin.service`.
>
> The SteamMachine-DIY installer (v1.2.2+) automatically detects and disables this to ensure framework priority.
>
> Please refer to the **[Arch Wiki](https://wiki.archlinux.org/title/Plasma_Login_Manager)** for technical details.

---

## 🖥️ 3. Session Handover Mechanism

The transition between Gaming and Desktop modes is a coordinated process between the **Switcher**, the **Launcher**, and **systemd**.

* **The Switcher** (`session_select.py`): Acts as a **Passive Trigger**. It writes the next target to the state file and dispatches a shutdown command (-shutdown for Steam or a DBus logout for KDE).

* **The Launcher** (`session_launch.py`): Acts as the **Session Supervisor**. It monitors the spawned process. Once the session exits (triggered by the Switcher), the Launcher captures the exit, displays a transition message, and closes its own process.

* **The Service** (`steamos_diy.service`): Acts as the **Watchdog**. With `Restart=always` and `RestartSec=1.0s`, it detects the Launcher's exit and re-initializes the entire stack, reading the new target from the state file.

---

## 🏎️ 4. Performance Optimization: Removing Plymouth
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

## 🔄 5. Architecture Comparison
| Feature | Standard DM (SDDM/PLM) | SteamMachine-DIY |
| :--- | :--- | :--- |
| **Overhead** | Background GUI processes | Negligible (CLI-based) |
| **Input Latency** | Higher (Extra abstraction layers) | Minimal (Direct TTY Control) |
| **Boot Speed** | Slower (Sequentially waits for DM) | Instant (Parallel Service Start) |
| **Security** | Visual Login Prompt | Hardware-bound TTY Autologin |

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