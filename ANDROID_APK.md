# Android APK

The Android wrapper lives in `android/` and packages the supplied V27 HTML app as a native-installable Android app. It keeps the HTML inside the APK and stores browser data such as localStorage on the device.

## Build

Pushing changes to the `codex/android-apk` branch runs the **Android APK** GitHub Actions workflow. When it completes, open its run in the repository's **Actions** tab and download the `KriptoRadarPro-debug-apk` artifact.

The artifact contains `app-debug.apk`, a debug-signed APK suitable for sideloading on an Android phone. It is not a Play Store release.

## Install

1. Download and extract the artifact on the phone.
2. Open `app-debug.apk`.
3. If Android asks, allow installation from the app used to open the file, then confirm installation.

The app needs internet for live market data and TradingView. Telegram alerts still need the separate Telegram bridge; the APK does not run that Python service in the background.
