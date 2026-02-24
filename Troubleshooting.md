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

---

## 🛡️ 2. Advanced Debugging Tools

| Command | Purpose |
| :--- | :--- |
| `sudo fuser -v /dev/dri/card*` | Identify which process is currently locking the GPU. |
| `cat /sys/class/drm/*/modes` | List all resolutions natively detected by the Kernel (DRM). |
| `vulkaninfo --summary` | Verify that the Vulkan stack (Mesa/NVK) is operational. |
| `python3 -m py_compile script.py` | Check for syntax errors in the core logic after a manual edit. |

---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)