[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Performance](https://img.shields.io/badge/Performance-Zero%20Overhead-orange.svg)](#)

> **This page explains how the system bypasses traditional Display Managers (like SDDM or GDM).** > By leveraging systemd overrides and shell profile triggers, we achieve a direct-to-GPU boot process that mimics the behavior of a dedicated gaming console.

---

## 🛠️ 1. The Systemd Override (TTY1 Autologin)

Instead of a login screen, we use a **systemd drop-in configuration** to tell the system: *"Log this user in automatically on TTY1 as soon as the kernel is ready."*

**Path:** `/etc/systemd/system/getty@tty1.service.d/override.conf`

```ini
[Service]
# Resetting the original ExecStart from the default getty service
ExecStart=

# The installer replaces [USERNAME] with your actual user during setup.
# The '-' before the path tells systemd to ignore the exit code if it fails.
ExecStart=-/sbin/agetty --skip-login --nonewline --noissue --autologin [USERNAME] --noclear %I $TERM
```

🔍 Breakdown of the flags:
--skip-login: Skips the username/password prompt.

--nonewline --noissue: Keeps the boot sequence clean from system messages.

--autologin: The "magic" flag that boots directly into the user session.

--noclear: Prevents the screen from flickering or clearing during the handover from the kernel to the shell.

---

🚀 2. The Bash Profile Trigger
Once the user is logged in automatically, we need a way to start the Steam session. We use the ~/.bash_profile as our Entry Point.

Logic implemented in ~/.bash_profile:

```
# Check if we are on TTY1 (and not in an SSH session or Terminal)
if [[ -z $DISPLAY && $(tty) == /dev/tty1 ]]; then
    # Source the Master Config (SSOTH)
    source /etc/default/steamos-diy
    
    # Launch the supervisor loop
    exec steamos-session-launch
fi
```

Gemini said
Questa è una delle parti più "magiche" del tuo progetto: come trasformare Linux in una console che si accende e va diretta al gioco senza chiedere password o mostrare desktop.

Ecco la bozza per la pagina Zero-DM Setup, coerente con lo stile delle altre.

⚡ Zero-DM Setup & TTY1 Autologin
This page explains how the system bypasses traditional Display Managers (like SDDM or GDM). > By leveraging systemd overrides and shell profile triggers, we achieve a direct-to-GPU boot process that mimics the behavior of a dedicated gaming console.

🛠️ 1. The Systemd Override (TTY1 Autologin)
Instead of a login screen, we use a systemd drop-in configuration to tell the system: "Log this user in automatically on TTY1 as soon as the kernel is ready."

Path: /etc/systemd/system/getty@tty1.service.d/override.conf

Ini, TOML
[Service]
# Resetting the original ExecStart from the default getty service
ExecStart=

# The installer replaces [USERNAME] with your actual user.
# The '-' tells systemd to ignore the exit code if it fails.
ExecStart=-/sbin/agetty --skip-login --nonewline --noissue --autologin [USERNAME] --noclear %I $TERM
🔍 Breakdown of the flags:
--skip-login: Skips the username/password prompt.

--nonewline --noissue: Keeps the boot sequence clean from system messages.

--autologin: The "magic" flag that boots directly into the user session.

--noclear: Prevents the screen from flickering or clearing during the handover from the kernel to the shell.

🚀 2. The Bash Profile Trigger
Once the user is logged in automatically, we need a way to start the Steam session. We use the ~/.bash_profile as our Entry Point.

Logic implemented in ~/.bash_profile:

Bash
# Check if we are on TTY1 (and not in an SSH session or Terminal)
if [[ -z $DISPLAY && $(tty) == /dev/tty1 ]]; then
    # Source the Master Config (SSOTH)
    source /etc/default/steamos-diy
    
    # Launch the supervisor loop
    exec steamos-session-launch
fi
Why this is superior to a Display Manager:
Zero Resource Waste: No background X11/Wayland sessions are running before you start the game.

Direct GPU Access: Gamescope gets exclusive control over the TTY, reducing input lag and potential crashes.

Immersive Experience: The user never sees a "Linux Desktop" unless they explicitly choose to switch to it.

---

Gemini said
Questa è una delle parti più "magiche" del tuo progetto: come trasformare Linux in una console che si accende e va diretta al gioco senza chiedere password o mostrare desktop.

Ecco la bozza per la pagina Zero-DM Setup, coerente con lo stile delle altre.

⚡ Zero-DM Setup & TTY1 Autologin
This page explains how the system bypasses traditional Display Managers (like SDDM or GDM). > By leveraging systemd overrides and shell profile triggers, we achieve a direct-to-GPU boot process that mimics the behavior of a dedicated gaming console.

🛠️ 1. The Systemd Override (TTY1 Autologin)
Instead of a login screen, we use a systemd drop-in configuration to tell the system: "Log this user in automatically on TTY1 as soon as the kernel is ready."

Path: /etc/systemd/system/getty@tty1.service.d/override.conf

Ini, TOML
[Service]
# Resetting the original ExecStart from the default getty service
ExecStart=

# The installer replaces [USERNAME] with your actual user.
# The '-' tells systemd to ignore the exit code if it fails.
ExecStart=-/sbin/agetty --skip-login --nonewline --noissue --autologin [USERNAME] --noclear %I $TERM
🔍 Breakdown of the flags:
--skip-login: Skips the username/password prompt.

--nonewline --noissue: Keeps the boot sequence clean from system messages.

--autologin: The "magic" flag that boots directly into the user session.

--noclear: Prevents the screen from flickering or clearing during the handover from the kernel to the shell.

🚀 2. The Bash Profile Trigger
Once the user is logged in automatically, we need a way to start the Steam session. We use the ~/.bash_profile as our Entry Point.

Logic implemented in ~/.bash_profile:

Bash
# Check if we are on TTY1 (and not in an SSH session or Terminal)
if [[ -z $DISPLAY && $(tty) == /dev/tty1 ]]; then
    # Source the Master Config (SSOTH)
    source /etc/default/steamos-diy
    
    # Launch the supervisor loop
    exec steamos-session-launch
fi
Why this is superior to a Display Manager:
Zero Resource Waste: No background X11/Wayland sessions are running before you start the game.

Direct GPU Access: Gamescope gets exclusive control over the TTY, reducing input lag and potential crashes.

Immersive Experience: The user never sees a "Linux Desktop" unless they explicitly choose to switch to it.

🔄 3. The Handover Workflow
Boot: The Linux kernel starts and loads drivers (Early KMS).

Autologin: agetty logs you in on TTY1 without asking for credentials.

Detection: Your shell profile sees you are on TTY1 and realizes you aren't in a GUI yet.

Execution: The steamos-session-launch takes over and starts the Gamescope loop.

---

🛡️ Security Note
Since this is a gaming console environment, Autologin is enabled for convenience. However:

The autologin is restricted to TTY1.

Physical access to the machine is required.

Remote access (SSH) still requires standard password/key authentication.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)

