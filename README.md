<p align="center"><img src="logo.png" width="128" alt="Void AQW Client"></p>

# Void AQW Client

A fast, smooth player for **AdventureQuest Worlds** on **Windows, Linux and macOS**. No Flash
plugin and no Wine. It's a modified build of [Ruffle](https://ruffle.rs), the open-source Flash
Player emulator. It plays AQW straight from Artix's servers; no game files are included or changed.

## Download

Get the latest version from **[Releases](../../releases/latest)**:

| System | File |
| --- | --- |
| Windows 10/11 (64-bit) | `Void-AQW-Client-windows.zip` |
| Linux (64-bit Intel/AMD) | `Void-AQW-Client-linux.zip` |
| macOS 10.15 or newer on Intel, 11 or newer on Apple silicon | `Void-AQW-Client-macos-universal.zip` |

## Features

- Starts maximized and the picture fills the window. Press **F11** for full screen.
- Smooth motion (frame interpolation) is on from the first start, and 24 FPS is an extra step of
  Max FPS in the game's Options > Advanced Options.
- Right-click the game for Void's settings: Performance mode, Frame interpolation (with frame
  pacing and an FPS limit), Memory limit, Free memory now and Show FPS. Point at a setting to see
  what it does.
- Uses every CPU core for drawing, plus a separate render thread on all three systems.
- Tells you at the start when a newer version is out here (right-click the game > Update
  reminders turns that off).

## Install

### Windows
Unzip, open **Void AQW Client.exe** and log in as usual.

### Linux
Extract, then run **Void AQW Client** in the folder (double-click it, or `./"Void AQW Client"` in a
terminal). `Void.png` is the app's icon, for a menu
entry or shortcut.

Needs glibc 2.35 or newer (Ubuntu 22.04, Debian 12, Fedora 36 or newer), OpenSSL 3, fontconfig,
ALSA and a Vulkan driver. Without Vulkan, run `./"Void AQW Client" --graphics gl`.

### macOS
Needs macOS 10.15 Catalina or newer on Intel Macs, and macOS 11 Big Sur or newer on Apple silicon.
Unzip and move **Void AQW Client** to Applications. The app runs natively on Apple silicon and
on Intel.

The app isn't signed with a paid Apple certificate, so macOS blocks it the first time:
1. Click **Done**.
2. Open **System Settings > Privacy & Security** (on macOS 10.15 to 12: **System Preferences >
   Security & Privacy > General**).
3. Scroll down to the message about Void AQW Client, click **Open Anyway**, then confirm.

After that it opens normally. If macOS says it "is damaged and can't be opened", it isn't
damaged. Run this once in Terminal, then open it as usual:

```
xattr -cr "/Applications/Void AQW Client.app"
```

## Where your settings go

| System | Settings and saved characters | Log |
| --- | --- | --- |
| Windows | `%LOCALAPPDATA%\Void` | `%LOCALAPPDATA%\Void\log` |
| Linux | `~/.config/Void`, `~/.local/share/Void` | `~/.cache/Void/log` |
| macOS | `~/Library/Application Support/Void` | `~/Library/Caches/Void/log` |

On the first start, Void copies your saved characters and settings from an earlier Ruffle
player's folder, if there is one. That folder is left as it was.

## License

Void AQW Client is a modified build of Ruffle (MIT / Apache-2.0), based on skua-mugetsu, and is
licensed under the **GPL-3.0** ([LICENSE](LICENSE)). Third-party licenses are in
[LICENSES](LICENSES). The source required by the GPL is attached to each release as
`Void-AQW-Client_source.zip`.

## Disclaimer

Unofficial. Not affiliated with, endorsed by or supported by Artix Entertainment or the Ruffle
project. AdventureQuest Worlds is a trademark of Artix Entertainment. Use it at your own risk, and
check AQW's Terms of Service if you're unsure.
