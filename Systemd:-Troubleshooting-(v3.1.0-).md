# 🛠️ Systemd Troubleshooting & Diagnostic Guide (v3.1.0+)

> [!IMPORTANT]
> This page is specifically for the **Systemd-native** version of SteamMachine-DIY.
> If you are using the Control Center (GUI), you can find these diagnostics in the **System Logs** and **System Info** tabs.

---

## 🔍 1. Understanding the Global Log (The Source of Truth)

Every component of SteamMachine-DIY writes to `/var/log/steamos-diy.log`. In the **Control Center**, these are automatically color-coded for fast reading. If you are in a terminal, use the tags to filter the noise.

| Tag | Phase | Color in GUI | Description |
| :--- | :--- | :--- | :--- |
| `[INIT]` | **Identity** | Blue | Environment detection (UID, User, Dirs). |
| `[CONFIG]` | **Hardware** | White | DRM detection and resolution selection. |
| `[LAUNCH]` | **Execution** | Blue | The exact command string sent to Gamescope/GPU. |
| `[CRITICAL]`| **Recovery** | Red | Watchdog triggers and Safe Mode attempts. |
| `[STEAM_ERR]`| **Internal** | Red/Yellow | Errors extracted from Steam's internal logs via `sdy`. |

**Quick View (CLI):** `cat /var/log/steamos-diy.log`
**Quick View (GUI):** Go to **Tab 5 (System Logs)**.

---

## 💡 2. Pro Tip: Diagnostic Aliases (Terminal Power-User)

To make debugging easier, we recommend adding these aliases to your `.bashrc` or `.zshrc`. They allow you to monitor your system in real-time or pull specific error reports instantly.
To enable these commands, you need to add them to your user configuration and reload it:

1. **Open your configuration file:**

```bash
nano ~/.bashrc
```

2. **Paste the aliases at the end of the file**.

> [!NOTE]
> ### ⌨️ Recommended Aliases
>
> ```bash
> # --- 🔍 LOG MONITORING ---
> # Monitor the global log in real-time
> alias sdy-logs='tail -f /var/log/steamos-diy.log'
>
> # Monitor ONLY Steam output (extracted by the sdy wrapper)
> alias sdy-steam='tail -f /var/log/steamos-diy.log | grep "\[STEAM_ERR\]"'
>
> # Extract the last 50 critical errors and watchdog triggers
> alias sdy-errors='grep -E "\[CRITICAL\]|\[STEAM_ERR\]" /var/log/steamos-diy.log | tail -n 50'
>
> # Filter logs for initialization and hardware mapping phases
> alias sdy-init='grep -E "\[INIT\]|\[CONFIG\]" /var/log/steamos-diy.log'
>
> # --- 🚀 SESSION & SYSTEMD ---
> # Check the status and health of Gaming Mode
> alias sdy-status='systemctl --user status steamos-gamemode.service'
>
> # Check the status of Desktop Mode (KDE Plasma)
> alias sdy-status-desktop='systemctl --user status steamos-desktop.service'
>
> # Read deep Systemd journal logs for the Gaming service
> alias sdy-journal='journalctl --user -u steamos-gamemode.service -f'
>
> # --- 🛠️ EMERGENCY & RESET ---
> # "Nuclear Option": Force-release the GPU by killing hung processes
> alias sdy-gpu-fix='sudo fuser -k /dev/dri/card*'
>
> # Restart the Game Mode service (from TTY or Desktop)
> alias sdy-restart='systemctl --user restart steamos-gamemode.service'
>
> # Clean up stale Wayland sockets (prevents startup failures)
> alias sdy-clean-wayland='rm -f /run/user/$(id -u)/wayland-0*'
>
> # --- 📺 HARDWARE & DISPLAY ---
> # Instant check of resolutions detected by the Kernel (DRM)
> alias sdy-drm='cat /sys/class/drm/*/modes'
>
> # Verify Vulkan driver status (Mesa RADV/ANV)
> alias sdy-vulkan='vulkaninfo --summary'
>
> # Check which process is currently using the graphics card
> alias sdy-gpu-user='sudo fuser -v /dev/dri/card*'
>
> # --- 🔄 QUICK SWITCH ---
> # Return to Gaming Mode (Steam)
> alias sdy-mode-game='steamos-session-select steam'
>
> # Switch to Desktop Mode (Plasma)
> alias sdy-mode-desktop='steamos-session-select desktop'
> ```

3. **Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`)**.

4. **Apply the changes**:

```bash
source ~/.bashrc
```

---

## 🚀 3. Common Scenarios & "The GUI Fix"

### A. Black Screen at Boot (Late KMS)
If the system is running but the screen is black, the GPU driver likely loaded after the service attempted to start.
* **GUI Diagnostic**: Check **Tab 3 (System Info)**. If the "GPU" field is empty or says "N/A", the driver isn't bound to the hardware yet.
* **Terminal Fix**: Enable **Early KMS**. This ensures `amdgpu` or `i915` is loaded by the kernel before the services start.
* **Reference**: Check the **[Zero-DM Setup](Zero-DM-Setup)** for instructions.

### B. "Switch to Desktop" Missing or Non-Responsive
If the Power Menu doesn't trigger the switch:
* **Manual Trigger**: Switch to TTY2 (`Ctrl+Alt+F2`) login with your user, and run:

  ```bash
  steamos-session-select desktop
  ```

  * Note: Since the script uses `sudo`for systemctl, it will trigger the transition on TTY1 regardless of where you type it.

* **Check the logs**: If the switch fails, check the specialized tag:

  ```bash
  grep "[Session-Select]" /var/log/steamos-diy.log
  ```

### C. Safe Mode Triggered
If the system boots into a low resolution (720p) and everything feels slow:
* **Reason**: The **10-Second Watchdog** detected a crash and forced Safe Mode.
* **The Manual Fix**: Go to **Tab 1 (Gamescope)** in the Control Center. Click **"Open Example"** and compare your `width/height` settings with the defaults. Usually, an unsupported resolution is the culprit.
* **The Log Fix**: Run `sdy-errors` or check the Red lines in **Tab 5**.

### D. Game-Specific Crashes (Vulkan/Middleware)
If only one game fails:
* **Action**: Open the Control Center, go to **Tab 2 (Sdy Config)**.

* **Step 1**: Click **"Target Last Game"** to find the profile.

* **Step 2**: Click **"Open Example"** to see how to inject `ENABLE_VULKAN=1`.

* **Step 3**: Save and relaunch.

---

## 🛡️ 4. Advanced Debugging Tools

If the logs are not enough, use these commands to check the hardware state:

| Command | Purpose |
| :--- | :--- |
| `sudo fuser -v /dev/dri/card*` | See which process is currently locking the GPU. |
| `gamescope --version` | Verify that the compositor is correctly installed. |
| `journalctl --user -u steamos-gamemode.service` | View deep-level Systemd unit logs. |

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)