# Fusion Game Booster v1.1

Native Kotlin project. No root. Minimum Android 8 (API 26), target Android 11 (API 30).

## What's included
- Gaming-style dark dashboard and device monitor (RAM, battery level/temperature, network type).
- Floating overlay service with a user-selected app allowlist.
- Auto-show when a selected app is detected in foreground; hide when another app is foreground.
- User-adjustable panel width/height and selectable accent color.
- Usage Access and Display Over Other Apps settings shortcuts.
- Storage, app cache and Do Not Disturb system-settings shortcuts.
- GitHub Actions workflow to compile a debug APK and upload it as an artifact.

## Build with GitHub Actions (no Android Studio required on your phone)
1. Sign in to GitHub and create a new repository, e.g. `FusionGameBooster`.
2. Upload/extract all files from this project into the repository. Keep the `.github/workflows/build-apk.yml` path.
3. Commit the files to the `main` branch.
4. Open the repository's **Actions** tab.
5. Select **Build Fusion Game Booster APK**, then **Run workflow** (or wait for push build).
6. Open the completed workflow run. In **Artifacts**, download `Fusion-Game-Booster-debug`.
7. Extract the downloaded artifact ZIP to get `app-debug.apk`.
8. Transfer APK to Android phone and install. If prompted, allow installing unknown apps for the app used to open it.

## First run
1. Open Fusion Game Booster.
2. Open Floating Window Settings.
3. Grant Usage Access and Display Over Other Apps permissions in Android settings.
4. Select Telegram, WhatsApp, Free Fire or other apps that should trigger the overlay.
5. Set panel width, height and accent color; save.
6. Return to the main screen and start Auto Floating Service.

## Honest Android limitations
- Usage Access event polling is best-effort; OEM battery restrictions and Android background limits can delay detection or stop the service. For reliable long sessions, allow background activity/autostart where the phone manufacturer offers those settings.
- The service uses a foreground notification while monitoring.
- This version uses selectable preset colors, not a full RGB color picker.
- The crosshair is a simple visual reticle, not aim assistance; some games may block or disallow overlays.
- Storage/cache buttons open Android's settings pages. Android does not permit this app to silently clear another app's private cache or force-stop arbitrary apps.
- Preloading another game's private assets, forcing CPU/GPU clocks, changing thermal throttling, and guaranteeing higher FPS are not available to a normal no-root app.
- Test on physical devices running Android 8, 9, 10 and 11 before distributing.
