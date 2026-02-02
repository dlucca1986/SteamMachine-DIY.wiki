# ⚡ Systemd: Zero-DM Setup (DM-Less Architecture)

> [!TIP]
> This page refers to the **v3.1.0+** Zero-DM Setup.

In version 3.1.0, **SteamMachine-DIY** moves away from traditional Display Managers (SDDM, GDM, LightDM). By bypassing these layers, we eliminate X11/Wayland socket conflicts and ensure **Gamescope** has direct, exclusive access to the DRM (Direct Rendering Manager) master lease.

---

## 🏗️ How it Works: The TTY1 Autologin

The "Zero-DM" experience is powered by a specialized **Systemd Getty Override**. Instead of showing a login prompt, the system automatically logs in your user on the first virtual terminal (TTY1).

### 1. The Getty Override
The installer creates a drop-in configuration for the `getty` service at `/etc/systemd/system/getty@tty1.service.d/autologin.conf`:

```
 [Service]
 ExecStart=
 ExecStart=-/sbin/agetty --autologin your_username --noclear %I $TERM
```

### 2. The Login Trigger
Once the autologin occurs, the system triggers the gaming session. In the new architecture, this is handled via Systemd User Units, ensuring that the environment is clean and isolated from the previous session.

---

## 🔄 Session Management via Systemd Units
The heart of the "Zero-DM" setup is the relationship between the Gaming Mode and the Desktop Mode. We use **Systemd User Units** with a Conflicts logic to ensure only one interface is active at a time.

**The Logic of** `Conflicts=`
* When you launch **Gaming Mode**, it explicitly "conflicts" with the **Plasma Desktop service**.

* Systemd will automatically shut down all Plasma processes before starting Gamescope.

* This ensures 100% of GPU resources are available to your games.

---

## 🚀 Benefits of bypassing SDDM/GDM

| Feature | Traditional (SDDM/GDM) | Zero-DM (TTY1) |
| :--- | :--- | :--- |
| **Boot Speed** | Slow (waits for DM UI) | **Ultra-Fast** (Direct to Session) |
| **GPU Access** | Shared/Nested | **Exclusive (DRM Master)** |
| **Input Lag** | Higher (extra layers) | **Minimal** (Direct Gamescope) |
| **Memory Usage** | Higher (+DM processes) | **Minimal** (TTY only) |

---

## 🛠️ Troubleshooting the Handover

If the system boots to a black screen or a CLI prompt instead of Steam, check these common points:

### 1. Early KMS (Crucial for Zero-DM)
Since we bypass the Display Manager, the GPU drivers must be loaded as early as possible. This is called **Early KMS**. Depending on your Arch-based distro, you might use `mkinitcpio` (Arch default) or `dracut` (EndeavourOS default).

#### **Option A: For MKINITCPIO users**
Edit `/etc/mkinitcpio.conf` and add your driver to the `MODULES` array:
* **AMD**: `MODULES=(amdgpu)`
* **Intel**: `MODULES=(i915)` or `MODULES=(xe)`
* **Then run**: `sudo mkinitcpio -P`

#### **Option B: For DRACUT users (EndeavourOS)**
Create a configuration file at `/etc/dracut.conf.d/kms.conf`:
* **Content**: `force_drivers+=" amdgpu "` (or `i915` / `xe`)
* **Then run**: `sudo dracut-rebuild`

### 2. Service Status
If the drivers are fine but Steam doesn't start, check the user service status from a TTY:
`systemctl --user status steamos-gamemode.service`

### 3. The "Parachute"
If the TTY1 login fails, the launcher's **10-Second Watchdog** will attempt to log the error. Check the global log for details:
`cat /var/log/steamos-diy.log`

---

> [!WARNING]
> **Manual Reversion**: If you wish to go back to a traditional Display Manager, you must re-enable your DM service (e.g., `sudo systemctl enable sddm`) and remove the Getty override at `/etc/systemd/system/getty@tty1.service.d/`.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)