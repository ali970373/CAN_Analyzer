====================================================
  CAN_Analyzer — Ready-to-Build Android APK Project
====================================================

This project wraps your patched CAN_Analyzer_Fixed.html into a 100% offline
Android APK with full native support for:
  * Multi-file picker (.dbc, .bin, .pek, .asc, .trc, .zip, .7z, .xlsx, .csv)
  * Chunked Downloads export (.xlsx, .png, .dbc, .html -> Downloads/CAN_Analyzer/)
  * WebViewAssetLoader (Web Workers, WebAssembly, WebGL2, IndexedDB, localStorage)
  * Large Heap & Hardware Acceleration for big CAN logs
  * Rotation state preservation (rotating phone won't clear loaded logs)

----------------------------------------------------
OPTION 1: Build APK in 2 Minutes WITHOUT Installing Anything (GitHub Actions)
----------------------------------------------------
1. Create a free repository on https://github.com (private or public).
2. Extract this ZIP and upload ALL files & folders (including .github/workflows/build-apk.yml)
   to the repository root.
3. Open the "Actions" tab in GitHub -> click "Build CAN_Analyzer APK" -> wait ~2 minutes.
4. Download the "CAN_Analyzer-APK" artifact -> unzip -> install CAN_Analyzer.apk on Android.

----------------------------------------------------
OPTION 2: Build APK Locally with Android Studio (Windows / Mac / Linux)
----------------------------------------------------
1. Extract this ZIP to a folder (e.g. C:\CAN_Analyzer_APK).
2. Open Android Studio -> File -> Open -> select that folder.
3. Wait for Gradle sync to finish.
4. Click Build -> Build Bundle(s) / APK(s) -> Build APK(s).
5. Your installable APK is at:
   app/build/outputs/apk/debug/app-debug.apk
