# 🚀 Steamos-Session-Launch (Systemd Edition)

> [!TIP]
> This page refers to the **v3.1.0+** launcher integrated with Systemd services.

The `steamos-session-launch` is the intelligent orchestrator of the gaming session. In this version, it operates as a **System-Integrated Overlay**, prioritizing global configurations for maximum stability.

---

## 🏗️ Technical Workflow (v3.1.0)

### 1. Master Initialization
The launcher first sources the **Global Master Config** at `/etc/default/steamos-diy`. 
* **Agnostic D-Bus**: It automatically detects the `CURRENT_UID` to export the correct `DBUS_SESSION_BUS_ADDRESS`, ensuring Steam can talk to system services even without a Display Manager.

### 2. Dual-Layer Configuration
The script loads settings in two stages:
1. **Global**: `/etc/default/steamos-diy` (Sets system-wide defaults).
2. **Local**: `~/.config/steamos-diy/config` (Allows user-specific overrides).

### 3. The 10-Second Watchdog
To ensure the user never gets stuck in a black screen, the launcher monitors the session duration:
* **The Threshold**: If Gamescope/Steam crashes in **less than 10 seconds**.
* **Recovery**: It automatically triggers a **Safe Mode** relaunch using native hardware resolution and a 60Hz cap, bypassing custom arguments.

---

## 📂 New Logging System
Logs are now tagged for easier debugging via `cat /var/log/steamos-diy.log`:
* `[INIT]`: UID and User detection.
* `[CONFIG]`: Hardware and resolution mapping.
* `[LAUNCH]`: The final Gamescope command line.
* `[STEAM_ERR]`: Automatic extraction of Steam's internal errors using the **SDY Marker**.

---