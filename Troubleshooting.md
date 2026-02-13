[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 🔍 1. Understanding the Session Log (The Source of Truth)

With the **Zero-DM** architecture, everything is captured in a single, user-accessible log file.

**Log Path:** `~/.config/steamOs/session.log`

| Tag | Phase | Description |
| :--- | :--- | :--- |
| `[INIT]` | **Identity** | Environment detection (UID, User, Paths). |
| `[CONFIG]` | **Hardware** | DRM detection and resolution selection from `/etc/default/steamos-diy`. |
| `[LAUNCH]` | **Execution** | The exact `gamescope` command string sent to the GPU. |
| `[CRITICAL]`| **Recovery** | Watchdog triggers and Safe Mode attempts after boot failures. |
| `[STEAM_ERR]`| **Internal** | Application-level errors extracted from Steam via the `sdy` wrapper. |

> [!TIP]
> You can see these logs without a terminal by visiting the **Session Logs** tab in the Control Center Dashboard.

---

## 💡 2. Diagnostic Aliases (Terminal Power-User)
Copy these into your ~/.bashrc to have full control over the Zero-DM architecture from any terminal (including the one in the Control Center).

```ini
# Monitor the session log in real-time
alias sdy-logs='tail -f ~/.config/steamOs/session.log'

# Monitor ONLY Steam errors (via sdy)
alias sdy-steam='tail -f ~/.config/steamOs/session.log | grep "\[STEAM_ERR\]"'

# Show last 50 critical errors
alias sdy-errors='grep -E "\[CRITICAL\]|\[STEAM_ERR\]" ~/.config/steamOs/session.log | tail -n 50'

# --- 🚀 SESSION MANAGEMENT ---
# Check if Gamescope is actually running
alias sdy-status='pgrep -l gamescope || echo "Steam Mode is NOT running"'

# Kill the current session (Watchdog will try to restart it)
alias sdy-kill='pkill -9 gamescope && pkill -9 steam'

# --- 🛠️ EMERGENCY & RESET ---
# Force-release the GPU (if the screen is stuck)
alias sdy-gpu-fix='sudo fuser -k /dev/dri/card*'

# Clean up stale Wayland sockets
alias sdy-clean-wayland='rm -f /run/user/$(id -u)/wayland-0*'

# --- 🔄 QUICK SWITCH ---
# Set next boot to Steam and restart session
alias sdy-mode-game='steamos-session-select steam && sdy-kill'

# Set next boot to Desktop and restart session
alias sdy-mode-desktop='steamos-session-select desktop && sdy-kill'
```

---

## 🚀 2. Common Scenarios & Solutions

### A. Black Screen at Boot (Early KMS Issue)
If you hear the Steam startup sound but the screen remains black or "No Signal", the GPU driver is likely loading *after* the session attempt.

* **Diagnostic**: Check the **System Info** tab in the Control Center. If the GPU field shows **"N/A"**, the driver isn't bound in time.
* **The Fix**: Force the kernel to load video drivers during the initial RAM disk phase.

1. Edit the config: `sudo nano /etc/mkinitcpio.conf`
2. Add your driver to the `MODULES` array:
   * **AMD**: `MODULES=(amdgpu)`
   * **Intel**: `MODULES=(i915)`
   * **NVIDIA (NVK)**: `MODULES=(nouveau)`
3. Regenerate and reboot: `sudo mkinitcpio -P && reboot`

### B. "Switch to Desktop" is not responding
The switch logic relies on writing the next session intent to a file. To prevent data loss, we use **Atomic Writes** (writing to a `.tmp` file and then moving it).

* **Manual Override**: If the Steam UI button fails, use the CLI to force the transition:
  ```bash
  steamos-session-select desktop
  pkill -9 gamescope && pkill -9 steam
