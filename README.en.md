# SkyDrive Launcher

[Русский](README.md) · **English**

**Navigation, music and widgets on one dashboard.** SkyDrive replaces the home screen on your Android car box. Save a layout for city driving and another for road trips, then switch between them with a single tap.

[**Download APK**](https://raw.githubusercontent.com/iskyneon/skydrive/main/skydrive.latest.apk) · [SkyDrive website](https://skydrive.one/) · [Release notes](https://github.com/iskyneon/skydrive/releases/latest) · [Installation](#installation) · [Updates](#updates)

[![Version](https://img.shields.io/github/v/release/iskyneon/skydrive?style=flat-square&label=Version&color=2563EB)](https://github.com/iskyneon/skydrive/releases/latest) ![Free](https://img.shields.io/badge/Free-25855A?style=flat-square) ![Android 13 and later](https://img.shields.io/badge/Android%2013%2B-27834F?style=flat-square&logo=android&logoColor=white) ![No root](https://img.shields.io/badge/No%20root-475569?style=flat-square) ![English and Russian UI](https://img.shields.io/badge/EN%20%2F%20RU-8066BA?style=flat-square)

![SkyDrive 2.1.0 demo showing navigation, music, weather, the control center, Quick Preset, the Combo widget, three windows and wallpaper selection](assets/skydrive-demo.en.gif)

*SkyDrive 2.1.0 interface mockups with sample data. The gold rings show where to tap.*

[Presets](#presets) · [Large screen](#large-screen) · [Widgets](#widgets) · [Controls](#controls) · [Appearance](#appearance) · [Compatibility](#compatibility) · [FAQ](#faq)

## Presets

A preset remembers your apps, widgets, window proportions and app scaling. Run two different apps side by side. Each window responds directly to touch, with no Android split-screen divider.

| Use case | What you see | Layout |
| --- | --- | --- |
| Navigation only | A map across the entire workspace | One zone |
| City driving | A map on the left, with music and weather stacked on the right | Two zones, 60:40 |
| Road trip | A map next to a narrow column with radio, weather, news and rates | Two zones, 70:30 with Combo |
| Wide display | Navigation, Yandex Music and a parking map in 2GIS | Three zones, In a row |

Look for **Quick Preset** on the dock, marked by two arrows forming a circle. Tap it to open the next available preset. After the last one, SkyDrive returns to the first, skipping layouts that don't fit the display.

### Set up a map with music and weather

1. Open **Presets → + New → Two zones**.
2. On the left, tap **App → Choose app** and select your navigation app.
3. On the right, tap **Widgets → + Choose widget → Music**, then **+ Second widget → Weather**.
4. Under **Screen proportions**, select **60:40** and tap **Save and open**. The map fills the left side from top to bottom. The two widgets share the right side equally.

To keep the full music app on the right, select it under **App** and tap **+ Bottom → Weather**. Give the forecast 30%, 38% or 50% of the height. Use **+ Top** to put it above the app.

## Large screen

Starting with [2.1.0](https://github.com/iskyneon/skydrive/releases/tag/2.1.0), you can run three apps at once or replace any of them with a widget. Large screen mode is optional. Turning it off keeps all your saved presets.

1. Go to **Settings → Appearance → Large screen → Enabled**.
2. Open **Presets → + New → Three zones** and choose an app or widget for each zone.
3. Choose a **Window layout** and tap **Save and open**.

| Layout | How it divides the workspace | When to use it |
| --- | --- | --- |
| **Auto** | SkyDrive picks a layout based on the aspect ratio, available space and DPI | A good starting point on any display |
| **Two on right** | The main window takes 62% of the width. The other two stack on the right | Landscape displays such as 16:10 |
| **Two below** | The top window takes 58% of the height. The other two share the bottom row | Square or portrait displays |
| **In a row** | Three full-height windows with a 50:25:25 split | Ultrawide displays such as 1920 × 720 |

**Adjusting the scale.** Your car may give the box only part of the display. Start at 180 under **App scaling · DPI** in the preset editor. Increase it for larger labels and buttons. If three windows won't fit, lower the DPI or hide the dock. There are six settings from 140 to 238.

## Widgets

| Widget | What you can do |
| --- | --- |
| **Combo** | Choose Widgets → Combo on either side. Exchange rates, five headlines, an hourly forecast and internet radio share a single column that takes up 30% of the screen. Tap a headline to read the story. |
| **Weather** | Pick a city or allow location access. See current conditions and a two- or three-day forecast depending on the widget's width. |
| **Music** | Choose a player such as Yandex Music or Spotify. Pause playback and skip tracks while keeping your map in view. |
| **Internet radio** | Search the station directory and use the pin icon to keep up to five favorites within reach, or use the popular stations list. |
| **News** | Choose feeds from RBC, TASS and RIA Novosti. Tap a headline to read the summary or article provided in the publisher's RSS feed. |
| **Exchange rates** | Switch between official Bank of Russia rates in rubles, delayed Moscow Exchange quotes and cryptocurrency prices in USD from Kraken. The active widget refreshes every 15 minutes. |

Live data and internet radio require an internet connection.

## Controls

- **Dock.** Pin the dock to any edge, or hide it and tap the narrow strip to bring it back. It shows the time, date, day of the week and network status. The active icon turns gold. Tap the four squares to find an installed app and open it full screen.
- **Control center.** Tap the clock to adjust the volume or access Wi-Fi, Bluetooth, mobile data, hotspot, VPN and power controls in the larger zone. The second window stays visible. Available controls depend on firmware and permissions. VPN also requires a compatible client.
- **Steering wheel buttons.** Open **Settings → Music** and enable **Media buttons**. While SkyDrive is open, compatible buttons let you skip tracks and pause or resume music and radio.

## Appearance

Choose a wallpaper and startup screen under **Settings → Appearance**. The interface stays dark with every wallpaper.

- **[From dawn to night](assets/day_state.png).** The panorama adapts to your display. Dawn starts at 06:00, daytime at 10:00, sunset at 17:00 and night at 21:00, all in local time.
- **My photo.** On the box, choose a JPG, PNG or WebP file up to 20 MB and 40 MP, with neither side longer than 8192 pixels. Choosing your own photo, Graphite or a fixed panorama turns off scheduled wallpaper changes.
- **Startup screen.** Keep the SkyDrive logo or pick from 144 car brands. On a cold start, the logo appears for 8 seconds by default. Tap to skip, set the duration up to 30 seconds or choose 0 to turn it off.

## Compatibility

The same APK has been tested on both boxes below. SkyDrive runs on the box, which connects to your car's display through a supported CarPlay or Android Auto mode. Your car's original infotainment system stays unchanged.

| Android car box | Android | Firmware |
| --- | --- | --- |
| Carlinkit Tbox Ambient | 13 | BRUXE |
| Ottocast OttoAibox P3 Pro | 13 | OttoDrive 3.0 |

Neither model requires root. On other boxes running Android 13 or later, embedded windows, touch input and system controls depend on the firmware. Check permissions under **Settings → Diagnostics**.

## Installation

Set up the home screen while parked. If you're running 1.x, [back up your settings first](#upgrading-from-1x).

1. [Download the APK](https://raw.githubusercontent.com/iskyneon/skydrive/main/skydrive.latest.apk) on the box or transfer it from your computer. Open it in **Downloads**. If Android prompts you, allow the browser or file manager to install the app.
2. Launch SkyDrive and choose English or Russian. You can change this later under **Settings → Language**.
3. Install the apps you want to use on the box. Tap **Create first preset**, choose a [layout](#presets) and tap **Save and open**.
4. For automatic startup, go to **Settings → Home and auto-start → Set as default launcher**. Select SkyDrive in Android to return to your saved preset when the box starts.

## Updates

**Over-the-air updates for 2.x.** Go to **Settings → Updates → Check**. If you already see **Update available**, tap it. Read the release notes, select **Download → Install with confirmation** and confirm the installation in Android.

> SkyDrive 2.x APKs use a publicly available AOSP test key. For manual installation, download the APK only from the official SkyDrive repository. The in-app updater separately verifies the [OTA manifest](latest-v2.json) signature and the APK's SHA-256 checksum.

### Upgrading from 1.x

The signing certificate changed, so the first upgrade requires a manual installation. The [last 1.x release](https://raw.githubusercontent.com/iskyneon/skydrive/main/skydrive.1.0.21.apk) also includes instructions.

1. **Before uninstalling**, go to **Settings → Backup and restore → Create backup**. Save the file in Downloads or on external storage.
2. If SkyDrive is your default home app, switch back to the original launcher. Uninstall SkyDrive 1.x and install the [current release](https://github.com/iskyneon/skydrive/releases/latest).
3. Open **Settings → Backup and restore → Restore from file**. Grant Android permissions again and set SkyDrive as your default home app if needed.

### Moving to a new box

Use **Settings → Backup and restore** to create a backup, then restore it on the new box. It includes presets, widgets, data source settings, language and appearance. Restoring replaces the current SkyDrive settings. Install apps, copy personal photos and grant permissions separately.

## FAQ

<details>
<summary>Which car boxes support SkyDrive?</summary>

SkyDrive has been tested on the Carlinkit Tbox Ambient with BRUXE firmware and the Ottocast OttoAibox P3 Pro. P3 Pro support starts with version 2.0.8. Embedded windows and system controls on other models depend on the firmware.

</details>

<details>
<summary>How do I update SkyDrive 2.x?</summary>

Open Settings → Updates and tap Check. If you see Update available, open it directly. Tap Download, then Install with confirmation and approve the update in Android.

</details>

<details>
<summary>What if an embedded app does not respond to touch?</summary>

Go to Settings → Touch and tap Retry check. Since version 2.0.8, SkyDrive handles touch through Android without an Accessibility service. If the firmware does not grant the required permission, tap Open separately in the app pane.

</details>

<details>
<summary>Why is music playing without a track title or cover art?</summary>

From version 2.0.8, SkyDrive sends playback commands through Android without notification access. Cover art, track titles and playback progress require access to media sessions. Look for `MEDIA_CONTENT_CONTROL` under Settings → Diagnostics.

</details>

<details>
<summary>Do I install SkyDrive on my phone?</summary>

Install the APK on the car box. The box connects to your car display using a supported CarPlay or Android Auto mode. SkyDrive replaces the home screen on the box.

</details>

<details>
<summary>Do I need root or a different firmware?</summary>

You can install SkyDrive on supported models without root. System features depend on the firmware. SkyDrive 2.x uses a public AOSP test key. Only download the APK from the official SkyDrive repository.

</details>

<details>
<summary>Which Control Centre features are available?</summary>

Tap the clock to open Control Centre. Wi-Fi, Bluetooth, mobile data and volume have been tested on Ambient. Available controls depend on firmware and permissions. VPN support also depends on your VPN app.

</details>

<details>
<summary>How do I move from 1.x to 2.x?</summary>

The signing certificate changed, so the first upgrade requires a manual installation. Back up settings, uninstall SkyDrive 1.x and install 2.x from [GitHub Releases](https://github.com/iskyneon/skydrive/releases/latest). Restore your settings and grant any needed permissions. Future updates are available in the app.

</details>

<details>
<summary>Can I restore the factory home screen?</summary>

Yes. Select the factory launcher as your default home app. To remove SkyDrive, open Settings → Uninstall SkyDrive and confirm. Other apps and their data stay on the box.

</details>

<details>
<summary>Is there a paid version or subscription?</summary>

SkyDrive is free. No account or subscription is required. Third-party apps and online services may have their own terms.

</details>

<details>
<summary>Where is the three-window mode?</summary>

Go to Settings → Appearance → Large screen and select Enabled. Open the preset editor, choose Three zones and select an app or widget for each zone. Choose Auto, Two on right, Two below or In a row. If three zones do not fit, try a lower app DPI.

</details>

<details>
<summary>Can I send my demo settings to the car?</summary>

The preview is for trying layouts. It does not connect to your car, open apps or change the box. Recreate your preferred layout in the launcher with apps installed on your box.

</details>

---

SkyDrive Launcher is free. No account or subscription is required. Third-party apps and online services may have their own terms.

Copyright © 2026 Skyneon. All rights reserved.
