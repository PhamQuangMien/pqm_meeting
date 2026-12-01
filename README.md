# PQM Meeting Lite

Local-first Vietnamese meeting recorder for Android.

- **Download the latest APK:** [GitHub Releases](https://github.com/PhamQuangMien/pqm_meeting/releases/latest)
- **Update manifest:** [`update.json`](update.json) (version, versionCode, APK URL, SHA-256, size)
- **Minimum Android:** 8.0 (API 26)
- **Privacy:** no telemetry, no account, no automatic audio upload. Recordings stay on the device unless you export or send them to a paired Windows machine over the local network.

## Install

1. Open the latest release and download the `.apk` asset named `PQM-Meeting-Lite-v<version>.apk`.
2. Allow installation from your browser/file manager if Android asks.
3. Grant microphone permission when recording starts; grant notification permission for foreground recording controls.
4. Silero VAD is either bundled in the APK or can be installed from the app with a pinned SHA-256.

The app's update checker reads `update.json` from this repository and verifies the APK SHA-256 before opening the system installer. It never installs silently.

## Source code

This public repository intentionally contains only this README, `update.json` and release assets. Source code and signing keys are kept private by the project owner.

## Verification

Every release publishes the APK SHA-256 in `update.json` and in `SHA256SUMS.txt` where applicable. Debug APKs are never published as releases.

## Status

Android builds in this repository are release-signed by the project owner. Physical-device, 3-hour recording and Vietnamese ASR accuracy tests are tracked privately and are not claimed here.
