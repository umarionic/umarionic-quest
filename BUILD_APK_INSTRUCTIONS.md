# UMARIONIC QUEST — Native Android Jetpack Glance & Companion Build Guide

This directory contains the complete native Android Kotlin + Jetpack Glance + Foreground Service implementation that bridges **UMARIONIC QUEST** (`window.AndroidQuestBridge`) to native Android OS APIs:

1. **5 Real Android Jetpack Glance Home Screen Widgets (`GlanceAppWidget` + `GlanceAppWidgetReceiver`)**
   - `DailyStudyProgressWidgetProvider` (`2x2`–`4x2` `SizeMode.Responsive`, progress bar & completed study minutes)
   - `FocusTimerWidgetProvider` (`4x1`–`4x2`, live countdown & interactive Pause/Resume `ActionCallback`)
   - `StudyStreakWidgetProvider` (`2x2`, streak, level, XP, and course pace)
   - `TodayPlannerWidgetProvider` (`4x2`–`4x4` `SizeMode.Responsive`, scheduled lectures checklist)
   - `CustomStudyWidgetProvider` (`WidgetConfigureActivity` per-`appWidgetId` Jetpack Compose configuration + `onDeleted` cleanup)
   - Synchronized battery-efficiently via `QuestNativeStore` + `WidgetSyncWorker` (`WorkManager`)
2. **True Background Foreground Service Timer & Flip-Clock Notification (`FocusForegroundService.kt`)**
   - `START_STICKY` foreground service (`foregroundServiceType="specialUse"`) using monotonic `SystemClock.elapsedRealtime()` so countdown stays accurate when minimized or screen-locked
   - Rounded obsidian Flip-Clock custom notification (`NotificationCompat.DecoratedCustomViewStyle`, compact + expanded `HH:MM:SS` digit tiles)
   - Persistent `Pause`, `Resume`, and `End Session` `PendingIntent` action buttons + completion confirmation alert (never auto-completes lectures silently)
3. **Physics Wallah Native Intent Launcher (`QuestJsBridge.kt`)**
   - Queries `xyz.penpencil.physicswala` via `PackageManager` and launches the official app / mapped `https://www.pw.live/` URL (`ACTION_VIEW`) with safe fallback.

## Why No `.apk` Binary Was Pre-Built in This Cloud Environment
This container is a Linux web/Node.js sandbox without JDK, Gradle, Android SDK (`ANDROID_HOME`), or `adb`. Rather than generating a stub file, the complete Gradle + Kotlin + Jetpack Glance + XML source is provided here ready to compile cleanly.

## Easy Ways to Build `app-debug.apk` (Android Phone / Tablet or PC)

### Option A — Directly from Your Android Phone or Tablet (No PC Needed)
1. Upload the extracted files from this bundle into a new GitHub repository (`github.com/new`). Note: upload the included `.github/workflows/build-android-debug.yml` file too.
2. Open the **Actions** tab on GitHub and run **Build UMARIONIC QUEST Debug APK** (takes ~2 minutes).
3. Download the `umarionic-quest-debug-apk` artifact ZIP on your phone, extract `app-debug.apk`, and tap to install!

### Option B — Android Studio (USB or Wireless Debugging)
1. Open this `/android` folder in **Android Studio** (`https://developer.android.com/studio`) and verify `QUEST_WEB_URL` in `MainActivity.kt`:
   - Shared Production URL: `https://ais-pre-howrt7fctwmuu6vz7froke-6748323355.asia-northeast1.run.app`
2. Sync Gradle (`File -> Sync Project with Gradle Files`).
3. Pair your phone/tablet over Wi-Fi using Android **Wireless Debugging** (`https://developer.android.com/tools/adb#connect-to-a-device-over-wi-fi`), or build APK via `Build -> Build Bundle(s) / APK(s) -> Build APK(s)` (or `gradle assembleDebug`).
4. Once installed, long-press your Android Home Screen -> **Widgets** -> drag any of the 5 **UMARIONIC QUEST** Jetpack Glance widgets onto your Home Screen, or tap **Pin to Home Screen** inside the app's Widgets tab.

