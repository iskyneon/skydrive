# SkyDrive Launcher

[Русский](README.md) · **English**

**Navigation, music and widgets on one dashboard.** SkyDrive replaces the home screen on your Android car box. Save a layout for city driving and another for road trips, then switch between them with a single tap.

[**Download APK**](https://raw.githubusercontent.com/iskyneon/skydrive/main/skydrive.latest.apk) · [Release notes](https://github.com/iskyneon/skydrive/releases/latest) · [Installation](#installation) · [Setup wizard](#setup-wizard) · [Updates](#updates)

[![Version](https://img.shields.io/github/v/release/iskyneon/skydrive?style=flat-square&label=Version&color=2563EB)](https://github.com/iskyneon/skydrive/releases/latest) ![Free](https://img.shields.io/badge/Free-25855A?style=flat-square) ![Android 13 and later](https://img.shields.io/badge/Android%2013%2B-27834F?style=flat-square&logo=android&logoColor=white) ![No root](https://img.shields.io/badge/No%20root-475569?style=flat-square) ![English and Russian UI](https://img.shields.io/badge/EN%20%2F%20RU-8066BA?style=flat-square)

![SkyDrive 2.2.0 showing maps, music, weather, driver switching, the favorites dock, Quick Preset, Combo, three windows and wallpapers](assets/skydrive-demo.en.gif)

*[SkyDrive 2.2.0](https://github.com/iskyneon/skydrive/releases/tag/2.2.0) interface mockups with sample data. Gold rings show where to tap.*

[Presets](#presets) · [Large screen](#large-screen) · [Widgets](#widgets) · [Driver profiles](#driver-profiles) · [Favorite apps](#favorite-apps) · [Controls](#controls) · [Appearance](#appearance) · [Compatibility](#compatibility) · [FAQ](#faq)

## Presets

A preset remembers your apps, widgets, window proportions and app scaling. Run two different apps side by side. Each window responds directly to touch, with no Android split-screen divider.

**Two-zone splits.** Choose how much space each side gets — 30:70, 35:65, 40:60, 50:50, 60:40, 65:35 or 70:30. At 65:35, a map on the left takes up nearly two thirds of the workspace.

| Use case | What you see | Layout |
| --- | --- | --- |
| Navigation only | A map across the entire workspace | One zone |
| City driving | A map on the left, with music and weather stacked on the right | Two zones, 60:40 |
| Road trip | A map next to a narrow column with radio, weather, news and rates | Two zones, 70:30 with Combo |
| Wide display | Navigation, Yandex Music and a parking map in 2GIS | Three zones, In a row |

**Editing presets.** Tap the pencil on a preset card. The editor offers three actions.

- **Save** updates the preset and returns to the list. The windows on your home screen stay as they are.
- **Copy** creates a separate preset with your current edits. The original stays unchanged.
- **Open** loads the last saved version on the home screen. Any unsaved edits are discarded.

To open a preset directly from the list, tap its preview or name.

**Quick Preset.** Tap the two arrows on the dock to cycle through your presets. After the last one, SkyDrive returns to the first. It skips layouts that do not fit and presets with unavailable apps or widgets. If the list is empty, the preset editor opens.

### Set up a map with music and weather

1. Open **Presets → + New → Two zones**.
2. On the left, tap **App → Choose app** and select your navigation app.
3. On the right, tap **Widgets → + Choose widget → Music**, then **+ Second widget → Weather**.
4. Under **Screen proportions**, select **60:40** and tap **Save**. Tap the saved preset in the list to open it. The map fills the left side from top to bottom. The two widgets share the right side equally.

To keep the full music app on the right, select it under **App** and tap **+ Bottom → Weather**. Give the forecast 30%, 38% or 50% of the height. Use **+ Top** to put it above the app. You can add both at once. If they take up more than 64% of the height together, SkyDrive scales them down proportionally to leave room for the app.

## Large screen

Starting with [2.1.0](https://github.com/iskyneon/skydrive/releases/tag/2.1.0), you can run three apps at once or replace any of them with a widget. Large screen mode is optional. Turning it off keeps all your saved presets. When the mode is on, Quick Preset cycles through standard and three-zone presets together.

1. Go to **Settings → Appearance → Large screen → Enabled**.
2. Open **Presets → + New → Three zones** and choose an app or widget for each zone.
3. Choose a **Window layout** and tap **Save**. Tap the saved preset in the list to open it.

![Stacked windows on the right or below, three in a row and a compact layout for 800 × 480](assets/skydrive-layouts.en.gif)

| Layout | How it divides the workspace | Examples at 180 DPI with the dock on the left |
| --- | --- | --- |
| **Auto** | SkyDrive picks a layout based on the aspect ratio, available space and DPI | A good starting point |
| **Two on right** | The main window takes 62% of the width. The other two stack on the right | 1280 × 720, 1600 × 1000 |
| **Two below** | The top window takes 58% of the height. The other two share the bottom row | 1200 × 1200, 900 × 1200 |
| **In a row** | Three full-height windows with a 50:25:25 split | 1920 × 720 |

**Adjusting the scale.** Check how much of the display your car makes available to the box. In the preset editor, **App scaling · DPI** offers 140, 160, **180**, 200, 220 and 238. Start at 180 and increase it for larger labels. If three windows do not fit, lower the DPI or hide the dock. At 800 × 480 and 180 DPI, use one or two zones.

## Widgets

![The six SkyDrive widgets with sample data — music, weather, radio, news, exchange rates and Combo](assets/skydrive-widgets.en.gif)

| Widget | What you can do |
| --- | --- |
| **Combo** | In a two-zone preset, choose Widgets → Combo on either side. SkyDrive automatically gives it 30% of the width. In a three-zone preset, Combo fills the selected zone. |
| **Weather** | Pick a city or allow location access. See current conditions and a two- or three-day forecast depending on the widget's width. Forecasts refresh about every 15 minutes. Background updates use the last city without accessing GPS. |
| **Music** | Choose a player such as Yandex Music or Spotify. Pause playback and skip tracks while keeping your map in view. Artwork, track details and progress depend on access to Android media sessions. |
| **Internet radio** | Search the station directory and use the pin icon to keep up to five favorites within reach, or use the popular stations list. |
| **News** | Choose feeds from RBC, TASS and RIA Novosti. Tap a headline to read the summary or article provided in the publisher's RSS feed. If the feed only includes an excerpt, tap “Read on source website”. |
| **Exchange rates** | Switch between official Bank of Russia rates in rubles, delayed Moscow Exchange quotes and cryptocurrency prices in USD from Kraken. The active widget refreshes every 15 minutes. |

**Inside Combo.** USD/RUB, EUR/RUB and BTC/USD appear at the top. Below them are five headlines, forecasts for 06:00, 10:00, 14:00, 18:00 and 22:00, and radio controls. Tap a headline to read the story in the widget.

Live data and internet radio require an internet connection.

## Driver profiles

If you share a car, each driver can have their own dashboard. Michael keeps a music player next to the map. Anna adds the weather forecast and a dock for her favorite apps.

![Choosing a driver at startup and switching from Michael to Anna using the clock and the avatar in Control center](assets/skydrive-drivers.en.gif)

- **Create a profile.** Open **Settings → Driver profiles**, enable profiles and tap **Add driver**. Enter a name and tap **Create profile**. Keep the initials or choose a photo for the avatar.
- **Switch drivers.** Tap the clock, then the avatar in Control center, and choose a name. SkyDrive remembers the last driver.
- **Choose at startup.** Turn on **Choose a driver at startup** in the profile settings. If the list does not appear, check **Settings → Appearance → Startup screen**. A duration of zero seconds skips the startup screen.
- **Use a guest profile.** Enable **Guest mode** in the profile settings, then select **Guest** from the list of drivers. SkyDrive clears the guest settings when you leave the session.

The primary driver keeps the existing setup. Each new driver starts with an empty dashboard and can choose their own presets, widgets, wallpapers, favorite apps and radio stations. **Everyone shares the same third-party app accounts**, including guests.

## Favorite apps

The second dock matches the width of the main dock and sits on the opposite edge. If the clock is on the left, favorites appear on the right. Tap an icon to open the app full screen. Return to SkyDrive to see your preset again.

![The favorites dock beside the map and player. Tap the star, reorder icons, open a radio app, then collapse and restore the dock](assets/skydrive-favorites.en.gif)

1. Open **Settings → Favorite apps** and enable **Favorites dock**.
2. Tap **Choose apps** and select apps in the order you want. Tap an app again to deselect it.
3. Tap the **star** at the start of the dock to edit your list. Use the arrows to move an icon or tap **×** to remove it from favorites. An empty dock shows a **plus** in place of the star.

The two docks collapse independently. Tap the button at the end of a dock to hide it, then tap the narrow strip with the arrow to bring it back. To turn the second dock off completely, go to **Favorite apps**.

## Controls

- **Dock.** Pin the dock to any edge, or hide it and tap the narrow strip to bring it back. It shows the time, date, day of the week and network status. The active icon turns gold. Tap the four squares to find an installed app and open it full screen.
- **Control center.** Tap the clock to adjust or mute the volume, manage Wi-Fi, Bluetooth, mobile data, hotspot and VPN, or open the power menu or Android settings. The second window stays visible. Available controls depend on firmware and permissions. VPN requires a compatible client.
- **Steering wheel buttons.** Open **Settings → Music** and enable **Media buttons**. While SkyDrive is open, compatible buttons let you skip tracks and pause or resume music and radio.

## Appearance

Choose a wallpaper and startup screen under **Settings → Appearance**. The interface stays dark with every wallpaper.

![Four scheduled wallpapers and example startup screens for Kia, Belgee and BMW](assets/skydrive-themes.en.gif)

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

**What to check on another box**

- **Touch.** Check the app panes and the Touch entry. If a pane does not respond, go to **Settings → Touch → Retry check**.
- **Music.** If the track plays without cover art, check `MEDIA_CONTENT_CONTROL`.
- **System controls.** Check the system permission and the permissions for individual switches. For example, look for `TETHER_PRIVILEGED` if the hotspot toggle is unavailable.

## Installation

Set up the home screen while parked. If you're running 1.x, [back up your settings first](#upgrading-from-1x).

1. [Download the APK](https://raw.githubusercontent.com/iskyneon/skydrive/main/skydrive.latest.apk) on the box or transfer it from your computer. Open it in **Downloads**. If Android prompts you, allow the browser or file manager to install the app.
2. Install any apps you want to add to your favorites. Open SkyDrive and follow the [setup wizard](#setup-wizard) or restore a backup.
3. If the dashboard has no presets yet, tap **Create first preset**, choose a [layout](#presets) and tap **Save**. Tap the saved preset in the list to open it.

## Setup wizard

SkyDrive opens the wizard automatically on a fresh install. After an update, open **Settings → Setup wizard** next to **Driver profiles** to run it again.

![Five steps in the SkyDrive setup wizard — language, home screen, favorite apps, driver profiles and automatic startup](assets/skydrive-wizard.en.gif)

| Step | What to choose |
| --- | --- |
| 1. Language | Choose English or Russian. If you are moving to a new box, tap **Restore from file** and open your [ZIP or JSON backup](#moving-to-a-new-box). |
| 2. Home screen | Choose **Standard** for one app or two windows. For three zones, choose [Large screen](#large-screen). |
| 3. Favorite apps | Select **Show dock → Choose apps** and tap the icons you want. Choose **No dock** to keep just the main dock. |
| 4. Driver profiles | Keep **One driver** or select **Multiple drivers**. Enter names and decide whether to offer a driver picker at startup and allow guests. |
| 5. Starting SkyDrive | Tap **Start SkyDrive automatically** and choose SkyDrive as your Home app in the Android dialog. You can also keep your current launcher and open SkyDrive manually. |

Tap **Done** to save your settings. Tapping **Later** on the first screen saves only your language choice. To change it, go to **Settings → Language**. To select a different launcher, open **Settings → Home and auto-start**.

## Updates

**Over-the-air updates for 2.x.** Go to **Settings → Updates → Check**. If you already see **Update available**, tap it. Read the release notes, select **Download → Install with confirmation** and confirm the installation in Android.

If SkyDrive is your default launcher, it tries to reopen your saved preset after the update. If the firmware blocks automatic startup, open SkyDrive manually.

> SkyDrive 2.x APKs use a publicly available AOSP test key. For manual installation, download the APK only from the official SkyDrive repository. The in-app updater separately verifies the [OTA manifest](latest-v2.json) signature and the APK's SHA-256 checksum.

### Upgrading from 1.x

The signing certificate changed, so the first upgrade requires a manual installation. The [last 1.x release](https://raw.githubusercontent.com/iskyneon/skydrive/main/skydrive.1.0.21.apk) also includes instructions.

1. **Before uninstalling**, go to **Settings → Backup and restore → Create backup**. Save the file in Downloads or on external storage.
2. If SkyDrive is your default home app, switch back to the original launcher. Uninstall SkyDrive 1.x and install the [current release](https://github.com/iskyneon/skydrive/releases/latest).
3. Open **Settings → Backup and restore → Restore from file**. Grant Android permissions again and set SkyDrive as your default home app if needed.

### Moving to a new box

Open **Settings → Backup and restore** and choose what to transfer.

- **Save all** creates a ZIP containing all permanent profiles, their settings, avatars and personal wallpapers. Keep the archive in a safe place. Restoring it replaces all profiles on the device after confirmation.
- **Back up profile settings · JSON** saves the current driver’s settings without photos. Older JSON backups also work. Restoring a JSON file changes only the current driver’s settings.

On the new box, tap **Restore from file** in the wizard or the backup settings. Install the apps you need, grant Android permissions and select SkyDrive as your Home app if desired. Guest sessions and third-party app data are excluded.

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

Copyright © 2026 Skyneon. All rights reserved.
