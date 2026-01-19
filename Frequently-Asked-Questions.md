❓ Frequently Asked Questions (FAQ)
Everything you need to know about using the SteamOS Switcher on your Linux system.

🎮 General Usage
How do I switch between Gaming Mode and Desktop Mode?
From Desktop to Gaming Mode: Click the "Return to Gaming Mode" icon on your KDE Plasma desktop.

From Gaming Mode to Desktop: Press the Steam button, go to Power, and select "Switch to Desktop".

Is my game progress safe when I switch?
Yes. The script os-session-select is designed to signal Steam for a graceful shutdown. This triggers Steam Cloud Sync, ensuring your save games are uploaded before the session terminates.

Does this work with NVIDIA GPUs?
While the scripts are primarily optimized for AMD (Mesa/Vulkan) to match the Steam Deck experience, they can work on NVIDIA with the nvidia-open drivers. However, Gamescope features like HDR and VRR may have limited support depending on your specific driver version.

🛠️ Technical Details
Why does the screen flicker or go black for a few seconds during the switch?
This is normal. The switcher is stopping the current Display Manager (SDDM) and starting a completely new Wayland compositor (Gamescope). We use systemd-run to ensure the transition is handled safely in the background.

Why do I see "SteamOS" update options in the settings?
The steamos-helpers scripts spoof a Valve-like environment. This "tricks" Steam into showing the Gaming Mode UI features (TDP, refresh rate, etc.). Clicking update won't harm your Arch Linux system; the steamos-update shim will simply report "System up to date."

Can I change the resolution or refresh rate of the Gaming Mode?
Yes. You can edit the user configuration section at the top of /usr/local/bin/steamos-session-launch. Adjust the TARGET_WIDTH, TARGET_HEIGHT, and REFRESH_RATE variables to match your monitor's specs.

⚠️ Troubleshooting
The "Return to Gaming Mode" icon disappeared. What should I do?
The installer keeps a backup template in /usr/share/steamos-switcher/GameMode.desktop. Simply copy it back to your ~/Desktop folder:

Bash

cp /usr/share/steamos-switcher/GameMode.desktop ~/Desktop/
chmod +x ~/Desktop/GameMode.desktop
I'm stuck in Gaming Mode and can't go back to the Desktop. Help!
If the UI button fails, you can force a switch via the TTY:

Press Ctrl + Alt + F3.

Login with your username.

Run: os-session-select plasma.

The system will restart the session into KDE Plasma.

Why am I being asked for a password when switching?
This usually means the Sudoers rule wasn't applied correctly. Ensure the file /etc/sudoers.d/steamos-switcher exists and contains the correct paths to your scripts in /usr/local/bin/.

🔒 Security
Is this script safe? Does it have root access?
The scripts only use elevated privileges (via sudo) for two specific tasks: modifying the SDDM autologin file and restarting the SDDM service. All other logic runs with standard user permissions. The source code is 100% transparent and bash-based.

[⬅️ Back to Home](https://github.com/dlucca1986/SteamOS-Like-Session-Switcher-for-Linux-Desktop/wiki)