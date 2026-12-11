# PQM Meeting

Local-first Vietnamese meeting recorder.

- **Android Lite:** `PQM-Meeting-Lite-v<version>.apk`
- **Windows Full:** `PQM-Meeting-Full-Setup-v<version>-x64.exe`
- **Latest downloads:** [GitHub Releases](https://github.com/PhamQuangMien/pqm_meeting/releases/latest)
- **Update manifest:** [`update.json`](update.json) — version, versionCode, download URLs, SHA-256 and sizes.

## What's new in 0.1.4

- Windows runs as a **single instance**: launching it again raises the existing window instead of opening a second task.
- Nearby Sync pairing no longer needs a scannable QR: enter the Windows IP, certificate fingerprint and the 6-digit code shown on the receiver. The receiver keeps its port between launches.
- Android QR scanning handles rotated camera frames, shows camera errors, and refreshes a paired PC's address over mDNS while keeping the pinned fingerprint.
- Clearer transcription failures (worker stderr log, failed job instead of a false "done") and an empty-transcript hint in session details.
- Smaller downloads: the Android APK is R8-shrunk and arm64-only (91.98 MB → 21.99 MB); the Windows installer drops unused Qt modules and uses the bundled PyAV for imports (158.16 MB → 127.22 MB).

## Install

**Android:** download the APK, allow installation from the browser/file manager, then grant microphone and notification permissions. Android 8.0+ on **arm64-v8a** devices.

**Windows:** run the setup EXE. It installs per-user under `%LOCALAPPDATA%\Programs\PQM Meeting`. Meeting data, models and configuration stay under `%LOCALAPPDATA%\PQM Meeting` and are preserved by upgrades/uninstall.

## Updates

Both apps read `update.json`, compare their installed version, download over HTTPS, verify SHA-256, and require an explicit confirmation.

- **Android Lite:** Android opens its system installer; the user completes the install. No silent upgrade.
- **Windows Full:** the app closes, runs the verified installer silently, and reopens. It refuses while recording or while an AI job is running. Meeting data, models and configuration are preserved. If the helper cannot run, download the EXE from Releases and install it manually.

## Privacy

No telemetry, no account, no automatic audio upload. Recordings stay on the device unless you export them or send them to a paired device over the local network.

## Repository scope

This public repository contains only this README, `update.json` and release binaries (APK/EXE). **Source code, model weights and signing keys are not published.**
