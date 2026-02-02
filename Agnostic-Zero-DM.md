# ⚡ Systemd: Zero-DM Setup (DM-Less Architecture)

> [!TIP]
> This page refers to the **v3.1.0+** Zero-DM Setup.

In version 3.1.0, **SteamMachine-DIY** moves away from traditional Display Managers (SDDM, GDM, LightDM). By bypassing these layers, we eliminate X11/Wayland socket conflicts and ensure **Gamescope** has direct, exclusive access to the DRM (Direct Rendering Manager) master lease.

---

## 🏗️ How it Works: The TTY1 Autologin

The "Zero-DM" experience is powered by a specialized **Systemd Getty Override**. Instead of showing a login prompt, the system automatically logs in your user on the first virtual terminal (TTY1).

### 1. The Getty Override
The installer creates a drop-in configuration for the `getty` service at `/etc/systemd/system/getty@tty1.service.d/autologin.conf`:

```ini
[Service]
ExecStart=
ExecStart=-/sbin/agetty --autologin your_username --noclear %I $TERM