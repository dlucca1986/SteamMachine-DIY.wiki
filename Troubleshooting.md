[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Log-System](https://img.shields.io/badge/Logs-Systemd%20Journal-blue.svg)](#)
[![Status](https://img.shields.io/badge/Status-Diagnostic%20Active-success.svg)](#)


This page provides a comprehensive guide to monitoring and debugging the **SteamMachine-DIY** architecture. It covers the transition to systemd-journald logging, advanced hardware diagnostic tools, and a set of specialized terminal aliases for power users.

---

## 🔍 1. Understanding the System Journal

Everything is captured by the **systemd-journald** service. The Python logic uses a hierarchical logging system (`qlog`) that injects specific tags into the journal.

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
# =============================================================================
# SteamMachine-DIY - Diagnostic Aliases
# =============================================================================

# --- 📝 JOURNAL MONITORING ---
# Monitor project activity in real-time (logs from steamos_diy.service)
alias sdy-logs='journalctl -u steamos_diy.service -f -n 100'

# Display only critical errors recorded by the service
alias sdy-errors='journalctl -u steamos_diy.service --priority=3'

# --- 🚀 SESSION MANAGEMENT ---
# Switch session using the official dispatcher (handles KDE logout & Steam shutdown)
alias sdy-mode-desktop='python3 /usr/local/lib/steamos_diy/session_select.py desktop'
alias sdy-mode-game='python3 /usr/local/lib/steamos_diy/session_select.py steam'

# --- 🛠️ EMERGENCY & RESET ---
# Check if Gamescope or Steam processes are currently active
alias sdy-status='pgrep -a gamescope || pgrep -a steam || echo "No gaming session active."'

# Force terminate the session (session_launch.py watchdog will attempt recovery)
alias sdy-kill='pkill -9 gamescope && pkill -9 steam'

# Hardware GPU Reset (use if the screen is frozen or black)
alias sdy-gpu-fix='sudo fuser -k /dev/dri/card*'

# Restart the entire systemd service unit
alias sdy-restart='sudo systemctl restart steamos_diy.service'
```

---
**[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)**.