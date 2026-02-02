> [!CAUTION]
> ### 🏛️ LEGACY DOCUMENTATION
> This page refers to **Version 3.0.0 and below** (Manual scripts/SDDM).
> If you are using the new **(v3.1.0+) version**, please refer to the **[Agnostic: Architecture](Agnostic-Architecture)** page.
---

# 🚀 Steamos-Session-Launch

This document describes the technical logic, safety mechanisms, and configuration options of the `steamos-session-launch` script, which serves as the primary entry point for the **SteamMachine-DIY** gaming session.

`steamos-session-launch` is the intelligent orchestrator of your gaming experience. Its primary job is to initialize **Gamescope** and launch **Steam**, ensuring the session remains resilient against configuration errors or hardware mismatches.

---

## 🛠️ Core Functions

The script manages the transition into Gaming Mode through four critical phases:

* **Hardware Auto-Detection**: If no config exists, it queries the kernel via DRM sysfs (`/sys/class/drm/`) to detect your monitor's native resolution.
* **Configuration Loading**: Dynamically imports user preferences from `~/.config/steamos-diy/config`.
* **Intelligent Validation**: Builds the Gamescope command line dynamically based on your toggles (**HDR, VRR, Mangoapp**).
* **Watchdog Recovery**: Monitors session health and triggers an automatic rollback to **Safe Mode** if a crash occurs within the first **2 seconds**.

---

## 🧠 The 3 Layers of Security

The launcher performs a cascaded safety check to prevent the dreaded "Black Screen" or TTY lockout:

### 1. Hardware Awareness (DRM Query)
The script doesn't guess your resolution. It looks at the connected status in the kernel:
* **Logic**: It reads the first connected output in `/sys/class/drm/card*-*/modes`.
* **Safety**: If you move your PC from a 4K TV to a 1080p monitor, the script adapts or falls back to safe defaults, preventing "Out of Range" errors.

### 2. Watchdog: The 2-Second Heartbeat Monitor
The script measures the duration of the Gamescope process:
* **The Test**: If the session terminates in **less than 2 seconds**, the script assumes a critical video or configuration error has occurred.
* **The Action**: It triggers an emergency `exec` of itself in `--safe-mode`.

### 3. Safe Mode (Emergency Recovery)
When triggered, Safe Mode bypasses the user `config` file entirely:
* **Environment**: Cleans the environment and uses minimal Gamescope flags (`-e`).
* **Steam Recovery**: Adds the `-autoconfig` flag to Steam to reset the UI state.
* **Goal**: Ensures you can always reach the Steam UI to troubleshoot, even if your custom settings are broken.

---

## 📂 The Guide: `config` parameters
Users can customize their experience by editing `~/.config/steamos-diy/config`. Here is a breakdown of the supported variables:

| Variable | Values | Description |
| :--- | :--- | :--- |
| `TARGET_WIDTH` | e.g., `1920` | Horizontal resolution. |
| `TARGET_HEIGHT` | e.g., `1080` | Vertical resolution. |
| `REFRESH_RATE` | e.g., `60`, `144` | Target refresh rate for the compositor. |
| `ENABLE_HDR` | `1` or `0` | Enables High Dynamic Range (Requires compatible GPU/Monitor). |
| `ENABLE_VRR` | `1` or `0` | Enables Adaptive Sync / FreeSync support. |
| `ENABLE_MANGOAPP` | `1` or `0` | Injects the Steam performance overlay (MangoHUD). |

---

## 🔄 Execution Scenarios

| Scenario | Behavior | Launcher Action |
| :--- | :--- | :--- |
| **First Launch** | No config file found. | **Auto-Detects** hardware and creates a native `config`. |
| **Normal Boot** | Correct values in config. | Steam starts normally with the chosen parameters. |
| **Invalid Setting** | e.g., HDR enabled on non-HDR screen. | **Watchdog** detects the crash (< 2s) and enters **Safe Mode**. |
| **Manual Safe Mode** | Running with `--safe-mode`. | Bypasses config and launches a "Naked Session". |

---

## 📂 Logs and Debugging

The launcher is highly verbose to aid in troubleshooting. Logs are written to a global file accessible by the system and the Control Center GUI:

`cat /var/log/steamos-diy.log`

**Inside the log, you will find:**
* `[INFO]`: Standard initialization steps.
* `[CONFIG]`: Applied user preferences (HDR, VRR, etc.).
* `[LAUNCH]`: The exact command sent to Gamescope.
* `[CRITICAL]`: Crash detection with duration timing.
* `[DEBUG]`: GPU diagnostics (DRM master status and active processes).

> 💡 **Tip**: If you find yourself stuck in a low-resolution session, check the log. If it says `Relaunching in Safe Mode`, it means your current hardware doesn't support the settings in your `config` file.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)