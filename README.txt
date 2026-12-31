PHS by S Das — Android APK project

This project wraps the integrated PHS Bathware Studio + Q4 Sales & Collection mobile web app in an Android WebView.
Both HTML applications are bundled inside the APK. Internet access is used for the online libraries/fonts already referenced by the HTML app. Browser storage is retained by Android WebView on the device.

BUILD APK (Android Studio):
1. Install Android Studio (current stable) and its Android SDK.
2. Open this folder: PHS_Android_APK_Project
3. Allow Gradle sync and install any SDK components Android Studio requests.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The debug APK will be at app/build/outputs/apk/debug/app-debug.apk.
6. For sharing publicly, create a signed release APK using Build > Generate Signed Bundle / APK.

Package ID: com.phs.bathwarestudio
App name: PHS by S Das
Minimum Android: 6.0 (API 23)

NOTE:
- This is the Android Studio source project, not a compiled APK. An Android SDK/Gradle build environment is required to compile the APK.
- The app's local HTML files are bundled in app/src/main/assets.
