# PQM Meeting

Local-first Vietnamese meeting recorder.

- **Android Lite:** `PQM-Meeting-Lite-v<version>.apk`
- **Windows Full:** `PQM-Meeting-Full-Setup-v<version>-x64.exe`
- **Latest downloads:** [GitHub Releases](https://github.com/PhamQuangMien/pqm_meeting/releases/latest)
- **Update manifest:** [`update.json`](update.json) — version, versionCode, download URLs, SHA-256 and sizes.

## What's new in 0.1.3

- Model AI downloads directly from pinned Hugging Face revisions with per-file SHA-256 verification, resume and rollback; each model explains its purpose and hardware needs.
- Meeting-room defaults tuned for speakers 1–3 m away, plus placement guidance on the recording screens (phone in the middle of the table; laptop near the centre or a USB conference microphone).
- New PQM Meeting logos for Android, Windows and the installer.
- No new dependencies; the installer payload stays the same size.

## Install

**Android:** download the APK, allow installation from the browser/file manager, then grant microphone and notification permissions. Android 8.0+.

**Windows:** run the setup EXE. It installs per-user under `%LOCALAPPDATA%\Programs\PQM Meeting`. Meeting data, models and configuration stay under `%LOCALAPPDATA%\PQM Meeting` and are preserved by upgrades/uninstall.

## Updates

Both apps read `update.json`, compare their installed version, download over HTTPS, verify SHA-256, and require an explicit confirmation.

- **Android Lite:** Android opens its system installer; the user completes the install. No silent upgrade.
- **Windows Full:** the app closes, runs the verified installer silently, and reopens. It refuses while recording or while an AI job is running. Meeting data, models and configuration are preserved. If the helper cannot run, download the EXE from Releases and install it manually.

## Privacy

No telemetry, no account, no automatic audio upload. Recordings stay on the device unless you export them or send them to a paired device over the local network.

## Repository scope

This public repository contains only this README, `update.json` and release binaries (APK/EXE). **Source code, model weights and signing keys are not published.**
