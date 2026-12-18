# Auralis Downloads

Auralis is a music app for Windows, macOS and Linux. It plays your own library, downloads music from Deezer, and draws a visualizer behind the player. It also makes playlist links and can run as a small server on your own network.

Auralis is closed-source software by LUDUS Software LLC. This repository holds official binary installers only. The source code is private.

## Download

| Platform | File | Notes |
| --- | --- | --- |
| Windows 10/11 (x64) | [Auralis-2.2.0-win-x64.exe](https://github.com/donovansteitz-jpg/Auralis-releases/releases/latest/download/Auralis-2.2.0-win-x64.exe) | Installer for Intel and AMD PCs |
| Windows 11 (arm64) | [Auralis-2.2.0-win-arm64.exe](https://github.com/donovansteitz-jpg/Auralis-releases/releases/latest/download/Auralis-2.2.0-win-arm64.exe) | Installer for Windows on ARM PCs |
| macOS (Apple silicon) | [Auralis-2.2.0-mac-arm64.dmg](https://github.com/donovansteitz-jpg/Auralis-releases/releases/latest/download/Auralis-2.2.0-mac-arm64.dmg) | For M1, M2, M3 and M4 |
| macOS (Intel) | [Auralis-2.2.0-mac-x64.dmg](https://github.com/donovansteitz-jpg/Auralis-releases/releases/latest/download/Auralis-2.2.0-mac-x64.dmg) | For Intel Macs |
| Linux (x64) | [Auralis-2.2.0-linux-x86_64.AppImage](https://github.com/donovansteitz-jpg/Auralis-releases/releases/latest/download/Auralis-2.2.0-linux-x86_64.AppImage) | AppImage for Intel and AMD PCs |
| Linux (arm64) | [Auralis-2.2.0-linux-arm64.AppImage](https://github.com/donovansteitz-jpg/Auralis-releases/releases/latest/download/Auralis-2.2.0-linux-arm64.AppImage) | AppImage for ARM PCs |

All files are on the [Releases page](https://github.com/donovansteitz-jpg/Auralis-releases/releases/latest). Older installers remain there too.

## Install

### Windows

1. Download the `.exe` file for your PC: `x64` for Intel and AMD, or `arm64` for Windows on ARM.
2. Run it. Windows SmartScreen may warn because the file is not signed. Choose **More info**, then **Run anyway**.
3. Choose an install folder and finish. Start Auralis from the Start menu.

### macOS

1. Download the `.dmg` for your Mac. Use `arm64` for Apple silicon and `x64` for Intel.
2. Open the image and drag **Auralis** to **Applications**.
3. The app is not signed. Open it once with Control-click (or right-click) and choose **Open**, then **Open** again. If macOS blocks it, open **System Settings > Privacy & Security** and choose **Open Anyway**.

### Linux

1. Download the `.AppImage` file for your PC: `x86_64` for Intel and AMD, or `arm64` for ARM.
2. Make it executable: `chmod +x Auralis-2.2.0-linux-x86_64.AppImage` or `chmod +x Auralis-2.2.0-linux-arm64.AppImage`.
3. Run it: `./Auralis-2.2.0-linux-x86_64.AppImage` or `./Auralis-2.2.0-linux-arm64.AppImage`.
4. If your system has no FUSE, run it with `--appimage-extract-and-run`.

The app is not signed yet. Windows SmartScreen and macOS Gatekeeper ask for a confirmation on the first start.

## License

Auralis is proprietary, closed-source software of LUDUS Software LLC. All rights reserved. You may install and use official binary installers. You may not copy, modify, reverse engineer or redistribute the Auralis source code.

Auralis includes third-party components with their own licenses, including deemix (GPL-3.0-or-later) and FFmpeg (GPL/LGPL, depending on the build). Their notices and source links are in `THIRD_PARTY_NOTICES` inside each installer.
