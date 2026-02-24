# 🛰️ Boot Sequence & Systemd Architecture

[![Version](https://img.shields.io/badge/Version-1.5.0-green.svg)](https://github.com/dlucca1986/SteamMachine-DIY)
[![Logic](https://img.shields.io/badge/Logic-Systemd%20Service%20Architecture-blue.svg)](#)

This page explains how SteamMachine-DIY achieves a **Display Manager-less boot**. By replacing traditional login managers (GDM/SDDM) with a dedicated systemd service, we ensure a "direct-to-GPU" experience with zero overhead and professional session handling.

---

## 🏗️ 1. The Graphical Target Integration
Traditional Linux desktops rely on a Display Manager to reach the `graphical.target`. SteamMachine-DIY overrides this flow:

* **Target Locking**: The installer sets the system default to `graphical.target`.
* **Service Hijacking**: We disable standard Display Managers and inject `steamos_diy.service` as the primary provider for the graphical session.
* **Hard Lock**: The service is linked directly into `/etc/systemd/system/graphical.target.wants/`, ensuring it starts as soon as the GPU drivers are ready.

---

## 🚀 2. The Core Service (`steamos_diy.service`)
Instead of a simple autologin script, we use a formal systemd service unit. This allows for better process supervision and security.

**Key features of our implementation:**
* **PAM Integration**: By using `PAMName=login`, the service initializes a real user session. This grants the system permission to access sound (Pipewire/ALSA) and hardware acceleration without root.
* **TTY Exclusive Control**: The service takes control of `/dev/tty1`, preventing "blinking cursors" or kernel messages from interrupting the splash transition.
* **Automatic Recovery**: If the session crashes, systemd's `Restart=always` policy attempts to recover the UI within 2 seconds.

---

## 🎨 3. Splash Boot & Visual Handover
To achieve a "Console-like" flicker-free boot, the system follows this chain:

1. **Early KMS**: The GPU driver (amdgpu/i915/nouveau) is loaded inside the `initramfs`.
2. **Silent Boot**: The installer assumes the use of kernel parameters like `quiet loglevel=3 rd.systemd.show_status=auto rd.udev.log_level=3`.
3. **Seamless Transition**:
   * The Kernel shows the vendor logo (BGRT).
   * Systemd starts `steamos_diy.service` in the background.
   * Gamescope takes over the frame buffer immediately, replacing the boot logo with the Steam Deck animation.

---

## 🔄 4. Why this is superior to Display Managers
| Feature | Traditional DM (SDDM/GDM) | SteamMachine-DIY |
| :--- | :--- | :--- |
| **Resources** | High (Background GUI processes) | **Zero** (Only the game runs) |
| **Input Lag** | Higher (Multiple layers) | **Minimal** (Direct TTY Control) |
| **Boot Speed** | Slower (Wait for DM to load) | **Instant** (Parallel Service Start) |
| **Stability** | Depends on X11/Wayland server | **Isolated** (Atomic Session) |

---

## 🛡️ Security & Remote Access
* **TTY1 Isolation**: Autologin is strictly hardware-bound to TTY1.
* **No Password Prompt**: The machine boots directly to the session for a console experience.
* **Remote Security**: SSH and other network services remain fully protected by standard password/key authentication.

---
[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)