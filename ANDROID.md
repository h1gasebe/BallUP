# BallUP — Android APK

This Android app packages the existing top-level `index.html` inside the APK.
The exercises and localStorage work in the Android WebView; external internet
connections (for example the Telegram script and external links) still require
a network connection.

## Download the APK

Open the **Actions** tab of this GitHub repository, select **Build Android APK**,
then open a successful workflow run. Download the `BallUP-debug-APK` artifact,
unzip it, and install `app-debug.apk` on your Android device.

## Build locally

Open the repository in Android Studio (Java 17, Android SDK 35), then build
the `app` module, or use Gradle 8.11.1:

```bash
gradle :app:assembleDebug
```

The APK will be at `app/build/outputs/apk/debug/app-debug.apk`.
For a public release, generate and safeguard your own release signing key;
the CI output is a debug-signed APK suitable for testing/sideloading.

Android minSdk: 24 (Android 7.0).
