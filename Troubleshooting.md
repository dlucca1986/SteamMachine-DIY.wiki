## 🛠️ Troubleshooting
This page helps you diagnose and fix common issues with the SteamMachine-DIY.

**Before diving into the logs**,please ensure your system is fully updated. Since we rely on the latest Mesa features for AMD (RADV) and Intel (ANV), keeping your drivers current is the first step to stability.


---


## 🔄 Pre-Flight Check

**Update system and drivers**:
 
```bash
sudo pacman -Syu
```

* **Restart to apply kernel/driver changes:**
```bash
reboot
```


---


## 🚨 Common Issues & Quick Fixes


---


## **1. The "Return to Gaming Mode" icon is missing or not working**

* **Cause:** The shortcut might not have execution permissions or was accidentally deleted during a manual desktop cleanup.

* **Fix:** Copy the template from the project folder and restore the correct permissions using these commands in your terminal:

```bash
cp /usr/share/steamos-switcher/GameMode.desktop ~/Desktop/
chmod +x ~/Desktop/GameMode.desktop
```

## **2. Stuck in Gaming Mode (Can't return to Desktop)**

* **Cause:** Steam might be failing to call the "Switch to Desktop" command or a process is hanging.

* **Fix:** Use a "Emergency Terminal" (TTY) to force the switch:

  * ⌨️ Step 1: Press `Ctrl + Alt + F3` to open the terminal.
  * 👤 Step 2: Login with your Username and Password.
  * 🚀 Step 3: Run the command: `os-session-select plasma`

(To go back to the visual interface after the command, press `Ctrl + Alt + F1 or F2`).


## 3. **Gaming Mode starts in a "Naked Recovery" (Native Res)**

* **Cause:** Your custom settings in `~/.config/steamos-diy/config` caused a driver crash. The **Watchdog** triggered a safety fallback.

* **Fix**:
  * Check the log: `cat /tmp/steamos-diy.log` to see the error.
  * The Watchdog has renamed your config to `config.broken`.
  * Fix the values in the file, then rename it back to `config`to try again.


## 4. **Vulkan / GPU Driver Errors**

* **Cause**: Incorrect drivers for your hardware.

* **Fix**: SteamMachine-DIY uses the high-performance **Mesa Open Source** stack.

  * **AMD**: Ensure `vulkan-radeon `and `lib32-vulkan-radeon` are installed.

  * **Intel**: Ensure `vulkan-intel` and `lib32-vulkan-intel` are installed.


## 5. **HDR or VRR options are missing in Steam**

* **Cause**: `gamescope` might have lost its privileged capabilities after a system update.

* **Fix**: Although the installer sets up a **Pacman Hook** to automate this, you can force a manual reset:

```bash
sudo setcap 'cap_sys_admin,cap_sys_nice,cap_ipc_lock+ep' /usr/bin/gamescope
```


---


## **🔍 Advanced Diagnostics (Logs)**
We use a consolidated logging stream to make debugging easier.

Our system tracks activity at two levels: Internal Scripts and System Journal.

## 1️⃣ **The Master Log (Internal Logic)**
This is the "Black Box" of your gaming session.

| Log Path | Primary Focus |
| :--- | :--- |
| `/tmp/steamos-diy.log` | **All-in-one:** Hardware detection, Gamescope init, and Session Switching logic. |

It records hardware detection, resolution adjustments, and any watchdog triggers.

- To watch the logs in real-time while you switch sessions:

```
tail -f /tmp/steamos-diy.log
```


---


## 2️⃣ **System Logs (OS Level)**
If the master log shows no errors, the issue might be at the Display Manager or Kernel level.

- **Check the Login Manager (SDDM)**:

```
sudo journalctl -u sddm -f
```

- **Check Gamescope/Steam Environment**:

```
journalctl --user -u plasma-kwin_wayland --since "5 min ago"
```


---


## 🛠️ Recovery Command Summary

If you are stuck in a session or need to reset your configurations, use these commands in a terminal (or TTY):

| Goal | Command | Description |
| :--- | :--- | :--- |
| **Force Desktop Mode** | `os-session-select plasma` | Closes the gaming session and forces SDDM to load KDE Plasma. |
| **Force Gaming Mode** | `os-session-select gamescope` | Sets the autologin to Gaming Mode and restarts the session. |
| **Clear broken configs** | `rm ~/.config/steamos-diy/*.broken` | Deletes the backup files created by the Watchdog after a crash. |



---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki) :