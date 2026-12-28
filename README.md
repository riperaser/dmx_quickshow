# DMX QuickShow

A minimal native Android starter app written in Kotlin with Jetpack Compose and Material 3.

## Open and run

1. Install Android Studio with JDK 17 and the Android SDK (API 36).
2. Open this repository in Android Studio and allow Gradle sync to finish.
3. Select an emulator or connected Android device, then run the `app` configuration.

The app requires Android 6.0 (API 23) or newer. To build a debug APK from a
terminal, run `./gradlew :app:assembleDebug` from the repository root. CI runs
the same build and uploads the APK as an artifact.