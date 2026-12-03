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
| Version | [0.2.3](https://github.com/ngankt2/appkiro.com/releases/tag/may-truc-zalo-v0.2.3) |
| Download | [MayTrucZalo_0.2.3_universal.dmg](https://github.com/ngankt2/appkiro.com/releases/download/may-truc-zalo-v0.2.3/MayTrucZalo_0.2.3_universal.dmg) |
| Operating system | macOS 13 or later |
| Architecture | Universal: Apple Silicon and Intel |
| Signing | Apple Developer ID, notarized by Apple |

Open the DMG, drag Máy trực Zalo into Applications, and launch the app. Quit any running copy from the menu bar icon (Thoát) before replacing it.

## Updates

The app checks for updates when it starts and every six hours, downloads signed updates, verifies them, and restarts itself. Updates are published on the stable channel [`updates/may-truc-zalo/latest.json`](../../updates/may-truc-zalo/latest.json) with release tags `may-truc-zalo-v<version>`.

Version 0.2.1 and earlier check a different update address; install version 0.2.2 or later manually once to receive updates from this channel.

## Release notes

- **0.2.3** (2026-12-03): cleaner startup screen that shows only the app icon and a single status line while connecting; the help FAQ is redesigned as a compact macOS-style list.
- **0.2.2** (2026-12-03): first release on this channel. Updates now come from this repository; fixes a crash when the shell builds the waiting-page window.

[Appkiro website](https://appkiro.com)
