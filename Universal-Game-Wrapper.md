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
   ```
That's it! From now on, sdy will manage that game's execution.

---

<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="6" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">⚙️ 3. Configuration &amp; Overrides</h2><p data-path-to-node="7" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The wrapper uses a hierarchical configuration system. Settings are loaded from two places:</p>
File | Scope | Purpose
-- | -- | --
global.conf | All Games | Global tweaks (e.g., always enable MangoHud).
<GameFolder>.conf | Specific Game | Per-game fixes (e.g., FOV fixes, specific Proton versions).

</body></html><!--EndFragment-->
</body>
</html>

Configuration Variables
Edit these files in ~/.config/steamos-diy/games/:

GAME_PRE_COMMAND: Commands to run before the game (e.g., mangohud gamemoderun).

GAME_ARGS: Arguments to append after the game executable (e.g., -novid -high).

[!TIP] Auto-Generation: You don't need to create these files manually! The first time you launch a game with sdy %command%, the wrapper will automatically create a template file named after the game folder.

---

## 🔍 4. Diagnostic Integration
The `sdy `wrapper is the source of the `[STEAM_ERR]` tags in your global log.

It uses the **SDY Marker** logic:

1. It marks the start of a session in `console-linux.txt`.

2. If the game crashes, the system watchdog looks for that marker.

3. Relevant errors are extracted and mirrored to `/var/log/steamos-diy.log` for easy debugging via the `sdy-steam` alias.

---

[⬅️ Back to Home](https://github.com/dlucca1986/SteamMachine-DIY/wiki)