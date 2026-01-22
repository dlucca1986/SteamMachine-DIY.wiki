## 🛠️ Deep Dive:

This page provides a detailed technical breakdown of every action performed by the SteamOS Switcher installer. 


---


## 🏗️ Environment & Pre-Flight Checks:

Before applying any changes, the installer performs a comprehensive system audit:

- **Arch Linux Verification** Confirms that the operating system is Arch-based.

- **Multilib Repository**: Checks if the `[multilib]` repository is enabled in `/etc/pacman.conf`. 

    If missing, it enables it to ensure compatibility with 32-bit Vulkan drivers (Steam).

- **Hardware Detection**: Uses `lspci `to identify the GPU. This allows the installer to choose between `vulkan-radeon` (AMD) and `vulkan-intel` (Intel) automatically.


---


## 📦 Dependency Management:

The installer synchronizes the pacman databases and installs the necessary core components:

- **Compositor**: `gamescope` (the heart of Gaming Mode).

- **Performance**: `gamemode`, `mangohud`, and `lib32-mangohud`.

- **Intelligent Graphics Stack**: 

   - **AMD**: Installs `vulkan-radeon` and `lib32-vulkan-radeon` (RADV).
   - **Intel**: Installs `vulkan-intel` and `lib32-vulkan-intel` (ANV).
   - **X11 Compatibility**: `xorg-xwayland` to ensure older titles run seamlessly within the Wayland-based Gamescope environment.

- **Utility**: `mesa-utils` for hardware verification and debugging.

- **Steam Client**: Ensures the latest version of the Steam client is installed.


---


## 📂 System Directory Structure:

A dedicated directory hierarchy is created to keep the host system clean and organized:

- **System Binaries** `/usr/local/bin/`: Main binaries for the session switcher logic.

- **Compatibility Shims** `/usr/local/bin/steamos-helpers/`: A "sandbox" for compatibility scripts (Shims).

- **User Configuration** `(~/.config/steamos-diy/)`: This is where your custom resolution, HDR, and VRR settings live.

- **Steam Bridge** `/usr/bin/steamos-polkit-helpers/`: Symbolic links to ensure the Steam Client finds these helpers in the paths expected by Valve's SteamOS environment.


---


## 🔐 Privileged Access (Sudoers):

To enable seamless session switching without password prompts (matching the Steam Deck experience), a specific rule is created in: 
`/etc/sudoers.d/steamos-switcher`.

Access is strictly limited to:

- `set-sddm-session`: To dynamically update the SDDM autologin configuration.

- `steamos-session-select`: To handle the "Return to Desktop" request and session teardown.

- `os-session-select`: To orchestrate the cloud sync and cleanup process.


---


## 🖥️ SDDM & Wayland Integration:

The installer optimizes the Display Manager to handle Wayland compositors effectively:

- Generates `/etc/sddm.conf.d/10-wayland.conf`.

- Forces SDDM to run on Wayland to prevent X11 socket conflicts (e.g., `:0`).

- Configures `kwin_wayland` with the `--no-lockscreen` flag to ensure instantaneous transitions between modes.


---


## 🚀 Performance Optimization (`setcap`):

This is a critical step for gaming fluidity. The installer applies specialized Linux Capabilities to the Gamescope binary:

```Bash
sudo setcap 'cap_sys_admin,cap_sys_nice,cap_ipc_lock+ep' $(command -v gamescope)
```


- **Why?** : This allows Gamescope to enable VRR (FreeSync), set process priorities (Nice), and lock memory (IPC Lock) 
             without requiring full root privileges, ensuring minimum input latency and maximum stability.


---


## 🎭 Compatibility Shims Deployment:

Finally, "bridge" scripts are deployed to emulate the SteamOS environment and satisfy Steam Client requirements:

- `jupiter-biosupdate`: Responds "OK" to firmware/BIOS checks.

- `steamos-update`: Simulates successful OTA update checks.

- `steamos-set-timezone`: Intercepts UI localization requests to prevent settings errors.


---


## 🛡️ Safety & Reversibility:

 - **Safety Watchdog**: During the first **5 seconds**... triggers a **Naked Recovery** (native resolution) if a crash occurs.

 - **Pacman Hook**: A hook is installed in `/etc/pacman.d/hooks/` to automatically re-apply performance capabilities whenever gamescope is updated by the system.

- **Uninstaller**: Every file created can be removed. The project operates exclusively in `/usr/local/`, `/etc/sddm.conf.d/`, and user home directories, never overwriting core system files.

---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki) :