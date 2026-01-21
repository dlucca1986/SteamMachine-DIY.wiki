## 🛡️ Sudoers Configuration

This document covers the security policies and permission overrides configured by the installer to enable seamless, passwordless transitions between Desktop and Gaming Mode.


---


## 🛡️ Automated Security Setup

To achieve a seamless transition between Gaming Mode and Desktop Mode, the system requires permission to switch display sessions without a password prompt.

Inside the Gamescope environment (Gaming Mode), password prompts cannot be displayed.

Without a specific bypass rule, the "Switch to Desktop" command would simply fail or result in a black screen.

The install.sh script handles this configuration automatically for you.

It creates a dedicated security policy files located at /etc/sudoers.d/steamos-switcher.

This is the professional way to handle permissions on Linux, as it leaves your main system configuration (/etc/sudoers) untouched.


---


## 🔍 What exactly was configured?
The installer grants passwordless execution only to these specific commands required to swap the session:

- `/usr/local/bin/set-sddm-session` : **(Handles the SDDM autologin change)**

- `/usr/local/bin/steamos-session-select` : **(Handles the session return logic)**

Scope: This allows the "Switch to Desktop" button to trigger the session change instantly.


---


## 🛠️ Manual Verification:
If you want to double-check the configuration or if the "Switch to Desktop" button isn't working as expected, you can verify the rule manually.

Run this command in your terminal:

```bash
sudo cat /etc/sudoers.d/steamos-switcher
```
The file will contain : 

```bash
ALL ALL=(ALL) NOPASSWD: /usr/local/bin/set-sddm-session
ALL ALL=(ALL) NOPASSWD: /usr/local/bin/steamos-session-select
```

💡 Tip: (%wheel refers to the administrator group on Arch Linux. If your user is part of this group, the rule is active.)


---


## 🛡️ Why is this safe?
Non-Invasive: It doesn't modify core system files. It lives in a dedicated directory.

Granular Security: It only authorizes the session switcher. It does not give full root access to your user or other applications.

Easy Removal: When you run uninstall.sh, this file is automatically deleted, restoring your system's original security state.


---


## ❓ Troubleshooting:
If you receive a "Permission Denied" error during a session switch:

- **Check Group Membership**: Ensure your user is part of the `wheel `group:

`groups $USER`

- **Verify File Permissions**: Sudo ignores policy files if they are too "open". 

The file must have **440** permissions. 

Check it with:

```bash
sudo ls -l /etc/sudoers.d/steamos-switcher (it should be -r--r----- or 440).
```

---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki) :