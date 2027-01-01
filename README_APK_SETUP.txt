NIFTY 50 PRICE ALERT — ANDROID APK PROJECT (v4 / App v2.0)
==========================================================

HA KHARA ANDROID APP PROJECT AAHE — VERCEL VAR UPLOAD KARU NAKA!
Vercel var fakt websites open hotat. Khari installable .apk file fakt
GitHub Actions (kinva Android Studio) varach tayar hote.

--------------------------------------------------
v4 (App v2.0) MADHE NAVIN FEATURES:
--------------------------------------------------
1. Alarm Ringtone Changer: Phone tone picker kinva Custom MP3/audio file (max 15 MB)
2. Notification Ringtone Changer: Vegla Notification tone picker kinva Custom MP3/audio file
   (Android 8+ sathi dynamic notification channel versioning — tone badaltaach naveen channel!)
3. Alert Sound Mode: "Notif + Alarm" (pahile notif tone, mag 2 sec ni Alarm) / Alarm Only / Notification Only
4. Alarm Loop, Auto-Stop timer (15/30/60/120 sec), Vibration toggle, Stop Alarm button
5. Independent Test Alarm ani Test Notification buttons
6. Off-market polling: dar 5 minitani (300s) — market hours madhe 30/60/120 sec

--------------------------------------------------
REAL .APK KASA DOWNLOAD KARAYCHA (GitHub Actions — ~3 minute):
--------------------------------------------------
1. github.com var ek NAVIN repo banva (Ex: nifty50-alert-apk).
2. Ya v4 ZIP la extract kara.
3. Repo madhe "Add file" -> "Upload files" madhun upload kara:
   - settings.gradle, build.gradle, gradle.properties
   - app/ folder
   (Tip: GitHub browser uploader ".github" hidden folder skip karto!)
4. Repo madhe "Add file" -> "Create new file":
   - Exact file path: .github/workflows/build-apk.yml
   - Ya ZIP madhlya "build-apk.yml" cha poorna code paste kara -> Commit changes.
5. Varchya "Actions" tab madhe ja -> "Build Nifty 50 Alert APK" -> "Run workflow".
6. ~2-3 minitanni green tick aalyavar tyavar click kara -> khali "Artifacts" madhun
   "Nifty50-Price-Alert-APK" download kara.
7. Ti ZIP extract kara -> "app-debug.apk" milel -> phone var pathvun Install kara!

--------------------------------------------------
NOTE:
--------------------------------------------------
- Install kelyavar Notification permission Allow kara ani Battery Settings madhe "Unrestricted" nivda.
- Ongoing background monitor notification silent rahil (dar 60 sec la buzz honar nahi);
  ringtone fakt Price Alerts ani Test Alarm / Test Notification var vajel.
- Data source: Yahoo Finance (^NSEI) — free aahe, sadharan ~1-2 min delayed asu shakte.
