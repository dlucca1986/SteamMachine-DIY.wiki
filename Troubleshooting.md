## 🛠️ Troubleshooting
This page helps you diagnose and fix common issues with the SteamOS Switcher.

**Before diving into the logs**, please ensure your system is fully updated and you have restarted your computer to apply all changes and driver updates.

### 🔄 Pre-Flight Check
First, ensure your system environment is ready by running these commands:
 
* **Update your system:**
```bash
sudo pacman -Syu
```

* **Restart your system:**
```bash
reboot
```


---


## 🚨 Common Issues & Quick Fixes

---

### **1. The "Return to Gaming Mode" icon is missing or not working**

* **Cause:** The shortcut might not have execution permissions or was accidentally deleted during a manual desktop cleanup.

* **Fix:** Copy the template from the project folder and restore the correct permissions using these commands in your terminal:

```bash
cp /usr/share/steamos-switcher/GameMode.desktop ~/Desktop/
chmod +x ~/Desktop/GameMode.desktop
```

### **2. Stuck in Gaming Mode (Can't return to Desktop)**
* **Cause:** Steam might be failing to call the "Switch to Desktop" command or a process is hanging.

* **Fix:** Use a "Emergency Terminal" (TTY) to force the switch:

- ⌨️ Step 1: Press `Ctrl + Alt + F3` to open the terminal.
- 👤 Step 2: Login with your Username and Password.
- 🚀 Step 3: Run the command: `os-session-select plasma`

(To go back to the visual interface after the command, press `Ctrl + Alt + F1 or F2`).

### 3. **Black screen when launching Gaming Mode**
* **Cause:** Usually a conflict with the GPU driver or an unsupported refresh rate in Gamescope.

* **Fix:** Ensure you are using the latest `Mesa` drivers (for AMD) or `nvidia-open` (for NVIDIA).

    - If you have an ultra-wide or high-refresh monitor, you may need to check the `steamos-session-launch` file and adjust the `TARGET_WIDTH`
and `HEIGHT `variables to match your screen.


---


### **🔍 Advanced Diagnostics (Logs)**
If the quick fixes don't work, we need to look under the hood.

Our system tracks activity at two levels: Internal Scripts and System Journal.

## **1️⃣ Project Logs (Internal Logic)**
Each core script maintains its own log file in /tmp/. These are the best place to check if our logic is failing.


| Script | Log Path | Primary Focus |
| :--- | :--- | :--- |
| `os-session-select` | `/tmp/os-session-select.log` | Steam shutdown and session targeting. |
| `set-sddm-session` | `/tmp/sddm-restart.log` | SDDM config writing and NOPASSWD status. |
| `steamos-session-launch` | `/tmp/gamescope-session.log` | Gamescope initialization and Vulkan env. |
| `steamos-session-select` | `/tmp/steamos-return.log` | Removing autologin override to return to Desktop. |

To watch all logs in real-time run these commands in your terminal:

```bash
tail -f /tmp/*.log
```

## **2️⃣ System Logs (OS Level)**
If our scripts look fine, the problem might be in the Linux system itself.

- **Check the Login Manager (SDDM):**

```bash
sudo journalctl -u sddm -f
```

- **Check Gamescope/User Session:**


```bash
journalctl --user -xe
```


## **💡 Pro-Tip for NVIDIA Users**
If you see a black screen often, you likely need to enable DRM Kernel Mode Setting (KMS).

This allows the Gaming Mode to "take control" of your screen.

You must add `nvidia_drm.modeset=1` to your system's boot parameters (GRUB or systemd-boot).

Without this, Gamescope cannot claim the display socket properly.

---


⬅️ [Back to Home](https://github.com/dlucca1986/SteamOS-Like-Session-Switcher-for-Linux-Desktop/wiki) :