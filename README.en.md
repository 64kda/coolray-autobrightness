# Auto Brightness for Geely Coolray

> ### ⬇ Download the latest APK
> **[Releases → latest version](https://github.com/64kda/coolray-autobrightness/releases/latest)** · [version 0.1.26](https://github.com/64kda/coolray-autobrightness/releases/tag/v0.1.26) · [installation guide](INSTALL.en.md)
>
> Android 4.3+ (API 18), 1920×720 · no root · Russian / English

**English** · [Русская версия](README.md)

An **auto brightness app for the stock Geely Coolray head unit** (Android 4.3): it adjusts screen brightness automatically by sun elevation — brighter by day, softer at twilight and at night. Works offline; the city can be chosen manually or located via GPS/internet. Built for Coolray head units with the 0…9 brightness channel; UI in Russian and English.

- Android 4.3 (API 18), 1920×720 screen
- no root; uses the stock head-unit brightness channel
- current version: **0.1.26** · two UI languages: Russian and English

## What it is

The stock Coolray head unit cannot change brightness by time of day. The app calculates the sun position for the selected city and season and smoothly moves brightness between the day and night levels: sunrise and sunset come from astronomical calculation rather than a fixed schedule.

## Why

- The screen does not dazzle at night and stays readable in daylight.
- No need to open the head-unit settings every time.
- Works offline and without accounts: all data stays in the app.

## Device

| Parameter | Value |
|---|---|
| Car | Geely Coolray |
| Head unit | stock multimedia |
| OS | Android 4.3 (API 18) |
| Screen | 1920×720, 160 dpi |
| Brightness channel | `positionLightSts_Day/Night` system presets (0…9) + stock broadcast |
| Root | not required |

The app may work on other head units with the same brightness channel, but the channel was verified on Coolray.

## Features

### Main screen

Current brightness, mode (day/twilight/night), selected city, countdown to sunset or sunrise and the daily chart.

![Main screen](docs/screenshots/en-main.png)

### Daily brightness chart

Time axis 00:00–24:00, brightness axis 0–100 %, night/transition/day zones, sunrise, sunset and night markers, and a “Now” marker with the calculated brightness.

![Daily chart](docs/screenshots/en-graph.png)

### Settings

Operating mode, location and time, day and night brightness, thresholds and transitions, service and log, About section. Sections collapse; defaults are hidden.

![Settings](docs/screenshots/en-settings.png)

### Calibration

Pick the minimum and maximum stock slider levels that feel comfortable. The slider changes brightness immediately through the stock channel.

![Calibration](docs/screenshots/en-calibration.png)

### Manual day bounds

If the calculated sunrise does not match the real dawn (clouds, building shadow), day and night can be set by clock time: “Day from 09:00”, “Day until 17:00” and a smooth transition of 0–180 minutes. The chart and labels follow these bounds; the sun calculation is not used.

### Brightness channel test

The button on the main screen runs a short demo (night → day → back) and explains the steps. It helps verify that the panel reacts to the stock presets. Settings are not changed.

### City picker

All cities in alphabetical order with search — the city defines coordinates and time zone, which determine sunrise and sunset.

![City picker](docs/screenshots/en-city.png)

### Interface language

- On first install the app detects the system language: a Cyrillic locale → Russian, any other → English. The choice is saved.
- In Settings → About → Interface language you can switch manually: **Русский / English**. Applied immediately and kept after restart.
- On upgrade from an older version the language is not changed silently: existing users stay on Russian.
- City names, weekdays, months, chart, notifications and validation messages are all translated.
- The English UI uses the same typography as Russian.

### About

Version and build number, purpose, device and links to the project and releases.

![About](docs/screenshots/en-about.png)

## What's new

- 0.1.26 — full RU/EN localization: automatic language detection, in-app switcher, translated screens, cities, chart and notifications; the choice persists.
- 0.1.21 — manual day bounds: “Day from/until” and transition.
- 0.1.19 — clear brightness channel test (dialog and step labels).
- 0.1.18 — chart header in a single centered row.
- 0.1.17 — fixes from the critical audit: brightness smoothness, coordinates, validation.

Full history — [CHANGELOG.md](CHANGELOG.md).

## Source code

Sources, tests and documentation live in a separate private repository `coolray-autobrightness-src`. This repository is the project page and APK release storage.

## Installation

Step-by-step guide (including building from source and troubleshooting): [INSTALL.en.md](INSTALL.en.md) · [INSTALL.md (RU)](INSTALL.md).

1. Download the latest APK: **[Releases → latest](https://github.com/64kda/coolray-autobrightness/releases/latest)**.
2. Install on the head unit: via a file manager or `adb install -r AutoBrightness-<version>-api18.apk`.
3. Open the app, select the city, run calibration and enable “Automatic mode”.

The APK version, SHA-256 and changelog are on the release page.

## Limitations

- The brightness channel was verified on a specific Coolray head unit; other firmware may behave differently.
- Actual panel brightness is not readable — the app shows the calculated brightness and written presets.
- Android 4.3: platform API 18 only, no modern libraries.
- Use at your own risk; the app complements the stock settings rather than replacing them.
- The launcher label follows the system locale (Russian for Cyrillic locales, English otherwise); the app UI language is set inside the app.

## License

Not defined yet.

## Tags

`Geely Coolray` · `auto brightness` · `screen brightness` · `head unit` · `Android 4.3` · `API 18` · `no root` · `APK` · `RU/EN` · `car app` · `solar` · `sunrise/sunset` · `sideload` · `RU/EN localization`

> Unofficial enthusiast app; not affiliated with Geely. Use at your own risk.
