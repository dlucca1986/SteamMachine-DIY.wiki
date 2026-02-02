# 🚀 Steamos-Session-Launch

> [!IMPORTANT]
> ### ⚡ Using Version 3.1.0 or newer?
> The launcher has been completely rewritten. It is now a **Systemd-native orchestrator** with intelligent hardware detection and a safety watchdog.
>
> 👉 **[Systemd: Steamos-Session-Launch](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Steamos-Session-Launch)**
> *(Discover the new Agnostic Architecture and Zero-DM logic)*

---

> [!CAUTION]
> ### 🏛️ LEGACY LAUNCHER DOCUMENTATION
> This page refers to **Version 3.0.0** (Script-based / SDDM).
> If you are using the new Systemd-native version (v3.1.0+), please refer to the link above

---

# 🚀 Steamos-Session-Launch (Legacy)

This document describes the technical logic of the `steamos-session-launch` script for the Legacy (v3.0.0) branch. 

In this version, the script is a standalone orchestrator that relies on **SDDM** and local user configurations to initialize the gaming session.

---

## 🛠️ Core Functions

* **Hardware Auto-Detection**: Queries the kernel via DRM sysfs (`/sys/class/drm/`) to detect your monitor's native resolution.
* **Local Config Loading**: Imports preferences from `~/.config/steamos-diy/config`.
* **Safe Mode Watchdog**: Monitors session health and triggers an automatic rollback if a crash occurs early.

---

## 🧠 The Safety Layers

### 1. Hardware Awareness
The script reads the native modes from the DRM connector. If a custom resolution in your config exceeds the physical limits of your monitor, the script **caps it automatically** to the native resolution to prevent "Out of Range" errors.

### 2. Watchdog: The 10-Second Monitor
The script measures how long Gamescope stays active:
* **The Threshold**: If the session crashes in **less than 10 seconds**.
* **The Action**: It assumes a configuration error and immediately attempts a "Safe Mode" launch (Native Resolution, 60Hz, no extra flags).

---

## 📂 Configuration Parameters
Legacy users can customize settings in `~/.config/steamos-diy/config`:

| Variable | Description |
| :--- | :--- |
| `TARGET_WIDTH` / `HEIGHT` | Desired resolution. |
| `REFRESH_RATE` | Target Hz. |
| `ENABLE_HDR` | Toggles High Dynamic Range. |
| `ENABLE_VRR` | Toggles Adaptive Sync. |
| `ENABLE_MANGOAPP` | Toggles Steam Performance Overlay. |

---

## 📂 Logs and Debugging
Logs are written to: `cat /var/log/steamos-diy.log`

The script also includes a **Steam Error Extractor** that looks for the `SDY_REATTIVO_START` marker in Steam's internal logs to help diagnose why a game or the UI failed to start.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)