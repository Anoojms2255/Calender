Glass Calendar - Android project

1. Install Android Studio (https://developer.android.com/studio).
2. File > Open > select this GlassCalendar folder. Wait for Gradle sync.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Click "locate" in the popup. The file is app/build/outputs/apk/debug/app-debug.apk.
5. Copy it to your phone and open it (allow "Install unknown apps" when asked).

To change the calendar, edit app/src/main/assets/calendar.html.

Build in the cloud (no computer needed)
1. Create a GitHub repo and upload everything in this folder, including the hidden .github folder.
2. Open the Actions tab > Build APK > Run workflow (it also runs on every push).
3. When the run finishes, open it and download GlassCalendar-apk under Artifacts. Unzip it to get app-debug.apk.
