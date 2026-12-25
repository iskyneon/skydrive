# SkyDrive Launcher

[Русский](README.md) · **English**

**A modern home screen for automotive Android Car Boxes.**

Navigation, music, weather and the apps you need — on a single screen. SkyDrive turns your Android box into a customizable multimedia space suited to your car.

[**Download SkyDrive Launcher — APK**](https://raw.githubusercontent.com/iskyneon/skydrive/main/skydrive.latest.apk)

[![Version](https://img.shields.io/github/v/release/iskyneon/skydrive?style=flat-square&label=Version&color=2563EB)](https://github.com/iskyneon/skydrive/releases/latest) ![Free](https://img.shields.io/badge/Free-25855A?style=flat-square) ![Android 13 and later](https://img.shields.io/badge/Android%2013%2B-27834F?style=flat-square&logo=android&logoColor=white) ![No root](https://img.shields.io/badge/No%20root-475569?style=flat-square) ![English and Russian UI](https://img.shields.io/badge/EN%20%2F%20RU-8066BA?style=flat-square)

![SkyDrive Launcher — interface, apps, widgets and home screen customization](assets/skydrive-demo.gif)

## Your screen, your layout

- **Two apps at once.** For example, navigation and music side by side. Both run inside SkyDrive in their own interactive windows, without Android's split-screen divider.
- **Presets.** Create your own workspaces: one full-screen app, two apps side by side, an app with widgets, or a combination of widgets. Choose installed apps, arrange zones and adjust their proportions.
- **Quick-access dock.** Position it on the left, right, top or bottom, or hide it to make more room. The clock, date, weekday, mobile network and Wi-Fi indicators are always at hand while the dock is visible.
- **Control Center.** Tap the clock and connection indicators to open it in the larger preset zone. Wi-Fi, Bluetooth, mobile data, hotspot, VPN, volume and power. Direct system toggles are intended for compatible Carlinkit Ambient devices; VPN connection support depends on the client.
- **App library.** Browse installed apps, search, and launch them normally in full screen.
- **Immersive interface.** Rounded windows, translucent panels, a consistent dark theme and large controls designed for wide automotive displays.

## Built-in widgets

Widgets can replace an app or be combined in pairs within a zone.

| Widget | Features |
| --- | --- |
| **Weather** | Current temperature, conditions and a three-day forecast. Automatic city selection using location or manual selection. Hourly updates. |
| **Music** | Artwork, artist, track title and playback controls for compatible players including Yandex Music, Spotify and YouTube Music. |
| **Internet radio** | Station directory, popular stations and a personal favorites list for quick switching. |
| **News** | Headlines and available syndicated article text directly in the widget, without leaving SkyDrive. |
| **Exchange rates** | Official Bank of Russia FX rates, delayed Moscow Exchange currency quotes and major cryptocurrencies. Compact overview and dedicated tabs, refreshed every 15 minutes. |

Online widgets need an internet connection. Data availability depends on their respective providers. Third-party apps and news feeds retain their own language.

## An interface that changes with the time of day

Four original panoramic backgrounds: morning sunrise, bright daylight, evening sunset and moonlit night. SkyDrive can switch them automatically based on local time while retaining a comfortable dark interface. You can also select any background manually, including neutral graphite.

![SkyDrive Launcher — morning, day, evening and night](assets/day_state.png)

## Installation

SkyDrive is intended for compatible automotive Android AI Boxes running Android 13 or later. Its primary test platform is the **Carlinkit Ambient** with BRUXE firmware. Embedded windows and touch behavior may vary across devices and firmware.

1. [Download the latest APK](https://raw.githubusercontent.com/iskyneon/skydrive/main/skydrive.latest.apk) on your Android box and install it.
2. Launch SkyDrive. From 2.0.1, on matching Ambient firmware the app attempts native touch forwarding; Accessibility is not requested at startup. If touches do not work, open **Settings → Touch** to check the status or configure the fallback.
3. Open **Presets** and configure your home screen.
4. Starting with version 1.0.16, choose English or Russian in **Settings → Language** (initially **Настройки → Язык**).
5. To use SkyDrive instead of the factory home screen, choose it under **Settings → Home and auto-start**.

The music widget requires notification access, and automatic weather location requires location permission. Both are optional.

## Updates

**One-time migration from 1.x to 2.x.** The final [1.0.21 release](https://raw.githubusercontent.com/iskyneon/skydrive/main/skydrive.1.0.21.apk) explains the transition. Back up your settings, uninstall SkyDrive 1.x, install [SkyDrive 2.x from GitHub Releases](https://github.com/iskyneon/skydrive/releases/latest), restore settings and grant any required Android permissions again.

**From 2.0 onward**, install new versions in **Settings → Updates** without uninstalling. The 2.x OTA channel verifies an independent manifest signature from the original private SkyDrive release key, the APK hash, package, version and signing certificate. Android may request confirmation.

> **Important:** 2.x APKs use the publicly known AOSP development platform key matching Ambient. This key cannot protect Android against other APKs signed with it. Independent authentication protects the in-app OTA path only. Install exclusively from the official SkyDrive repository.

If SkyDrive is your default home screen, it launches at device startup and returns after a normal update, when supported by the firmware.

## Uninstalling

Open **Settings → SkyDrive → Uninstall SkyDrive**. If SkyDrive is the default home screen, first select the factory launcher in Android's system settings. Return to SkyDrive and confirm removal in Android. Other installed apps and their data remain on the device.

---

SkyDrive Launcher is distributed free of charge. It does not require its own account or subscription; third-party apps and online services may have their own terms of use.

Copyright © 2026 Skyneon. All rights reserved.
