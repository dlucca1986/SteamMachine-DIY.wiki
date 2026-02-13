[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Launcher](https://img.shields.io/badge/Launcher-Session%20Supervisor-blue.svg)](#)

This page provides a detailed technical breakdown of the system supervisor.The `steamos-session-launch` is the intelligent heart of the project, operating as a **Persistent Session Loop** that ensures seamless, flicker-free transitions in a **Zero-DM** environment directly from TTY1.

---

## 🏗️ Deep Technical Architecture

### 1. SSOTH Master Initialization
The launcher relies on the **Single Source of Truth** (`/etc/default/steamos-diy`). Upon startup, it imports system-wide variables that define:
* **Identity**: `CONSOLE_USER` and `USER_ID` (to handle permissions and paths without hardcoding).
* **Environment**: Global log paths and session state file locations.
* **Resilience**: The script will refuse to start if the master config is missing, preventing "undefined state" boots.

### 2. Dynamic Gamescope Mapping (DGM) Engine
The script uses a **Reflective Variable Parser** to build the Gamescope command dynamically from `~/.config/steamOs/config`.

#### **The Transformation Logic**
The script iterates through every variable in the user config starting with `GS_` and applies the following rules:
* **Lowercase Conversion**: All variable names are converted to lowercase.
* **Underscore to Hyphen**: Underscores (`_`) are translated to hyphens (`-`) to match Gamescope's native argument syntax (e.g., `GS_max_scale` ➔ `--max-scale`).
* **Type Handling**:
    * **Booleans (`=1`)**: Translated to a standalone flag (e.g., `GS_wine_fullscreen=1` ➔ `--wine-fullscreen`).
    * **Values**: Translated to a flag followed by its value (e.g., `GS_r=144` ➔ `-r 144`).

> **Technical Note**: The use of `eval` for the final `LAUNCH_CMD` ensures that the dynamically constructed string of arguments is parsed correctly by the shell as individual parameters, preventing quote-nesting errors.

### 3. Atomic State Switching & Persistence
The launcher uses a fail-safe mechanism to manage session state:
* **The "Next Session" Logic**: It reads from `${NEXT_SESSION_FILE}`. If the file is missing or corrupted, it defaults to `steam`.
* **Atomic Writes**: By using `echo ... > file.tmp && mv file.tmp file`, the script guarantees that the filesystem operation is atomic. This prevents file corruption if a power loss occurs during a session switch.

---

## 🔄 Session Lifecycle & Persistence

The supervisor manages transitions based on how a session ends. Understanding this logic is key to mastering the **Zero-DM** flow.

### **1. Gaming Mode (Steam) ➔ Desktop**
* **Exit Flow**: When you select "Switch to Desktop" in Steam, the `steamos-session-select` trigger is called. It writes `desktop` to the state file and terminates the current processes.
* **Transition**: The launcher loop detects the exit, reads the `desktop` intent, and immediately starts the Plasma session.

### **2. Desktop Mode (Plasma) ➔ Steam**
* **The Logout Flow**: A clean logout from the Plasma menu terminates the `startplasma-wayland` process. Your script is designed to catch this exit and automatically reset the state:
  `echo "steam" > next_session`
* **Result**: A standard **Logout** will always return you to **Gaming Mode** instantly.

### **3. Sticky Session (The Reboot Logic)**
* **The Persistence Flow**: If you select **Reboot** or **Shutdown** while in Desktop mode, the system kills the launcher script before it can reach the line that resets the state to `steam`.
* **Result**: Upon the next boot, the launcher reads the last saved state (`desktop`) and returns you to the Desktop. This "Sticky" behavior ensures your environment persists across power cycles.

---

## 📂 Configuration Mapping (DGM Examples)

| User Variable | Gamescope Flag | Description |
| :--- | :--- | :--- |
| `GS_upscaler=fsr` | `--upscaler fsr` | Enables AMD FidelityFX™ Super Resolution. |
| `GS_filter_linear=1` | `--filter-linear` | Forces linear filtering for the compositor. |
| `GS_wine_fullscreen=1` | `--wine-fullscreen` | Optimizes window handling for Wine/Proton games. |
| `GS_r="144"` | `-r 144` | Sets the target refresh rate for the display. |

> [!TIP]
> **Master the GS_ Prefix:** To learn how to customize your resolution, filters, and performance flags, check out the:
>
> 🔍 **[Dynamic Gamescope Mapping Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Dynamic-Gamescope-Mapping)**

---

## 🛡️ Watchdog & Crash Recovery (5-Second Rule)
The supervisor acts as a fail-safe process manager. If any session terminates in **less than 5 seconds**, it is flagged as a crash to prevent infinite boot-loops.

* **Code Logic**: `if [ $DURATION -lt 5 ]; then ...`
* **Recovery Procedure**: 
    * The launcher triggers the `ssoth_banner` with a `CRASH` status (Red TTY output).
    * The system pauses for 2 seconds to allow logs to be written.
    * The loop restarts the session attempt.

> [!IMPORTANT]
> If you are stuck in a crash loop, check `~/.config/steamOs/session.log` for the `[CRASH DETECTED]` tag to identify if the issue is in the Gamescope arguments or a missing driver.

---

## 📊 Logging & Diagnostics
Both `stdout` and `stderr` are redirected to the centralized log: `~/.config/steamOs/session.log`.

| Tag | Source Script | Purpose |
| :--- | :--- | :--- |
| `[LAUNCHER]` | `steamos-session-launch` | Handles the main loop, SSoT loading, and the dynamic assembly of the Gamescope command. |
| `[TRIGGER]` | `steamos-session-select` | Records when a user (or the Dashboard) manually requests a session switch. |
| `[SDY]` | `sdy`(Wrapper) | Confirms game identification and which specific `.conf` override was loaded.
| `[CRASH DETECTED]` | `steamos-session-launch` | Indicates that the session lasted less than 5 seconds, triggering the Watchdog recovery. |

### 🛠️ Need Help Interpreting Logs?
If you see a `[CRASH DETECTED]` tag or the `[EXECUTION]` string looks incorrect, use these resources:

* 🆘 **[Troubleshooting Guide](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Troubleshooting)**
* 💡 **[Diagnostic Aliases](https://github.com/dlucca1986/SteamMachine-DIY/wiki/Troubleshooting#2-diagnostic-aliases)**

---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)