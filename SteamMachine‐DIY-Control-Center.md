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

## 🛡️ 3. Safe Mode & Self-Healing

One of the most powerful features of the Control Center is its **Self-Healing** capability. 
If the system detects that Gamescope has crashed repeatedly or failed to reach the Steam UI:

1. It triggers a **Safe Mode** flag.
2. It overrides user settings with hardware-agnostic defaults.
3. It logs the event under the `[CRITICAL]` tag in the Global Log.

---

## 🔍 4. Diagnostic Reporting

The Control Center powers the advanced troubleshooting aliases. By parsing raw data, it provides:

* **Clean Error Reports**: Strips noise from Steam logs to show only why a game failed to launch.
* **Initialization Logs**: Provides the `[INIT]` and `[CONFIG]` feedback during the boot phase.

---

> [!NOTE]
> ### 🐍 Backend Architecture
> Built with **Python 3.10+**, the tool is designed to be lightweight and fast, running as a transient process during session transitions to keep system overhead at near-zero.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)