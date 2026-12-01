MY BETTER DAY 🌷 - ANDROID PROJECT

This is an Android Studio project that wraps the offline checklist in a local
Android WebView. It does not need an internet permission. Checklist data is
stored by WebView localStorage on the device.

HOW TO BUILD AN APK WITH ANDROID STUDIO
1. Install Android Studio on a computer.
2. Open this project folder (MyBetterDay).
3. Allow Gradle sync and install Android SDK Platform 35 if prompted.
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The debug APK will be at:
   app/build/outputs/apk/debug/app-debug.apk

BUILD WITHOUT ANDROID STUDIO (GITHUB ACTIONS)
1. Create a GitHub repository and upload the contents of this folder.
2. Open the repository's Actions tab.
3. Run "Build My Better Day APK" (or push to main).
4. Open the completed workflow run and download the artifact named
   "My-Better-Day-APK". It contains app-debug.apk.

NOTES
- The HTML checklist is bundled locally in app/src/main/assets/index.html.
- The app itself does not require mobile data or Wi-Fi.
- Data remains on the same app installation/device. Uninstalling the app or
  clearing its app data may erase saved checklist progress.
- This is a debug APK for personal testing, not a Play Store release.
