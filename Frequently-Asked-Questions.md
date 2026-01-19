## **❓ Frequently Asked Questions (FAQ)**
Everything you need to know about using the SteamOS Switcher on your Linux system.


---


## **🎮 General Usage:**


**Q: How do I switch between Gaming Mode and Desktop Mode?**

 - **From Desktop to Gaming Mode**: Click the "**Return to Gaming Mode**" icon on your KDE Plasma desktop/Menù.

 - **From Gaming Mode to Desktop**: Press the `Steam` button, go to `Power`, and select "**Switch to Desktop**".

**Q: Is my game progress safe when I switch?**

- **A**: Yes. The script `os-session-select` is designed to signal Steam for a graceful shutdown. This triggers **Steam Cloud Sync**, ensuring your save games are uploaded before the session terminates.

**Q: Does this work with NVIDIA GPUs?**

- **A**: While the scripts are primarily optimized for **AMD (Mesa/Vulkan)**, they can work on NVIDIA with the `nvidia-open` drivers. However, Gamescope features like HDR and VRR may have limited support.

## **🛠️ Technical Details**:


**Q: Why does the screen flicker or go black during the switch?**

- **A**: This is normal. The switcher stops the current Display Manager (SDDM) and starts a new Wayland compositor (Gamescope). We use `systemd-run` to ensure the transition is handled safely in the background.

`**Q: Why do I see "SteamOS" update options in the settings?**`

- **A**: The `steamos-helpers` scripts spoof a Valve-like environment. This "tricks" Steam into showing Gaming Mode UI features (TDP, refresh rate, etc.). The steamos-update shim will simply report "System up to date."

**Q: Can I change the resolution or refresh rate of the Gaming Mode?**

- **A**: Yes. You can edit the user configuration section at the top of ```/usr/local/bin/steamos-session-launch```. Adjust the `TARGET_WIDTH`, `TARGET_HEIGHT`, and `REFRESH_RATE` variables.


---
⬅️ [Back to Home](https://github.com/dlucca1986/SteamOS-Like-Session-Switcher-for-Linux-Desktop/wiki) :