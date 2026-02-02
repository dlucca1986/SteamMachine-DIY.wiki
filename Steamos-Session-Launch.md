# 🚀 Steamos-Session-Launch (Systemd Edition)

> [!TIP]
> This page refers to the **v3.1.0+** launcher integrated with Systemd services.

The `steamos-session-launch` is the intelligent orchestrator of the gaming session. In this version, it operates as a **System-Integrated Overlay,** prioritizing global configurations for maximum stability and ensuring a seamless transition even in **DM-Less** (Display Manager-less) environments.

---

## 🏗️ Technical Workflow (v3.1.0)

### 1. Master Initialization
The launcher first sources the **Global Master Config** at `/etc/default/steamos-diy`. 
One of the most significant upgrades in v3.1.0 is how it handles the **Session Bus**. In traditional setups, the Display Manager (SDDM/GDM) sets up the D-Bus environment. Since SteamMachine-DIY v3.1.0 can run directly from TTY1, the launcher now handles this manually:

```
CURRENT_UID=$(id -u)
export DBUS_SESSION_BUS_ADDRESS="unix:path=/run/user/${CURRENT_UID}/bus"
```

**Why this matters**: This ensures Steam can talk to system services for power management (Shutdown/Suspend), audio (Pipewire), and controller input without needing a traditional login manager

### 2. Dual-Layer Configuration
The script loads settings in two stages:
1. **Global**: `/etc/default/steamos-diy` (Sets system-wide defaults).
2. **Local**: `~/.config/steamos-diy/config` (Allows user-specific overrides).

### 3. The 10-Second Watchdog
To ensure the user never gets stuck in a black screen, the launcher monitors the session duration:
* **The Threshold**: If Gamescope/Steam crashes in **less than 10 seconds**.
* **Recovery**: It automatically triggers a **Safe Mode** relaunch using native hardware resolution and a 60Hz cap, bypassing custom arguments.

---

## 📂 Configuration Parameters


---

## 📊 New Logging & Diagnostics
Logs are now tagged for easier debugging via `cat /var/log/steamos-diy.log`:
* `[INIT]`: UID and User detection.
* `[CONFIG]`: Hardware and resolution mapping.
* `[LAUNCH]`: The final Gamescope command line.
*  `[CRITICAL]`: Logs watchdog triggers and Safe Mode recovery attempts.
* `[STEAM_ERR]`: Automatic extraction of Steam's internal errors using the **SDY Marker**.

[!IMPORTANT] If you find yourself in a low-resolution "Safe Mode" session, check the log. It usually means your requested settings (like 4K or HDR) were rejected by the display or the GPU driver.
---