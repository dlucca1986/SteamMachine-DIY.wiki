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


Certamente! Ecco il codice Markdown raw puro per la pagina ⚡ Systemd: Zero-DM Setup. Copia il contenuto del blocco sottostante direttamente nella tua Wiki:

Markdown
# ⚡ Systemd: Zero-DM Setup (DM-Less Architecture)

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

🔄 Session Management via Systemd Units
The heart of the "Zero-DM" setup is the relationship between the Gaming Mode and the Desktop Mode. We use Systemd User Units with a Conflicts logic to ensure only one interface is active at a time.

The Logic of Conflicts=
When you launch Gaming Mode, it explicitly "conflicts" with the Plasma Desktop service.

Systemd will automatically shut down all Plasma processes before starting Gamescope.

This ensures 100% of GPU resources are available to your games.