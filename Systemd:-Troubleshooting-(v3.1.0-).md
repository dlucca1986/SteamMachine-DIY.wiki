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

## 💡 2. Diagnostic Aliases (Terminal Power-User)

To make debugging easier, we recommend adding these aliases to your `.bashrc` or `.zshrc`. They allow you to monitor your system in real-time or pull specific error reports instantly.
To enable these commands, you need to add them to your user configuration and reload it:

> [!TIP]
> **Workflow Synergy**: Once these aliases are set, you can use them directly inside the **Control Center**!.
>
> Go to **Tab 3 (Console)** and click **"Open External Terminal"**. The aliases will be active and ready to use in the native shell bridge.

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

### A. Black Screen at Boot (Late KMS Issue)
If the system is running but the screen is black, the GPU driver likely loaded *after* the service attempted to claim the display.

* **GUI Diagnostic**: Check **Tab 2 (System Info)**. If the "GPU" field says **"N/A"**, the driver is not bound to the hardware in time.
* **The Meticulous Fix (Early KMS)**:
    You must force the kernel to load video drivers during the initial RAM disk phase. The procedure depends on which initramfs generator your system uses (**mkinitcpio** or **dracut**).

#### Option 1: Using Mkinitcpio (Standard on Arch)
1. **Edit the configuration**: 
   `sudo nano /etc/mkinitcpio.conf`
2. **Locate the `MODULES=(...)` line** and add your driver:
   * For AMD: `MODULES=(amdgpu)`
   * For Intel: `MODULES=(i915)`
3. **Regenerate the initramfs**:
   `sudo mkinitcpio -P`
4. **Reboot**.

#### Option 2: Using Dracut (Alternative/Fedora-style)
1. **Create a configuration file** for the driver:
   `sudo nano /etc/dracut.conf.d/early-kms.conf`
2. **Add the force-load instruction**:
   * For AMD: `force_drivers+=" amdgpu "`
   * For Intel: `force_drivers+=" i915 "`
   *(Note: ensure there are spaces inside the quotes)*
3. **Regenerate the initramfs**:
   `sudo dracut --force`
4. **Reboot**.

This ensures the GPU is "awake" and the DRM nodes are ready before SteamMachine-DIY attempts to initialize the session.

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