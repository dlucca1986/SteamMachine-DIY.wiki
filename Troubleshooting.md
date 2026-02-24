[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Drivers](https://img.shields.io/badge/Drivers-Full%20Open--Source-orange.svg)](#)

---

## 🔍 1. Understanding the Session Log

With the **Zero-DM** architecture, every event is captured in a centralized, user-accessible log file. 
Under the Python engine, logs are more granular and follow a strict tagging system.

**Path:** `~/.config/steamos_diy/session.log`

| Tag | Source Script | Purpose |
| :--- | :--- | :--- |
| `[CORE]` | `session_launch.py` | Initialization, SSOT loading, and YAML parsing status. |
| `[STEAM]` | `session_launch.py` | Shows the final assembled Gamescope command and Steam UI status. |
| `[STEAM]` | `sdy.py` | Records game identification (AppID) and applied YAML overrides. |
| `[SYSTEM]` | `session_launch.py` | Termination signals (SIGTERM/SIGINT) and cleanup operations. |
| `[ERROR]` | Multiple | Critical failures, YAML syntax errors, or binary missing (e.g., Gamescope not found). |

> [!TIP]
> **Real-time Monitoring**: You can view these logs directly within the **Control Center Dashboard** under the "Session Logs" tab with automatic scrolling.

---

## 💡 2. Diagnostic Aliases (Terminal Power-User)

Add these to your `~/.bashrc` to control the Python architecture from any terminal. These aliases are pre-configured to work with the new file structure.

```bash
# --- 📝 LOG MONITORING ---
# Monitor the session log in real-time
alias sdy-logs='tail -f ~/.config/steamos_diy/session.log'

# Filter only for errors and warnings
alias sdy-errors='grep -E "\[ERROR\]|\[WARN\]" ~/.config/steamos_diy/session.log | tail -n 50'

# --- 🚀 SESSION MANAGEMENT ---
# Check if Gamescope or Plasma is currently running
alias sdy-status='pgrep -l gamescope || pgrep -l plasma || echo "No session active"'

# Kill the current session (Watchdog will trigger recovery)
alias sdy-kill='pkill -9 gamescope && pkill -9 steam'

# --- 🛠️ EMERGENCY & RESET ---
# Force-release the GPU if the screen is frozen
alias sdy-gpu-fix='sudo fuser -k /dev/dri/card*'

# Clean up stale Wayland sockets
alias sdy-clean-wayland='rm -f /run/user/$(id -u)/wayland-0*'

# --- 🔄 QUICK SWITCH (Python Logic) ---
# Set next boot to Steam and restart
alias sdy-mode-game='echo "steam" > ~/.config/steamos_diy/next_session && sdy-kill'

# Set next boot to Desktop and restart
alias sdy-mode-desktop='echo "desktop" > ~/.config/steamos_diy/next_session && sdy-kill'
```

---

## 🛡️ 3. Advanced Debugging Tools

| Command | Purpose |
| :--- | :--- |
| `sudo fuser -v /dev/dri/card*` | Identify which process is currently locking the GPU. |
| `cat /sys/class/drm/*/modes` | List all resolutions natively detected by the Kernel (DRM). |
| `vulkaninfo --summary` | Verify that the Vulkan stack (Mesa/NVK) is operational. |
| `python3 -m py_compile script.py` | Check for syntax errors in the core logic after a manual edit. |

---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)