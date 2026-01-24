# 🚀 Steamos-Session-Launch

This document describes the technical logic, safety mechanisms, and configuration options of the `steamos-session-launch` script, which serves as the primary entry point for the **SteamMachine-DIY** gaming session.

`steamos-session-launch` is the intelligent orchestrator of your gaming experience. Its primary job is to initialize **Gamescope** and launch **Steam**, ensuring the session remains resilient against configuration errors or hardware mismatches.

---

## 🛠️ Core Functions

The script manages the transition into Gaming Mode through four critical phases:

* **Hardware Auto-Detection**: If no config exists, it queries the kernel via DRM sysfs (`/sys/class/drm/`) to detect your monitor's native resolution.
* **Configuration Loading**: Dynamically imports user preferences from `~/.config/steamos-diy/config`.
* **Intelligent Validation**: Builds the Gamescope command line dynamically based on your toggles (HDR, VRR, MangoHUD).
* **Watchdog Recovery**: Monitors session health and triggers an automatic rollback to **Safe Mode** if a crash occurs within the first 3 seconds.

---

## 🧠 The 3 Layers of Security

The launcher performs a cascaded safety check to prevent the dreaded "Black Screen" or TTY lockout:

### 1. Hardware Awareness (DRM Query)
The script doesn't guess your resolution. It looks at the connected status in the kernel:
- **Logic**: It reads the first connected output in `/sys/class/drm/card*-*/modes`.
- **Safety**: If you move your PC from a 4K TV to a 1080p monitor, the script adapts or falls back to safe defaults, preventing "Out of Range" errors.

### 2. Watchdog: The 3-Second Heartbeat Monitor
The script measures the duration of the Gamescope process:
- **The Test**: If the session terminates in **less than 3 seconds**, the script assumes a critical video or configuration error has occurred.
- **The Action**: It triggers an emergency `exec` of itself in `--safe-mode`.

### 3. Safe Mode (Emergency Recovery)
When triggered, Safe Mode bypasses the user `config` file entirely:
- **Environment**: Cleans the environment and uses minimal Gamescope flags (`-e`).
- **Steam Recovery**: Adds the `-autoconfig` flag to Steam to reset the UI state.
- **Goal**: Ensure you can sempre reach the Steam UI to troubleshoot, even if your custom settings are broken.

---

## 📂 The Guide: `config` parameters
Users can customize their experience by editing `~/.config/steamos-diy/config`. Here is a breakdown of the supported variables:

| Variable | Values | Description |
| :--- | :--- | :--- |
| `TARGET_WIDTH` | e.g., `1920` | Horizontal resolution. |
| `TARGET_HEIGHT` | e.g., `1080` | Vertical resolution. |
| `REFRESH_RATE` | e.g., `60`, `144` | Target refresh rate for the compositor. |
| `ENABLE_HDR` | `1` or `0` | Enables High Dynamic Range (Requires compatible GPU/Monitor). |
| `ENABLE_MANGOAPP` | `1` or `0` | Injects the Steam performance overlay (MangoHUD). |
| `CUSTOM_ARGS` | `"string"` | Add extra Gamescope flags (e.g., `--upscaler fsr`). |

---

## 🔄 Execution Scenarios

| Scenario | Behavior | Launcher Action |
| :--- | :--- | :--- |
| **First Launch** | No config file found. | **Auto-Detects** hardware and creates a native `config`. |
| **Normal Boot** | Correct values in config. | Steam starts normally with the chosen parameters. |
| **Invalid Setting** | e.g., HDR enabled on non-HDR screen. | **Watchdog** detects the crash (< 3s) and enters **Safe Mode**. |
| **Manual Safe Mode** | Running with `--safe-mode`. | Bypasses config and launches a "Naked Session". |

---

## 📂 Logs and Debugging

The launcher is highly verbose to aid in troubleshooting. You can monitor the session in real-time or check the history:

`cat /tmp/steamos-diy.log`

**Inside the log, you will find:**
- `[INFO]`: Standard initialization steps.
- `[SUCCESS]`: Successful hardware detection or session completion.
- `[ERROR]`: Crash detection with duration timing.
- `[RECOVERY]`: Details about the emergency Safe Mode launch.

> 💡 **Tip**: If you find yourself stuck in a low-resolution session, check the log. If it says `Triggering emergency relaunch`, check your `config` file for typos or unsupported `CUSTOM_ARGS`.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)