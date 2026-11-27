# Car Service Log

A phone app for keeping a service logbook for one or more cars.

- Add several cars (name, rego, odometer)
- Log each service: date, km done at, km next due (with +5,000 / +10,000 / +15,000 shortcuts), optional due date
- Tick boxes for oil filter, air filter and fuel filter
- Notes for each service
- Shows how many km or days until the next service, flagged OK, due soon or overdue
- Works offline, and installs to the home screen
- Backup and restore to a file

Data is stored on the phone only. Use **Save backup** now and then.

## Install on Android (APK)

On the phone, open **https://github.com/Jeh-byte/car-service-log/releases/latest/download/car-service-log.apk**, tap the download, allow "Install unknown apps" for Chrome if asked, then Install. Install newer APKs over the top to keep the log. Uninstalling deletes the log, so save a backup first.

## Web version (iPhone or Android)

Open https://jeh-byte.github.io/car-service-log/, then:

- **iPhone (Safari):** Share button → *Add to Home Screen*
- **Android (Chrome):** ⋮ menu → *Add to Home screen* / *Install app*

The web version and the APK keep separate data. Move it across with Save backup / Restore backup.

## How the APK is built

Same pipeline as Brad's Grease Log: every push to `main` runs `.github/workflows/android.yml` (Capacitor wrap via `scripts/android-prepare.sh`, Gradle build, signing, emulator smoke test via `scripts/android-smoke.sh`, then a GitHub release). Signing uses the key in `C:\Users\jacqu\peptide-log-signing\` through the repo secrets `ANDROID_KEYSTORE_B64` and `ANDROID_KEYSTORE_PASSWORD`.

Bump `CACHE` in `sw.js` on every change.
