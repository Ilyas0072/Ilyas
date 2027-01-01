# Ilyas Home Expenses - Android app (.apk and .aab)

## Quickest way to get an APK (no Android tools needed)
1. Create a free GitHub account and a new repository.
2. Upload everything in this folder to it (keep the hidden .github folder), on the main branch.
3. Open the repository's Actions tab, choose "Build APK", then Run workflow.
4. After a few minutes, open the finished run and download "ilyas-home-expenses-apk" (a zip holding app-debug.apk).
5. Copy app-debug.apk to your phone, allow "Install unknown apps" for your file manager, and install it.
This is a debug-signed APK for installing on your own phone. Use the .aab steps below for Google Play.

## APK on your own computer
After the one-time setup below:  npm run apk
The file appears at android/app/build/outputs/apk/debug/app-debug.apk

# Android App Bundle (.aab) for Google Play

This wraps the web app in www/index.html as a native Android app using Capacitor.
The .aab must be built on a computer that has the Android tools (it cannot be built in the chat).

## One-time setup
1. Install Node.js 18+, JDK 17 and Android Studio (it installs the Android SDK).
2. In this folder run:  npm install
3. Create the Android project:  npx cap add android

## Build the .aab
1. npm run sync   (copies the PDF library into the app and syncs the Android project)
2. Open the android/ folder in Android Studio.
3. Build > Generate Signed App Bundle / APK > Android App Bundle.
4. Create a keystore when asked (KEEP IT AND ITS PASSWORDS SAFE: you need the same one for every update).
5. Choose "release". The file appears at android/app/release/app-release.aab

Command line alternative (after setting up signing in android/app/build.gradle):
   cd android && ./gradlew bundleRelease
   (output: android/app/build/outputs/bundle/release/app-release.aab)

## Publish on Google Play
Needs a Google Play developer account, a privacy policy, and a target API level that Play currently requires.

## Direct PDF / HTML export
In the Android app the Export buttons save the file straight into the phone's Documents/HomeExpenses folder,
with no prompt. If you target Android 9 or older, add this line inside <manifest> in
android/app/src/main/AndroidManifest.xml (after `npx cap add android`):
   <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="28"/>

## Notes about this build
- Accounts and data are stored on the phone only. The online-sync (database)
  only works inside Claude; in the Android app it is simply inactive.
- The PDF library (jsPDF) is installed by npm and bundled, so the app works fully offline.
