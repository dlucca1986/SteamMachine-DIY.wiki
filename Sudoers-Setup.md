# 🛡️ Sudoers Setup (Seamless Switching)

To allow a seamless transition between **Gaming Mode** and **Desktop Mode**, the system needs permission to switch sessions without asking for a password. 

In Gaming Mode, password prompts are often invisible or inaccessible, which would cause the system to hang. By creating a small "exception rule," we can make the switch instant and safe.

---

### ⚡ Automatic Configuration (Recommended)

The cleanest way to handle permissions is to create a separate file in `/etc/sudoers.d/`. This keeps your main system configuration untouched.

Run this command in your terminal:

```bash
echo "$USER ALL=(ALL) NOPASSWD: /usr/local/bin/os-session-select, /usr/local/bin/set-sddm-session, /usr/bin/systemctl restart sddm, /usr/bin/tee /etc/sddm.conf.d/steamos-switcher.conf" | sudo tee /etc/sudoers.d/steamos-switcher
```

### 🔍 Why is this the "Clean" way?

- Non-Invasive: It doesn't modify your main /etc/sudoers file. It creates a dedicated file called steamos-switcher.

- Granular Control: It only grants passwordless access to the specific commands needed for the session switch. Everything else on your system remains protected by your password.

- Easy Uninstallation: If you ever decide to remove the switcher, you can simply delete the rule with: sudo rm /etc/sudoers.d/steamos-switcher

### 🛠️ Manual Verification

After running the command, you can verify that the rule is active by checking the file content:


```
sudo cat /etc/sudoers.d/steamos-switcher
```

The output should show your username followed by the paths to the session scripts and the SDDM restart command.

---

⬅️ [Back to Home](https://github.com/dlucca1986/SteamOS-Like-Session-Switcher-for-Linux-Desktop/wiki) :