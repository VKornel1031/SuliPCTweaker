<div align="center">

<pre>
 ___      _ _ ___  ___ _____                 _
/ __|_  _| (_) _ \/ __|_   _|_ __ _____ __ _| |_____ _ _
\__ \ || | | |  _/ (__  | | \ V  V / -_) _` | / / -_) '_|
|___/\_,_|_|_|_|  \___| |_|  \_/\_/\___\__,_|_\_\___|_|
</pre>

# SuliPCTweaker

**Windows settings in one keyboard-driven dashboard.**

Adjust your display, desktop, taskbar, and input settings from the terminal.

![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)
![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB)

[Download](./SuliPCTweaker.cmd) · [Installation](#installation) · [Features](#features) · [Keyboard shortcuts](#keyboard-shortcuts)

</div>

## What is SuliPCTweaker?

SuliPCTweaker groups common Windows tweaks into five tabs and shows current values for many settings. It runs from a single launcher under your Windows user account.

## Installation

1. Install [Python 3.10 or later for Windows](https://www.python.org/downloads/windows/). If the installer offers **Add Python to PATH**, enable it.
2. Open [SuliPCTweaker.cmd](./SuliPCTweaker.cmd) on GitHub and choose **Download raw file**.
3. Double-click `SuliPCTweaker.cmd` to launch the dashboard.

The launcher extracts its bundled files to a temporary directory. Administrator access and pip packages are unnecessary. Some options depend on your Windows version, hardware, or system policy.

Run this from Command Prompt in the folder containing the launcher to skip the startup animation.

```bat
SuliPCTweaker.cmd --no-intro
```

## Features

| Tab | What you can change |
| --- | --- |
| Display | Scan supported modes and adjust resolution, refresh rate, rotation, software brightness, and night tint. |
| Appearance | Change light and dark themes, accent colors, and transparency, or set up an image or solid-color wallpaper layer. |
| Taskbar | Adjust search, auto-hide, File Explorer view, and visual effects. Taskbar options vary by Windows profile. |
| Input | Adjust mouse acceleration, pointer speed and style, scrolling, mouse buttons, keyboard repeat, and Game Mode. |
| Presets | Cycle through Gaming, Clean Dark, Night Study, and Defaults. This tab also includes volume, power plans, clipboard clearing, and backup and reset commands. |

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `A`–`E` | Switch tabs |
| `↑` / `↓`, then `Enter` | Select and run an action |
| `1`–`9` | Run an action in the current tab |
| `L` | View session activity |
| `F` | Refresh current settings |
| `O` | Switch between Windows 10 and Windows 11 profiles |
| `R` | Restart Windows Explorer |
| `X` | Run the panic failsafe |
| `Q` | Quit |

## Display rollback and backups

- When a display change opens the confirmation prompt, press `Y` within 10 seconds to keep it. Press `N` or `Esc`, or let the timer expire, to revert.
- The app creates an initial snapshot if one does not already exist. **Presets → Save backup snapshot** overwrites `%LOCALAPPDATA%\Win11Tui_Backup.txt` with the current display mode, selected mouse and keyboard settings, and visual effects settings.
- **Presets → Restore saved backup** restores those saved settings, resets software brightness and tint, and clears the wallpaper layer. The panic failsafe falls back to stock defaults if the snapshot is missing.

<div align="center">

**Made By Kodi ❤️**

</div>
