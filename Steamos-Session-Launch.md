## 🚀 Steamos-Session-Launch

This document describes the technical logic, safety mechanisms, and configuration options of the `steamos-session-launch` script, which serves as the primary entry point for the SteamMachine-DIY gaming session.

`steamos-session-launch` is the intelligent orchestrator of your gaming experience. 

Its primary job is to initialize Gamescope and launch Steam, ensuring the session remains resilient against configuration errors or hardware mismatches.


---


## 🛠️ Core Functions

The script launch the Gaming Mode Session. Its main functions are:

- **Configuration Loading:** Dynamically imports user preferences from `~/.config/steamos-diy/config`.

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
After launching, the script monitors the process for 5 seconds. If Gamescope dies during this interval, the script recognizes that the video parameters were incompatible, renames the corrupted config file to `.broken`, and launches an emergency session.


---


## 📂 The README_PARAMETERS.txt File
Inside the ~/.config/steamos-diy/ folder, users will find this quick guide for customization:


```
===========================================================
           STEAM MACHINE DIY - PARAMETERS GUIDE
===========================================================

You can modify the 'config' file with the following values:

BASE VALUES:
- TARGET_WIDTH     : Horizontal resolution (e.g., 1920, 1280)
- TARGET_HEIGHT    : Vertical resolution (e.g., 1080, 720)
- REFRESH_RATE     : Frequency in Hz (e.g., 60, 120, 144)

TOGGLES (1 = On, 0 = Off):
- ENABLE_HDR       : Enable HDR (Requires compatible monitor)
- ENABLE_VRR       : Enable Variable Refresh Rate
- ENABLE_MANGOAPP  : Enable the Steam performance overlay

POWER USERS:
- CUSTOM_ARGS      : Additional Gamescope flags (e.g., "--upscaler fsr")

-----------------------------------------------------------
SAFETY WATCHDOG:
In case of a crash, the file will be renamed to 'config.broken'.
The system will trigger a "Naked Recovery" session using 
native hardware negotiation to ensure you can always 
return to the UI.

LOGS: Check /tmp/steamos-diy.log for session diagnostics.
===========================================================
```


---


## 🔄 Execution Scenarios

| Scenario | What happens? | Launcher Action |
| :--- | :--- | :--- |
| **Normal Boot** | User set correct values. | Steam starts normally with the chosen parameters. |
| **Syntax Error** | Missing a quote or `=` in config. | Script detects the error and loads **"Safe Defaults"** (1080p/60Hz). |
| **Hardware Limit** | Target resolution exceeds the physical monitor limits. | Script queries the DRM interface and scales down to the maximum supported resolution. |
| **Critical Crash** | Video driver cannot handle the Hz/Res. | **Watchdog ** triggers Naked Recovery: renames config to `.broken `and launches a pure session with native hardware negotiation.. |


---


## 📂 Logs and Debugging

If anything goes wrong, you can always check the log file: 

`cat /tmp/steamos-diy.log `

This file records all steps, including "scrubbed" flags and hardware corrections.

 - 💡 **Tip**: If your session starts in "Safe Mode" (low resolution), check your config folder. If you see a `config.broken` file, it means your previous settings caused a crash. Open it to find the error, fix it, and rename it back to `config `to try again.


---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki) :