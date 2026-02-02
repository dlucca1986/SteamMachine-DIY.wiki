# 🛠️ SteamMachine-DIY Control Center

The **Control Center** is a specialized Python-based utility that acts as the brain of the system. It orchestrates hardware configurations, manages the Safe Mode state, and provides a bridge between the system services and the user interface.

---

## 🚀 1. Core Functions

The Control Center doesn't just store settings; it actively monitors and applies them:

* **Hardware Mapping**: Automatically detects connected displays and maps them to the Gamescope layer.
* **Safe Mode Logic**: Managed by the **Watchdog**, the Control Center can force a "Safety State" (720p/60Hz) if it detects repeated boot failures.
* **Dynamic Configuration**: It parses `~/.config/steamos-diy/config` and ensures variables are correctly formatted for the Systemd units.
* **Diagnostic Engine**: It’s responsible for scanning `console-linux.txt` and extracting game-specific errors using the **SDY Markers**.

---

## ⚙️ 2. Global Configuration

The Control Center manages the master configuration file. Here are the primary toggles available:

| Variable | Description | Default |
| :--- | :--- | :--- |
| `TARGET_RESOLUTION` | Desired output (e.g., `1920x1080`). | `Auto` |
| `REFRESH_RATE` | Target FPS/Hz for the compositor. | `60` |
| `ENABLE_HDR` | Toggle High Dynamic Range (requires supported GPU/Monitor). | `0` |
| `ENABLE_VRR` | Toggle Variable Refresh Rate (FreeSync/G-Sync). | `0` |
| `SAFE_MODE` | Internal flag to force recovery settings. | `0` |

---

## 🔍 3. Diagnostic Integration

The Control Center is the tool that powers the `sdy-errors` and `sdy-steam` aliases. 

1. **Log Parsing**: It reads the raw logs from Steam and the System.
2. **Filtering**: It uses Python's regex capabilities to strip away noise.
3. **Reporting**: It writes the cleaned output back to `/var/log/steamos-diy.log` with the `[STEAM_ERR]` or `[CRITICAL]` tags.

---

## 🛠️ 4. CLI Usage (Advanced)

While the Control Center usually runs as a background service or via Steam shortcuts, it can be called manually for debugging:

```bash
# Force a hardware re-detection
steamos-control-center --detect

# Manually trigger/reset Safe Mode
steamos-control-center --safemode [on|off]

# Validate current configuration
steamos-control-center --check



[!IMPORTANT]

🐍 Python Dependencies
The Control Center requires Python 3.10+ and specific hardware interaction libraries (like pyudev for device detection). These are handled automatically by the Agnostic Installer.

[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)