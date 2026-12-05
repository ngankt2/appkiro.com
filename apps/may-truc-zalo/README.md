# Máy trực Zalo (Zalo Dispatch Station)

[App catalog](../README.md) · [Appkiro website](https://appkiro.com) · [Release and update guide](../../updates/README.md)

Máy trực Zalo is the desktop station for the Trợ thủ xe ghép trip distribution service. Operators keep it running on an office computer: it signs in to the service's Zalo accounts, collects ride offers from the selected Zalo groups, and sends the confirmations and pickup details that drivers request from the mobile app.

## Features

- Registers the computer with the Trợ thủ xe ghép server and shows the connection status of each system.
- Signs in to one or more Zalo accounts by QR code, each running in its own background process.
- Lets operators choose which Zalo groups to collect ride offers from.
- Sends driver requests and pickup-detail messages on behalf of the service, with a delivery log.
- Shows groups, conversations, and an exportable activity log; backs up local data with encryption.
- Starts at login, keeps running in the menu bar when its window is closed, and installs signed updates automatically.

## Download and installation

| Detail | Current release |
| --- | --- |
| Version | [0.2.5](https://github.com/ngankt2/appkiro.com/releases/tag/may-truc-zalo-v0.2.5) |
| macOS download | [MayTrucZalo_0.2.5_universal.dmg](https://github.com/ngankt2/appkiro.com/releases/download/may-truc-zalo-v0.2.5/MayTrucZalo_0.2.5_universal.dmg) — macOS 13 or later, Universal (Apple Silicon and Intel), Apple Developer ID, notarized |
| Windows download | [MayTrucZalo_0.2.5_x64-setup.exe](https://github.com/ngankt2/appkiro.com/releases/download/may-truc-zalo-v0.2.5/MayTrucZalo_0.2.5_x64-setup.exe) — Windows 10/11 x64, per-user installer (not Authenticode-signed yet) |

macOS: open the DMG, drag Máy trực Zalo into Applications, and launch the app. Quit any running copy from the menu bar icon (Thoát) before replacing it.

Windows: run the setup file. SmartScreen may show "Windows protected your PC" because the installer is not Authenticode-signed yet; choose More info → Run anyway. Later updates install automatically.

## Updates

The app checks for updates when it starts and every hour and downloads signed updates in the background. From 0.2.4 it then shows a large banner at the top of the window with an Update now button, a badge on Settings and the Dock icon, and an item in the tray menu; Settings → Updates also has a Check for updates button. If nobody clicks, the update installs itself after 30 minutes and the app restarts. Updates are published on the stable channel [`updates/may-truc-zalo/latest.json`](../../updates/may-truc-zalo/latest.json) with release tags `may-truc-zalo-v<version>`.

Version 0.2.1 and earlier check a different update address; install version 0.2.2 or later manually once to receive updates from this channel.

## Release notes

- **0.2.5** (2026-12-05): reports quoted replies in source groups so the server can remove ride offers that someone else already took from the resale list (and refund drivers when needed). Only the latest release is kept on GitHub; older releases were removed.
- **0.2.4** (2026-12-03): very visible update notice (banner with Update now, Settings badge, Dock badge, tray menu item) and an Updates section in Settings; hourly checks with automatic install after 30 minutes; first Windows build.
- **0.2.3** (2026-12-03): cleaner startup screen that shows only the app icon and a single status line while connecting; the help FAQ is redesigned as a compact macOS-style list.
- **0.2.2** (2026-12-03): first release on this channel. Updates now come from this repository; fixes a crash when the shell builds the waiting-page window.

[Appkiro website](https://appkiro.com)
