LIFE DIARY 2.0 — ANDROID SOURCE
================================

WHAT IS INCLUDED
- Android WebView app with the LIFE DIARY 2.0 interface.
- Local browser storage for diary entries.
- Goals, Plans, Tasks, Habits and Reminders schedule native Android alerts.
- Two alerts per dated/time entry: due-time alert and a follow-up "may have been missed" alert 1 hour later.
- Alerts are cancelled when an entry is marked Completed or Missed, or deleted.
- Scheduled alerts are restored after device reboot.
- GitHub Actions workflow builds a debug APK in the cloud.

IMPORTANT LIMITS
- A date AND time are required to schedule alerts.
- The missed alert is a prompt; it does NOT automatically change the record's status to Missed.
- Android 13+ requires notification permission. Android 12+ may require exact-alarm access.
- Samsung battery restrictions can delay alerts. Set app battery usage to Unrestricted.
- This source has not been built or tested on your actual phone. Verify notifications after installing.
- This is a debug APK. For public distribution, create a signed release build and protect its signing key.

BUILD APK USING ONLY YOUR ANDROID PHONE (GitHub)
================================================
1. Download and extract this ZIP using your phone's Files app.
2. Open github.com in Chrome and sign in (or create a GitHub account).
3. Create a new repository. Name it life-diary-2-android. Choose Private if you prefer.
4. Upload the extracted project files and folders into the repository. IMPORTANT: upload the CONTENTS of this folder, including app/, build.gradle, settings.gradle, gradle.properties and .github/. Do not upload only the outer ZIP.
5. Open the repository's Actions tab. If asked, enable GitHub Actions.
6. Select "Build LIFE DIARY 2.0 APK" and tap "Run workflow" (or wait for the first push build).
7. Wait for the workflow to finish with a green check mark.
8. Open the successful workflow run, scroll to Artifacts, and download "LIFE-DIARY-2.0-debug-APK".
9. Extract the downloaded artifact ZIP. You will find app-debug.apk inside.
10. Tap app-debug.apk to install. If Android asks, allow Chrome/Files to install unknown apps.

AFTER INSTALL
- Open LIFE DIARY and allow notifications.
- Allow exact alarms if Android opens that setting page.
- Samsung Settings > Apps > LIFE DIARY 2.0 > Battery > Unrestricted (wording may vary).
- Create a test task with a date/time a few minutes ahead. Keep the app installed and test both due and follow-up alerts.
- Do not clear app data or uninstall, or local entries and scheduled alert records may be lost.

PROJECT STRUCTURE
- app/src/main/assets/ : app interface files
- app/src/main/java/com/example/lifediary/ : Android notification and WebView code
- .github/workflows/build-apk.yml : cloud APK build
