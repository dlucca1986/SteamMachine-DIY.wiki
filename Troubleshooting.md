🛠️ Troubleshooting
This page helps you diagnose and fix common issues with the SteamOS Switcher. Before diving into the logs, please ensure your system is fully updated and you have restarted your computer after the installation.


🚨 Common Issues & Quick Fixes
1. The "Return to Gaming Mode" icon is missing or not working
Cause: The shortcut might not have execution permissions or was accidentally deleted.

Fix: Copy the template from the project folder and fix permissions:

cp /usr/share/steamos-switcher/GameMode.desktop ~/Desktop/
chmod +x ~/Desktop/GameMode.desktop


2. Stuck in Gaming Mode (Can't return to Desktop)
Cause: Steam might be failing to call the "Switch to Desktop" command or a process is hanging.

Fix: Open a TTY (Ctrl + Alt + F3), login, and force the switch manually:


os-session-select plasma


3. Black screen when launching Gaming Mode
Cause: Usually a conflict with the GPU driver or an unsupported refresh rate in Gamescope.

Fix: Ensure you are using the latest Mesa drivers (for AMD) or nvidia-open (for NVIDIA). You may also want to check the steamos-session-launch script to ensure the TARGET_WIDTH and HEIGHT match your monitor.

🔍 Advanced Diagnostics (Logs)
If the quick fixes don't work, we need to look under the hood. Our system tracks activity at two levels: Internal Scripts and System Journal.

1️⃣ Project Logs (Internal Logic)
Each core script maintains its own log file in /tmp/. These are the best place to check if our logic is failing.


| Script | Log Path | Primary Focus |
| :--- | :--- | :--- |
| `os-session-select` | `/tmp/os-session-select.log` | Steam shutdown and session targeting. |
| `set-sddm-session` | `/tmp/set-sddm-session.log` | SDDM config writing and NOPASSWD status. |
| `steamos-session-launch` | `/tmp/steamos-session-launch.log` | Gamescope initialization and Vulkan env. |

To watch all logs in real-time:

tail -f /tmp/*.log
