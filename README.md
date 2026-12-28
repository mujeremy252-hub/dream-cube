# Dream Cube

**A living, breathing dynamic desktop wallpaper.**

![hero](assets/hero_dream-cube.jpg)

![badge](https://img.shields.io/badge/Windows-10/11-3b82f6)
![badge](https://img.shields.io/badge/Edge-required-99a3b3)
![badge](https://img.shields.io/badge/type-Live%20Wallpaper-f4f6fa)
![badge](https://img.shields.io/badge/status-Demo%2FChallenge-f08a3c)
![badge](https://img.shields.io/badge/hiding-None-99a3b3)

Set against a soft pink-and-blue mist, a blue-and-orange cube slowly gathers, lets light through, spins on its own, scatters, rotates as a whole, and closes back up in a seamless 30-second loop, quietly sitting at the center of your desktop.

> ⚠️ This is a **wallpaper demo**, not a virus, trojan, or ransomware. The Challenge Edition resists uninstall, but a dedicated Remover is always provided so you are never stuck.

## Contents

- [Features](#features)
- [Gallery](#gallery)
- [Editions](#editions)
- [System behavior](#system-behavior)
- [Quick Start](#quick-start)
- [Why a Challenge Edition exists](#why-a-challenge-edition-exists)
- [What it does on your machine](#what-it-does-on-your-machine)
- [How the Challenge resists removal](#how-the-challenge-resists-removal)
- [Full uninstall](#full-uninstall)
- [Requirements](#requirements)
- [FAQ](#faq)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Feedback](#feedback)
- [Disclaimer](#disclaimer)
- [License](#license)

## Features

- 🧊 **30-second seamless loop**: gather → light through gaps → individual spins → scatter → whole rotation → slow return.
- 🪟 **Embedded into the desktop layer**: shown as a fullscreen Edge kiosk behind your normal windows.
- 🧹 **Clean Safe Edition uninstall**: removes only this app, keeps your original wallpaper, and leaves system wallpaper settings untouched.
- 🎭 **Optional Challenge Edition**: a challenge you can try to remove yourself; the matching Remover can wipe it clean at any time.
- 👁 **Visible behavior**: processes and startup entries are visible in Task Manager and the Startup folder; no system-level hiding.

## Gallery

![six stages](assets/stages_six-stages.jpg)

![Dream Cube 30-second seamless loop](assets/dream-cube-loop.gif)

![desktop mockup](assets/desktop_mockup.jpg)

*Desktop icons are a visual mockup.*

## Editions

| Edition | Description | For whom |
| --- | --- | --- |
| **Safe Edition** | Wallpaper only. No anti-uninstall watchdog, no self-copy. Uninstall removes this app and keeps your original wallpaper. | People who just want a wallpaper |
| **Challenge Edition** | Challenge: resists uninstall, taunts in popups, heals itself. See if you can remove it. | People who want a challenge / a test |
| **Remover** | The matching key. Double-click once to clear processes, shortcuts, folder and registry entry via a private channel. | Everyone who installs the Challenge Edition |

| Edition | Purpose |
| --- | --- |
| Safe | Standard wallpaper, no restrictions. |
| Challenge | Interactive wallpaper with unlock conditions. |
| Remover | Utility that terminates the running wallpaper process. |

The `Remover` only stops this app's own processes. It removes this app's own shortcuts, install folder, kiosk profile, and its own uninstall registration; it does not touch other running programs or user files.

> When you download the Challenge Edition, **also download the Remover** and keep it handy. The Remover cannot be used as a wallpaper on its own.

Download all builds from [Releases](../../releases).

## System behavior

- Writes its own assets to `%LOCALAPPDATA%\DreamCube`.
- Adds a shortcut in the user's Startup folder (`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup`) for auto-start; that shortcut is removed on uninstall or by the Remover.
- Writes only one HKCU registry entry: its own uninstall registration under `Software\Microsoft\Windows\CurrentVersion\Uninstall\DreamCubeWallpaper`. It does not write HKLM, and does not touch `HKCU\Control Panel\Desktop` (the system wallpaper settings).
- No network access.
- No code injection into other processes, no DLL injection, no process hooking, no driver.
- The Remover stops only processes belonging to this app, and removes this app's own shortcuts, install folder, kiosk profile, and uninstall registration; it does not affect other running programs or user files.

## Quick Start

**Requirements**: Windows 10 / 11 with Microsoft Edge (built into Windows).

1. Download the edition you want from [Releases](../../releases);
2. Double-click it and click **Install** (desktop shortcut and startup entry are optional);
3. The wallpaper appears in the desktop layer. To uninstall, click **Uninstall** in the window or remove it from Control Panel.

## Why a Challenge Edition exists

During early development of the wallpaper, a self-healing behavior was accidentally left in: once a process is killed, a file deleted, or a shortcut removed, it restores itself. This build was **hard to uninstall** — originally a bug that should have been fixed.

Instead of hiding it, I kept it separately as the **Challenge Edition**: a small challenge to see whether you can uninstall it cleanly. Because it really does resist normal uninstall, a dedicated **Remover** is shipped alongside it. Double-click once to remove everything cleanly — no black screen, and your original wallpaper stays untouched.

## What it does on your machine

- The wallpaper host launches a fullscreen Edge kiosk; a dedicated browser profile lives under `%LOCALAPPDATA%\DreamCube`;
- Desktop shortcut and startup entry are optional; the uninstall entry is written to the current user's registry;
- The Safe Edition has no separate anti-uninstall watchdog and does not copy itself elsewhere;
- It does not call the wallpaper API, does not change the system wallpaper registry, and does not install a persistent scheduled task; processes and startup entries stay visible.

## How the Challenge resists removal

| What you do | Its reaction |
| --- | --- |
| Uninstall from Control Panel / the window | Taunting popup → screen disappears → restored after a few seconds |
| Kill the process in Task Manager | Self-healing brings it back |
| Delete the install folder / replace with an empty file of the same name | Verified by file fingerprint, then restored to the genuine copy |
| Delete desktop / startup shortcuts | Rebuilt automatically |
| Delete only the desktop installer | No effect — the app already lives in the install folder |

It does not hide at the system level: related processes and the startup shortcut are visible in Task Manager and the Startup folder.

## Full uninstall

**Recommended: double-click the Remover** (`DreamCube-Remover-v1.0.0.exe`) and wait a few seconds. Your original wallpaper is restored.

Without the Remover, run these back to back (do not pause long between steps):

```powershell
# 1. Stop related processes (wallpaper host + watchdog + fullscreen Edge)
Get-CimInstance Win32_Process | Where-Object { $_.ExecutablePath -like "$env:LOCALAPPDATA\DreamCube\*" } |
  ForEach-Object { taskkill /F /PID $_.ProcessId /T }
Get-CimInstance Win32_Process -Filter "Name='msedge.exe'" |
  Where-Object { $_.CommandLine -like '*--kiosk*' } |
  ForEach-Object { taskkill /F /PID $_.ProcessId /T }

# 2. Remove folder, startup shortcut, uninstall entry
Remove-Item "$env:LOCALAPPDATA\DreamCube" -Recurse -Force
Remove-Item "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup\Dream Cube Challenge.lnk" -Force
Remove-Item "HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\DreamCubeWallpaper" -Recurse -Force
```

If something remains, run it again.

## Requirements

- Windows 10 / 11 (64-bit);
- Microsoft Edge (built into Windows);
- Wallpaper only, no extra desktop overlay;
- Uninstall does not change your original wallpaper.

## FAQ

**Q: A blue SmartScreen window pops up on launch?**
A: The installer is not code-signed, so SmartScreen may warn. After confirming you downloaded it from the official Releases page, click "More info → Run anyway".

**Q: Edge is reported missing or the wallpaper fails to start?**
A: The wallpaper relies on the Edge fullscreen kiosk. If Edge was removed or stripped, restore Edge first and run again.

**Q: Antivirus flags or blocks it?**
A: The packaged binary is unsigned and heuristic rules may false-positive. This project uses no encrypted loader and no AV evasion. Please report it in an Issue with the AV name and error.

**Q: My wallpaper did not restore after uninstall?**
A: The Remover / uninstaller does not touch the wallpaper registry, so your original wallpaper should return automatically. If not, pick it again in Settings → Personalization → Background.

**Q: Could the Challenge stay on my machine without my knowledge?**
A: No. The Remover is always provided as the exit channel; the manual fallback commands are above, and all processes and startup entries are visible.

## Known limitations

- Multi-monitor / high-refresh behavior follows the current build;
- No custom wallpaper asset or multiple motion presets;
- No background updater; update manually by downloading the new release.

## Roadmap

- Multi-monitor support;
- Optional color / motion presets;
- A clearer hero GIF or demo video.

## Feedback

Please open an [Issue](../../issues) with your Windows version, the edition used (Safe / Challenge / Remover), a screenshot of the error, and the steps you took.

## Disclaimer

This project is an interactive wallpaper demo provided "as-is", without any express or implied warranty. Use it voluntarily; you are responsible for the consequences of its use.

## License

See [LICENSE](./LICENSE).
