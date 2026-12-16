# Titan Launcher — RU Edition

Official **release repository** for the RU edition of **Titan Launcher** (Titan Cockpit Launcher) for Dongfeng Aeolus Shine / Qinggan head units.

> This repository is release-only. Source code is not published here.

## Download

Get the latest APK from **[Releases](https://github.com/Saed-magdy/Titan-Launcher-RU/releases/latest)**.

Current version: **v3.2.23** (`Titan_Launcher_RU_v3.2.23.apk`)

**Changelog:** see [CHANGELOG.md](CHANGELOG.md) for the full feature list and release notes.

## Features

- English + Russian UI, portrait 960×1080 head-unit layout
- 3D vehicle view, CAN telemetry (speed, gear, fuel), media (Shine Wave), climate, trip computer, weather
- Free mode + **Titan PRO** with offline activation
- **PRO features:** Main Screen Components, 360° dashcam suite, widget pages, Smart 360, Smart Lock Control
- Encrypted assets and native security core; R8-obfuscated Java

## Install

1. Download the APK from Releases.
2. Install on the head unit:
   ```
   adb install -r Titan_Launcher_RU_v3.2.23.apk
   ```
   or copy it to a USB stick and open it on the car screen.
3. Requires Android 8.1+ (API 27), armv7.

## Titan PRO activation

1. Open **Settings → Updates & Backup → Titan PRO Subscription**.
2. Copy your **Car ID** (`TITAN-XXXX-XXXX`).
3. Send it to the developer and receive an offline activation code (`TP1-...`).
4. Enter the code and tap **Activate**.

Online activation is not available; all activation is offline.

## Safety

This is an independent project, not affiliated with or endorsed by Dongfeng Motor, Qinggan, or any vehicle manufacturer. Use at your own risk. Do not operate the screen while driving.

## Links

- AR edition releases: https://github.com/Saed-magdy/Titan-Launcher/releases
- Contact: saedmagdysms@gmail.com