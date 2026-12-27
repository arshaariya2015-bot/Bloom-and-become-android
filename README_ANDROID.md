# Bloom & Become — Android Studio project

This project wraps the supplied PWA files in an Android WebView. The original `index.html`, CSS, JavaScript, `manifest.webmanifest`, `sw.js`, and `icon.svg` are copied into `app/src/main/assets/` unchanged.

## Build a personal debug APK
1. Install the free Android Studio (no paid developer account required).
2. Open this `BloomAndBecomeAndroid` folder in Android Studio.
3. Allow Android Studio to install the Android SDK Platform 35 and Build Tools when prompted.
4. Use JDK 17 (Android Studio's bundled JBR is suitable).
5. Wait for Gradle sync. This project uses Android Gradle Plugin 8.7.3 and Gradle 8.9.
6. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
7. Android Studio creates `app/build/outputs/apk/debug/app-debug.apk`.
8. Copy that APK to your phone and open it. If Android asks, allow your file manager/browser to install unknown apps, then tap Install.

## Included Android support
- Local `file:///android_asset/` app bundle: no hosting or internet required to run.
- JavaScript and DOM storage enabled; localStorage is retained by the WebView app profile.
- Native Android file picker for image uploads and JSON restore.
- Blob download bridge opens Android's Save As picker for JSON backups.
- Back button returns to Home from any tracker page; from Home it exits.
- Android launcher label: **Bloom & Become**.

## Important data note
App records remain in this app's WebView storage on this device. Uninstalling the app or clearing its app data can erase them. Use Reports & Backup → Export JSON regularly. Vision-board images are stored inside local app data and are not part of JSON export in the original web app.

## Build configuration
- `minSdk 23` (Android 6.0)
- `compileSdk 35`, `targetSdk 35`
- Android Gradle Plugin `8.7.3`, Gradle `8.9`
- Java 17

The build machine used to prepare this project did not have Android SDK/Gradle installed and had no network access, so a compiled APK could not be produced or device-tested in this environment.
