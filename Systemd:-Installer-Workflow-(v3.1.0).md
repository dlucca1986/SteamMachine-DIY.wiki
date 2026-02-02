# 🛠️ Installer Workflow: SteamOS-DIY v3.1.1

> This page describes the architecture and the sequence of operations performed by the **Master Installer**.
>
> The script transforms a standard Arch Linux or EndeavourOS installation into an optimized Steam Machine, utilizing a **Zero-DM** (No Display Manager) and **Systemd-Agnostic** approach, ensuring the system is exclusively optimized for gaming by booting directly into TTY1.

---

## 🏗️ Architectural Overview
The installer does more than just copy files; it reconfigures low-level system privileges to allow `gamescope` to manage video hardware and execution priorities without the need for a traditional desktop environment.

---

## 🛰️ Installation Sequence

### 1. Pre-Flight & Dependency Check
The script identifies the real user (even when launched with `sudo`) and verifies the hardware.
* **Multilib**: Enables the `[multilib]` repository if necessary (vital for Steam and 32-bit drivers).
* **Hardware Detection**: Detects AMD or Intel GPUs via `lspci` and installs the respective Vulkan drivers (`vulkan-radeon` or `vulkan-intel`).
* **Core Stack**: Installs the critical toolset: `steam`, `gamescope`, `mangohud`, `gamemode`, and Python dependencies for the Control Center.

### 2. Agnostic Core Deployment
Files are moved from the repository to their system destinations:
* **Binaries**: Core scripts and helpers are installed in `/usr/local/bin`.
* **Systemd Units**: "Template" services (`@.service`) are installed. This allows the system to function for any specified user without hardcoded files.
* **TTY1 Autologin**: Creates a drop-in for `getty@tty1` that forces automatic user login, bypassing the password prompt on the primary console.

### 3. Environment & Zero-DM Logic
This is the "deep configuration" phase:
* **User Groups**: The user is added to critical groups such as `video`, `render`, and `input`. Without these, Gamescope cannot access the GPU directly from the TTY.
* **Global Identity**: Generates `/etc/default/steamos-diy`, the "brain" that tells all scripts who the target user is and where logs are located.
* **DM Suppression**: If detected, SDDM, GDM, or LightDM are disabled. This prevents the Display Manager from trying to "steal" the GPU from TTY1 during boot.

### 4. Security & Persistence
* **Sudoers**: Configures permissions to allow Steam and helpers to perform privileged tasks without asking for a password.
* **Pacman Hook**: Installs a hook in `/etc/pacman.d/hooks/`. This is vital: every time Arch updates the `gamescope` package, the hook automatically reapplies the `capabilities` (`cap_sys_admin`, etc.), ensuring the micro-compositor never loses its low-latency permissions.
* **Symlinks**: Creates compatibility links to emulate the original SteamOS environment, allowing Steam to locate "Polkit Helpers."

### 5. Final Activation
* **Daemon Reload**: Notifies Systemd of the new services.
* **Service Enable**: Activates the specific Gamemode service for the user.
* **Setcap**: Immediately applies permissions to Gamescope to allow instant use without a reboot.

---

## 📁 Critical File Destinations

| Repo Source | System Destination | Function |
| :--- | :--- | :--- |
| `usr/local/bin/` | `/usr/local/bin/` | Session scripts and Control Center |
| `etc/systemd/system/` | `/etc/systemd/system/` | Steam/Desktop boot services |
| `etc/sudoers.d/` | `/etc/sudoers.d/` | Non-interactive privilege elevation |
| `etc/default/` | `/etc/default/` | Global environment variables |

---

## 🛠️ Post-Installation Maintenance
In case of issues, the user can consult the centralized log:
`tail -f /var/log/steamos-diy.log`

To uninstall and restore the system to its original state (including restoring the Display Manager), use the `uninstall.sh` script.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)