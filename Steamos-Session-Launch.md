## 🚀 Steamos-Session-Launch

This document describes the technical logic, safety mechanisms, and configuration options of the `steamos-session-launch` script, which serves as the primary entry point for the SteamMachine-DIY gaming session.

`steamos-session-launch` is the intelligent orchestrator of your gaming experience. 

Its primary job is to initialize Gamescope and launch Steam, ensuring the session remains resilient against configuration errors or hardware mismatches.


---


## 🛠️ Core Functions

The script launch the Gaming Mode Session. Its main functions are:

- **Configuration Loading:** Dynamically imports user preferences from the local config file.

- **Intelligent Validation:** "Scrubs" input parameters to prevent software-level conflicts.

- **Hardware Awareness:** Queries the kernel to adapt to the monitor's physical limits.

- **Watchdog Recovery:** Monitors session health and triggers an automatic rollback if a crash occurs.


---


## 🧠 The 3 Layers of Security

The launcher doesn't just run a command; it performs a cascaded safety check to prevent the dreaded "Black Screen" or TTY lockout:


- ### **Layer: Argument Scrubbing**
If you manually enter flags in `CUSTOM_ARGS` that are known to break a standalone session (such as `--steam` or `-e`), the script removes them silently. This ensures Gamescope doesn't receive redundant instructions that would cause an immediate failure.

- ### **Layer: Hardware Awareness**
The script directly queries the Linux kernel (`/sys/class/drm/`) to determine the maximum physical resolution of your screen.

  - **Example**: If you set 4K in the config file but connect the PC to a 1080p monitor (or your mini-laptop’s 720p panel), the script corrects the values before launching to prevent a "No Signal" or "Out of Range" black screen.

- ### **Layer: The Watchdog (Heartbeat Monitor)**
After launching, the script monitors the process for 3 seconds. If Gamescope dies during this interval, the script recognizes that the video parameters were incompatible, renames the corrupted config file to `.broken`, and launches an emergency session.


---


## 📂 The README_PARAMETERS.txt File
Inside the ~/.config/steamos-diy/ folder, users will find this quick guide for customization:


```
===========================================================
           STEAM MACHINE DIY - PARAMETERS GUIDE
===========================================================

You can modify the 'config' file with the following values:

BASE VALUES:
- TARGET_WIDTH     : Horizontal resolution (e.g., 1920, 1280, 2560)
- TARGET_HEIGHT    : Vertical resolution (e.g., 1080, 720, 1440)
- REFRESH_RATE     : Frequency in Hz (e.g., 60, 120, 144)

TOGGLES (1 = On, 0 = Off):
- ENABLE_HDR       : Enable HDR (Requires compatible monitor)
- ENABLE_VRR       : Enable Variable Refresh Rate (FreeSync/G-Sync)
- ENABLE_MANGOAPP  : Enable the Steam performance overlay

POWER USERS:
- CUSTOM_ARGS      : Insert additional Gamescope flags within quotes.
                     Example: CUSTOM_ARGS="--upscaler fsr --fsr-sharpness 5"

-----------------------------------------------------------
NOTE: In case of a critical error, the file will be renamed 
to 'config.broken' and the system will start at 720p/60Hz 
to allow you to fix the parameters.
===========================================================
```


---


## 🔄 Execution Scenarios

| Scenario | What happens? | Launcher Action |
| :--- | :--- | :--- |
| **Normal Boot** | User set correct values. | Steam starts normally with the chosen parameters. |
| **Syntax Error** | Missing a quote or `=` in config. | Script detects the error and loads "Safe Defaults" (1080p/60Hz). |
| **Small Monitor** | 1080p set on a 720p screen. | Script corrects the value to 720p before starting. |
| **Driver Crash** | Video driver cannot handle the Hz/Res. | After 3 seconds, the script triggers **Safe Mode** (720p/60Hz). |


---


## 📂 Logs and Debugging

If anything goes wrong, you can always check the log file: 

`cat /tmp/gamescope-session.log `

This file records all steps, including "scrubbed" flags and hardware corrections.


---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki) :