# Installing Auto Brightness on Geely Coolray — step by step

> A “for myself two years later” guide: you do not need to remember anything, just follow the steps.
> If something goes wrong, see “If it does not work” at the end.

## 0. What you need

| Item | Purpose |
|---|---|
| Geely Coolray with the stock head unit (Android 4.3, 1920×720) | target device |
| USB flash drive (FAT32) **or** a laptop with a USB cable and adb | deliver the APK to the head unit |
| APK file `AutoBrightness-0.1.26-api18.apk` | the app itself |
| 5–10 minutes | installation and first setup |

You can get the APK in two ways:

- **Ready-made** — from GitHub Releases (sign in to the `64kda` account; the repository is private).
- **Build it yourself** — if the APK is lost, see section 5.

## 1. Download the APK

1. Open https://github.com/64kda/coolray-autobrightness/releases/latest (sign in as `64kda`).
2. Under **Assets**, download `AutoBrightness-0.1.26-api18.apk`.
3. Optionally verify SHA-256 against the one in the release notes.

## 2. Install on the head unit

### Option A — USB flash drive (easiest)

1. Format the flash drive as **FAT32** (NTFS may not be recognised).
2. Copy the APK to the root of the flash drive.
3. Insert the flash drive into a USB port of the Coolray.
4. On the head unit open the **file manager**.
5. Tap `AutoBrightness-0.1.26-api18.apk`.
6. If the system asks about installing from unknown sources, allow it:
   **Settings → Security → Unknown sources → on**.
7. Tap **Install** and wait for “App installed”.

### Option B — via ADB

1. Connect the head unit to the laptop with a USB cable.
2. Make sure the device is visible:
   ```powershell
   adb devices
   ```
   It must show status `device` (not `unauthorized`).
3. Install:
   ```powershell
   adb install -r C:\path\to\AutoBrightness-0.1.26-api18.apk
   ```
4. Expected answer: `Success`.

> If you get `INSTALL_FAILED_UPDATE_INCOMPATIBLE`, an app with a different signature is installed.
> Remove the old one first: `adb uninstall ru.coolray.autobrightness` (app settings will be lost).

## 3. First launch and setup

1. Open the **Auto Brightness** app (sun icon).
2. If prompted for permissions: location — optional (only for GPS locating), internet — optional.
3. **Select the city**: tap the city card → find your city in the searchable list.
   The city defines coordinates and time zone — sunrise and sunset depend on them.
4. **Calibration** (important, done once):
   - Settings → Calibration (or the calibration button on first run);
   - set the minimum comfortable level and tap “Set minimum”;
   - set the maximum and tap “Set maximum”;
   - “Save”.
5. **Enable automation**: the “Automatic mode” switch on the main screen.
6. **Test the channel**: “Test brightness channel” → “Test”.
   The screen should dim (night 20 %), then brighten (day 60 %), then return.
   If brightness does not change, see “If it does not work”.

### Winter: day starts later than you want

Settings → “Thresholds and transitions” → **“Manual day bounds”**:
enable the checkbox, set “Day from” (e.g. 09:00), “Day until” (17:00), “Transition” 30 minutes, “Save”.
The app stops using the sun and counts day exactly by these hours. Uncheck to return to the seasonal model.

### Language

On first launch the app picks Russian for a Cyrillic system locale and English otherwise, and saves it.
To change: Settings → About → Interface language → Русский / English. Applied immediately and kept after restart.

## 4. Verify that everything works

- The main screen shows **“Auto brightness is active”**.
- The chart shows sunrise/sunset, the “Now” marker is at the current time.
- “Test brightness channel” really changes panel brightness.
- After sunset brightness moves to the night level.
- After turning automation off, brightness returns to the stock value.

## 5. Build the APK from sources (if you have no ready APK)

You need a Windows laptop and internet.

1. Install **JDK 21** and **Android SDK**: `platforms;android-18`, `build-tools;35.0.0`, `platform-tools`.
2. Clone the private source repository:
   https://github.com/64kda/coolray-autobrightness-src (or download ZIP).
3. In PowerShell inside the project folder:
   ```powershell
   $env:JAVA_HOME = "C:\path\to\jdk-21"
   $env:ANDROID_SDK_ROOT = "C:\path\to\Android\Sdk"
   ```
4. Build (tests + APK):
   ```powershell
   .\tools\dev.ps1 build
   ```
5. Result: `build\AutoBrightness-<version>-api18.apk`. Install it as in section 2.

> **About signing.** The first build creates a local key `.local\autobrightness.keystore`
> (password `android` by default, or `AB_STORE_PASSWORD`). This file is **not in git**.
> If you build on another computer, the signature differs and an in-place update will fail
> (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`). Keep `.local\autobrightness.keystore` and its password safe.

## 6. Updating to a new version

1. Download the new APK from Releases (or build it).
2. Install **over** the old version: `adb install -r` or via a file manager.
3. Settings are preserved (city, brightness, calibration, language).

## 7. If it does not work

| Symptom | What to do |
|---|---|
| APK does not install | Allow “Unknown sources”; check the file; on `UPDATE_INCOMPATIBLE` remove the old version |
| “Test channel” does not change brightness | Firmware does not accept presets; check head-unit brightness settings, reboot the head unit |
| Sunrise/sunset “—” or “Schedule unavailable” | Check city and coordinates in “Location and time”, and the time zone |
| Too dark/bright at night | Settings → Brightness: day/night brightness and floor |
| Day starts too late/early | “Manual day bounds” or “Curve shift” |
| Brightness not restored after turning off | Settings → “Reset to stock”; if not, reboot the head unit |
| App does not start after reboot | Open it manually once; check that auto brightness is enabled |
| Settings lost after reinstall | Uninstalling clears data — set city, calibration and language again |

## 8. Removal

1. Turn off “Automatic mode” (brightness returns to stock).
2. If needed — “Reset to stock” in settings.
3. Uninstall: `adb uninstall ru.coolray.autobrightness`.

## 9. Keep for the future

- `.local\autobrightness.keystore` + password (otherwise you cannot update in place).
- `version.properties` (which version was built).
- Links: releases `coolray-autobrightness`, sources `coolray-autobrightness-src`.
- A local ZIP backup of the project.
