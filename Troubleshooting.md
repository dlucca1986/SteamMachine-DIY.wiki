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
| `[STEAM]` | `sdy.py` / `launch `| Final Gamescope command assembly and Steam Client execution. |
| `[SYSTEM]` | `session_launch.py` | Termination signals (SIGTERM/SIGINT) and cleanup operations. |
| `[ERROR]` | Global| Critical failures, binary missing, or YAML syntax errors. |

---

## 🛡️ 2. Advanced Debugging Tools

| Command | Purpose |
| :--- | :--- |
| `journalctl -u steamos-diy` | View logs specifically from the systemd service. |
| `sudo fuser -v /dev/dri/card*` | Identify which process is currently locking the GPU. |
| `cat /sys/class/drm/*/modes` | List all resolutions natively detected by the Kernel (DRM). |
| `vulkaninfo --summary` | Verify that the Vulkan stack (Mesa/NVK) is operational. |
| `python3 -m py_compile script.py` | Check for syntax errors in the core logic after a manual edit. |
| `pkexec journalctl --rotate` | Manually rotate and cleanup system logs via Control Center logic. |

---

## 💡 3. Diagnostic Aliases (Terminal Power-User)
Add these to your `~/.bashrc` to control the architecture. These commands interact directly with the **Journal** and the **Next Session logic**.

```
# --- 📝 JOURNAL MONITORING ---
# Monitor all project activity in real-time
alias sdy-logs='journalctl -f -n 100 | grep -E "CORE:|STEAM:|SYSTEM:|ERROR:"'

# View only critical errors from the last 24 hours
alias sdy-errors='journalctl --since "24h" | grep "ERROR:"'

# --- 🚀 SESSION MANAGEMENT ---
# Force a clean switch to Desktop (KDE)
alias sdy-mode-desktop='python3 /usr/local/lib/steamos_diy/session_select.py desktop'

# Force a clean switch to Steam (Game Mode)
alias sdy-mode-game='python3 /usr/local/lib/steamos_diy/session_select.py steam'

# --- 🛠️ EMERGENCY & RESET ---
# Check if Gamescope is actually locking the GPU
alias sdy-status='pgrep -l gamescope || echo "Gamescope is not running"'

# Kill current session (The Launcher Watchdog will try to recover)
alias sdy-kill='pkill -9 gamescope && pkill -9 steam'

# Force-release the GPU if the screen is frozen
alias sdy-gpu-fix='sudo fuser -k /dev/dri/card*'
```

---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)