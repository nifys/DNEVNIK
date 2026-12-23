# Дневник — Android HTML prototype

Android WebView wrapper around the HTML prototype. The app's UI is stored in `app/src/main/assets/index.html`.

## GitHub Actions

1. Create an empty GitHub repository.
2. Upload the contents of this folder to the repository root.
3. Open **Actions** and run **Build Дневник APK** (it also runs on pushes to `main` or `master`).
4. Open the successful workflow run and download the `Dnevnik-debug-apk` artifact.

This is a debug APK wrapper for testing. The preview of the widget inside the app is not yet a real Android home-screen widget; that will need a native Android AppWidget implementation in the next stage.

## Features

- Weekly recurring schedule, Monday through Sunday.
- Lessons, breaks and other events.
- Countdown to the next lesson/break and remaining lesson time.
- Separate app and widget preview colors.
- Browser/WebView local storage for schedule and settings.
