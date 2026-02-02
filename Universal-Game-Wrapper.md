# 🎮 Universal Game Wrapper (sdy)

The `sdy` script is an intelligent wrapper designed to sit between Steam and your games. It handles environment injection, per-game configurations, and advanced diagnostics without ever touching Steam's internal files.

---

## 🚀 1. What does it do?

When you launch a game through `sdy`, it performs three critical tasks:
1. **Dynamic Profiling**: It identifies the game and looks for a specific configuration file in `~/.config/steamos-diy/games/`.
2. **Command Injection**: It injects prefixes (like `mangohud` or `gamemoderun`) and extra arguments dynamically.
3. **Diagnostic Sync**: It places a "Marker" in Steam's internal logs, allowing the system to extract specific game errors into the Global Log (`/var/log/steamos-diy.log`).

---

## 🛠️ 2. How to use it

To enable the wrapper for a specific game in Steam:

1. Right-click the game in your **Library** -> **Properties**.
2. In the **Launch Options** field, enter:
   ```bash
   sdy %command%