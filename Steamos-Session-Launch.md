## 🚀 steamos-session-launch: The 

steamos-session-launch is the intelligent orchestrator of your gaming session. Its job is to launch Steam within Gamescope, ensuring that the session always starts, regardless of user configuration errors or hardware limitations.

## 🛠️ What does it do?
The script manages the transition between the Desktop (KDE/GNOME) and the Gaming Mode. Its main functions are:

Configuration Loading: It reads your preferences from the config file.

Intelligent Validation: It "scrubs" parameters to prevent software conflicts.

Hardware Awareness: It automatically adapts to the actual physical resolution of your monitor.

Auto-Recovery (Watchdog): If the session crashes, it restores the system in Safe Mode.

## 🧠 How it Works (The 3 Layers of Security)
The launcher doesn't just run a command; it performs a cascaded safety check:

1. Layer: Argument Scrubbing
Inspired by the ScopeBuddy logic, if you manually enter flags in CUSTOM_ARGS that are known to break a standalone session (such as --steam or -e), the script removes them silently. This ensures Gamescope doesn't receive redundant instructions that would cause an immediate failure.

2. Layer: Hardware Awareness
The script directly queries the Linux kernel (/sys/class/drm/) to determine the maximum physical resolution of your screen.

Example: If you set 4K in the config file but connect the PC to a 1080p monitor (or your mini-laptop’s 720p panel), the script corrects the values before launching to prevent a "No Signal" or "Out of Range" black screen.

3. Layer: The Watchdog (Heartbeat Monitor)
After launching, the script monitors the process for 3 seconds. If Gamescope dies during this interval, the script recognizes that the video parameters were incompatible, renames the corrupted config file to .broken, and launches an emergency session.

📂 The README_PARAMETERS.txt File
Inside the ~/.config/steamos-diy/ folder, users will find this quick guide for customization:


===========================================================
STEAM MACHINE DIY - PARAMETERS GUIDE
===========================================================

You can modify the 'config' file with the following values:

BASE VALUES:
- TARGET_WIDTH:  Horizontal resolution (e.g., 1920, 1280, 2560)
- TARGET_HEIGHT: Vertical resolution (e.g., 1080, 720, 1440)
- REFRESH_RATE:  Frequency in Hz (e.g., 60, 120, 144)

TOGGLES (1 = On, 0 = Off):
- ENABLE_HDR:      Enable HDR (Requires compatible monitor)
- ENABLE_VRR:      Enable Variable Refresh Rate (FreeSync/G-Sync)
- ENABLE_MANGOAPP: Enable the Steam performance overlay

POWER USERS:
- CUSTOM_ARGS: Insert additional Gamescope flags within quotes.
  Example: CUSTOM_ARGS="--upscaler fsr --fsr-sharpness 5"

NOTE: In case of a critical error, the file will be renamed to 'config.broken'
and the system will start at 720p/60Hz to allow you to fix the parameters.



<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="22" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">🔄 Execution Scenarios</h2>
Scenario | What happens? | Launcher Action
-- | -- | --
Normal Boot | User set correct values. | Steam starts normally with the chosen parameters.
Syntax Error | Missing a quote or = in config. | Script detects the error and loads "Safe Defaults" (1080p/60Hz).
Small Monitor | 1080p set on a 720p screen. | Script corrects the value to 720p before starting.
Driver Crash | Video driver cannot handle the Hz/Res. | After 3 seconds, the script triggers Safe Mode (720p/60Hz).

</body></html><!--EndFragment-->
</body>
</html>



📂 Logs and Debugging
If anything goes wrong, you can always check the log file: cat /tmp/gamescope-session.log This file records all steps, including "scrubbed" flags and hardware corrections.
