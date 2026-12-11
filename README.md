<div align="center">

<img src="cover.png" alt="Jalees Cover" width="100%">

# Jalees

**An ad-free, offline-first Islamic Android companion built from frustration with noisy apps and dated interfaces.**

<br>

<a href="https://github.com/eenmeem/jalees/releases"><img src="https://img.shields.io/github/v/release/eenmeem/jalees?style=for-the-badge&logo=github&color=10b981&labelColor=0f172a" alt="Release"></a>
&nbsp;&nbsp;&nbsp;
<a href="https://github.com/eenmeem/jalees/stargazers"><img src="https://img.shields.io/github/stars/eenmeem/jalees?style=for-the-badge&logo=star&color=f59e0b&labelColor=0f172a" alt="Stars"></a>
&nbsp;&nbsp;&nbsp;
<a href="https://github.com/eenmeem/jalees/releases"><img src="https://img.shields.io/github/downloads/eenmeem/jalees/total?style=for-the-badge&logo=android&color=38bdf8&labelColor=0f172a" alt="Downloads"></a>
&nbsp;&nbsp;&nbsp;
<a href="LICENSE"><img src="https://img.shields.io/github/license/eenmeem/jalees?style=for-the-badge&color=64748b&labelColor=0f172a" alt="License"></a>

<br>

</div>

---

## Screenshots

<div align="center">

| | |
| :---: | :---: |
| <img src="cover1.png" alt="Screenshot 1" width="100%"> | <img src="cover2.png" alt="Screenshot 2" width="100%"> |
| <img src="cover3.png" alt="Screenshot 3" width="100%"> | <img src="cover4.png" alt="Screenshot 4" width="100%"> |

</div>

---

## The Story Behind Jalees

Every time I went looking for a reliable Islamic app on Android, I hit the same wall. Either the app was packed with aggressive ads, pop-ups, and background noise that broke the quiet of reading or checking a prayer time—or it felt stuck years in the past, with cramped menus, dated layouts, and clunky controls that made everyday use tiring.

I didn't want a compromise between a clean interface and practical features, and I didn't want ads anywhere near daily worship. So I started building **Jalees**—first as a personal answer to that exact frustration, then shaped into a calm, fast, and self-contained Android experience where design, accuracy, and privacy live side by side.

---

## How It Came Together

What started as a simple idea to fix the rough edges of daily routines quickly turned into solving real Android engineering problems one by one:

* **Keeping prayer times and widgets alive without opening the app:** Rather than relying on a heavy background loop or waiting for the user to launch the main screen, Jalees computes prayer times directly from solar astronomy—handling declination, equation of time, hour angles, high-latitude rules, and calculation methods—so exact alarms, midnight updates, and boot recovery keep working quietly on their own.
* **Making widgets feel native at any size:** Home and lock screen widgets shouldn't clip text or break when resized. Each widget reads its live bounds, measures glyph widths on the fly, and renders custom typography—like **Amiri Quran**—and monthly prayer heatmaps onto crisp `Bitmap` surfaces where standard views fall short.
* **Giving audio and Quran listening a proper home:** Recitations and live radio streams run through a dedicated `mediaPlayback` foreground service with custom dark and light notification layouts, circular artwork rendering, live waveform animation, and instant playback controls right from the shade.
* **Protecting bundled assets and local data:** Application resources are sealed with **AES-256-GCM** encryption and served through a bounded in-memory LRU cache (`24 MB` cap), while personal logs, streaks, notes, and backups stay right on the device.
* **Sweating the visual details:** System bar insets are captured early so screens settle cleanly without awkward jumps, paired with dark, pure AMOLED, light, and custom themes, subtle haptic feedback, and R8/resource optimization in release builds.

---

## What You Can Do Inside

### Prayer Times & Consistency
* **Next-Prayer Focus:** Live countdown to the upcoming prayer, extra daily times, Jumu'ah handling on Fridays, and support for GPS or manual city selection with Hijri and calculation adjustments.
* **Habit & Streak Tracking:** Log daily prayers, edit past dates when needed, and follow your current streak, best streak, completed days, weekly charts, and monthly/yearly heatmaps.

### Holy Quran, Tafsir & Audio
* **Read & Search:** Move smoothly through surahs, search verses, adjust Arabic text size, and read simplified tafsir without visual clutter.
* **Listen & Save:** Stream recitations with background controls, bookmark verses, and attach color-tagged notes.

### Adhkar, Tasbih & Hadith
* **Daily Adhkar:** Morning and evening collections with per-item counters and clear daily progress.
* **Digital Tasbih:** Built-in presets alongside custom adhkar, target counts, daily goals, optional sound feedback, and daily/weekly history.
* **Hadith Library:** Browse books and chapters, search narrations, and keep annotated bookmarks.

### Radio, Qibla & Personalization
* **Live Radio:** Browse and search Quran broadcasts and streams, use mini and full player controls, and check your most-listened stations.
* **Qibla Direction:** Compass bearing and distance to the Kaaba from your current location.
* **Themes, Offline Packs & Backups:** Switch between Dark, AMOLED, Light, or custom themes, download offline data, and export or import local backups.

---

## Home & Lock Screen Widgets

| Widget | Default Size | Behavior |
| :--- | :---: | :--- |
| **Prayer Times** | `4×1` | Highlights the next prayer, adapts between horizontal and vertical layouts as you resize, and switches Dhuhr to Jumu'ah on Fridays. |
| **Daily Ayah** | `4×2` | Displays a daily verse in Amiri Quran lettering scaled to fit the widget space. |
| **Daily Adhkar** | `4×2` | Shifts between morning and evening adhkar by time of day and lets you tap to step through reminders. |
| **Dual Calendar** | `2×2` | Shows the weekday, Gregorian date, and Umm al-Qura Hijri date in compact or wide shapes. |
| **Prayer Heatmap** | `4×2` | Draws a monthly contribution grid reflecting how consistently daily prayers were logged. |

---

## Installation

1. Grab the latest signed `APK` from [Releases](https://github.com/eenmeem/jalees/releases).
2. Install it on your Android device (allowing installation from unknown sources if your device asks).
3. Grant **Location** and **Notifications / Exact Alarms** permissions when prompted if you want automatic prayer times, adhan alerts, and background widget refreshes.

---

## Privacy & Permissions

* **Yours Alone:** Prayer history, streaks, bookmarks, notes, and settings stay locally on your phone—no ads, no trackers, and no accounts.
* **Why Permissions Are Asked:**
  * `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` — Calculates prayer times and Qibla direction for your spot.
  * `POST_NOTIFICATIONS` / `USE_EXACT_ALARM` / `RECEIVE_BOOT_COMPLETED` — Delivers prayer alerts on time and refreshes widgets across days and reboots.
  * `FOREGROUND_SERVICE_MEDIA_PLAYBACK` — Keeps recitations and radio playing smoothly in the background.

---

## Feedback & Issues

Spot a bug, notice a calculation or display quirk, or have an idea that would make Jalees better? Open an [Issue](https://github.com/eenmeem/jalees/issues) and share what you ran into.
