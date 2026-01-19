### 🛠️ Deep Dive: The Installer Workflow [install.sh]

This page provides a detailed technical breakdown of every action performed by the SteamOS Switcher installer. 

The entire process is designed to be secure, and non-intrusive.


---


## 🏗️ Environment & Pre-Flight Checks:

Before applying any changes, the installer performs a comprehensive system audit:

- **Arch Linux Verification** Confirms that the operating system is Arch-based.

- **Multilib Repository**: Checks if the `[multilib]` repository is enabled in `/etc/pacman.conf`. 

    If missing, it enables it to ensure compatibility with 32-bit Vulkan drivers (Steam).

- **Hardware Detection**: Detects AMD GPUs to ensure that vulkan-radeon drivers are prioritized and correctly configured.


---


## 📦 Dependency Management:

The installer synchronizes the pacman databases and installs the necessary core components:

- **Compositor**: `gamescope` (the heart of Gaming Mode).

- **Performance**: `gamemode`, `mangohud`, and `lib32-mangohud`.

- **Graphics Stack**: Vulkan drivers (`vulkan-radeon`) and ICD loaders (both 32 and 64-bit).

- **Steam Client**: Ensures the latest version of the Steam client is installed.


---


## 📂 System Directory Structure:

A dedicated directory hierarchy is created to keep the host system clean and organized:

- `/usr/local/bin/`: Main binaries for the session switcher logic.

- `/usr/local/bin/steamos-helpers/`: A "sandbox" for compatibility scripts (Shims).

- `/usr/bin/steamos-helpers/`: Symbolic links to ensure the Steam Client finds these helpers in the paths expected by Valve's SteamOS environment.


---


## 🔐 4. Privileged Access (Sudoers):

To enable seamless session switching without password prompts (matching the Steam Deck experience), a specific rule is created in: 
`/etc/sudoers.d/steamos-switcher`.

Access is strictly limited to:

- `set-sddm-session`: To dynamically update the SDDM autologin configuration.

- `steamos-session-select`: To handle the "Return to Desktop" request and session teardown.


---



## 🖥️ 5. SDDM & Wayland Integration:

The installer optimizes the Display Manager to handle Wayland compositors effectively:

- Generates `/etc/sddm.conf.d/10-wayland.conf`.

- Forces SDDM to run on Wayland to prevent X11 socket conflicts (e.g., `:0`).

- Configures `kwin_wayland` with the `--no-lockscreen` flag to ensure instantaneous transitions between modes.


---


## 🚀 6. Performance Optimization (`setcap`):

This is a critical step for gaming fluidity. The installer applies specialized Linux Capabilities to the Gamescope binary:

```Bash
sudo setcap 'cap_sys_admin,cap_sys_nice,cap_ipc_lock+ep' $(command -v gamescope)
```


- **Why?** : This allows Gamescope to enable VRR (FreeSync), set process priorities (Nice), and lock memory (IPC Lock) 
             without requiring full root privileges, ensuring minimum input latency and maximum stability.


---


## 🎭 Compatibility Shims Deployment:

Finally, "bridge" scripts are deployed to emulate the SteamOS environment and satisfy Steam Client requirements:

`jupiter-biosupdate`: Responds "OK" to firmware/BIOS checks.

`steamos-update`: Simulates successful OTA update checks.

`steamos-set-timezone`: Intercepts UI localization requests to prevent settings errors.


---


## 🛡️ Safety & Reversibility:

Every file created can be instantly removed using the included uninstaller. 
This project never overwrites original system binaries; it operates exclusively within `local` folders or through isolated configuration files in `.d/` directories.


---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamOS-Like-Session-Switcher-for-Linux-Desktop/wiki) :