# Unsnooze (Android)

Alarm clock with no snooze button. Each ring needs three math, typing or memory challenges to stop.

The app is a Capacitor wrapper around `www/index.html`. The Android project is already generated in `android/`.

## Get the APK (pick one)

### A. GitHub, no installs on your computer
1. Create a new empty repository on GitHub and upload everything in this folder (or `git push` it).
2. Open the repository's **Actions** tab, choose **Build APK**, press **Run workflow**.
3. When it finishes (about 5 minutes), open the run and download the **unsnooze-apk** artifact. Unzip it to get `app-debug.apk`.

### B. Android Studio
1. Install Android Studio and open the `android/` folder.
2. Let Gradle sync, then choose **Build > Build APK(s)**.
3. The file is at `android/app/build/outputs/apk/debug/app-debug.apk`.

### C. Command line
Needs JDK 21 and the Android SDK (`ANDROID_HOME` set).

    npm install
    npm run apk

## Install on the phone
1. Copy `app-debug.apk` to the phone and open it.
2. Allow "Install unknown apps" for your file manager or browser when asked.
3. In Android settings, allow Unsnooze to run without battery restrictions.

## Editing the alarm screen
Change `www/index.html`, then run `npx cap sync android` and build again.

## Current limits
Alarms ring only while the app is open or running in the background. Android may close it with the screen off. Reliable ringing with the screen off needs native exact alarms and a full-screen notification, which is the next step.
