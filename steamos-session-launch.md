## 🚀 steamos-session-launch: The 

steamos-session-launch is the intelligent orchestrator of your gaming session. Its job is to launch Steam within Gamescope, ensuring that the session always starts, regardless of user configuration errors or hardware limitations.

🛠️ What does it do?
The script manages the transition between the Desktop (KDE/GNOME) and the Gaming Mode. Its main functions are:

Configuration Loading: It reads your preferences from the config file.

Intelligent Validation: It "scrubs" parameters to prevent software conflicts.

Hardware Awareness: It automatically adapts to the actual physical resolution of your monitor.

Auto-Recovery (Watchdog): If the session crashes, it restores the system in Safe Mode.

🧠 How it Works (The 3 Layers of Security)
The launcher doesn't just run a command; it performs a cascaded safety check:

1. Layer: Argument Scrubbing
Inspired by the ScopeBuddy logic, if you manually enter flags in CUSTOM_ARGS that are known to break a standalone session (such as --steam or -e), the script removes them silently. This ensures Gamescope doesn't receive redundant instructions that would cause an immediate failure.

2. Layer: Hardware Awareness
The script directly queries the Linux kernel (/sys/class/drm/) to determine the maximum physical resolution of your screen.

Example: If you set 4K in the config file but connect the PC to a 1080p monitor (or your mini-laptop’s 720p panel), the script corrects the values before launching to prevent a "No Signal" or "Out of Range" black screen.

3. Layer: The Watchdog (Heartbeat Monitor)
After launching, the script monitors the process for 3 seconds. If Gamescope dies during this interval, the script recognizes that the video parameters were incompatible, renames the corrupted config file to .broken, and launches an emergency session.