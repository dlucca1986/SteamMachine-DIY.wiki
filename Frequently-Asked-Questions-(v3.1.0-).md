# ❓ Frequently Asked Questions (v3.1.0+)

> [!IMPORTANT]
> This FAQ is specifically for the **Agnostic / Systemd-native** version of SteamMachine-DIY.

---

## 🛠️ General Questions

### 1. Why did we move away from SDDM/GDM (Zero-DM)?
Traditional Display Managers (DMs) often conflict with Gamescope's need to claim the primary display socket (`:0`). By booting directly into the session via `agetty` and `systemd`, we achieve:
* **Faster boot times**.
* **Better GPU handovers** between Steam and Desktop.
* **Elimination of "X11 leftovers"** that cause stuttering in Wayland.

### 2. Can I use this on NVIDIA GPUs?
While the project is optimized for **AMD/Intel (Mesa)**, NVIDIA is supported via the `nvidia-open` drivers. However, features like **HDR** and **VRR** in Gamescope may be limited by NVIDIA's current Wayland implementation.

### 3. How do I access the terminal if the UI is frozen?
Since we don't have a Desktop Environment running behind Steam, use the Linux Virtual Terminals:
* Press `Ctrl + Alt + F2` to switch to **TTY2**.
* Login with your username and password.
* Use our [Diagnostic Aliases](Agnostic-Troubleshooting#2-pro-tip-diagnostic-aliases) to debug.

---

## 🎮 Gaming & Steam Mode

### 4. Steam says "Update Error" or "BIOS Update Failed".
This is normal on DIY hardware. We include **SteamOS Compatibility Shims** (`jupiter-biosupdate`, `steamos-update`) that trick the UI. These scripts do nothing but return a "Success" code to keep the Steam UI happy.

### 5. Why is my resolution stuck at 720p?
You are likely in **Safe Mode**. This happens if the [Watchdog](Agnostic-Troubleshooting#3-the-10-second-watchdog-safe-mode) detected a boot failure. 
* **Fix**: Check your global config at `/etc/default/steamos-diy` and ensure your monitor supports the target resolution.

### 6. Does `sdy` work with non-Steam games?
Yes! If you add a "Non-Steam Game" to your library, you can still use `sdy %command%` in the launch options to apply per-game prefixes or arguments.

---

## 🖥️ Desktop Mode

### 7. How do I switch to Desktop Mode manually?
If the "Switch to Desktop" button in Steam fails, use the CLI:
```bash
steamos-session-select desktop