# PQM Meeting

Local-first Vietnamese meeting recorder.

- **Windows Full 0.1.5:** [PQM-Meeting-Full-Setup-v0.1.5-x64.exe](https://github.com/PhamQuangMien/pqm_meeting/releases/download/v0.1.5/PQM-Meeting-Full-Setup-v0.1.5-x64.exe)
- **Android Lite 0.1.4 (unchanged):** [PQM-Meeting-Lite-v0.1.4-arm64.apk](https://github.com/PhamQuangMien/pqm_meeting/releases/download/v0.1.4/PQM-Meeting-Lite-v0.1.4-arm64.apk)
- **Latest release:** [GitHub Releases](https://github.com/PhamQuangMien/pqm_meeting/releases/tag/v0.1.5)
- **Update manifest:** [`update.json`](update.json) — version, versionCode, download URLs, SHA-256 and sizes.

## What's new in 0.1.5 (Windows)

- The sidebar is grouped into **Công việc** (Tổng quan, Ghi âm, Cuộc họp, Nhận dạng & xử lý) and **Trợ lý & hệ thống** (Trợ lý AI, Nearby Sync, Model AI, Cài đặt), with the current group/page in the top bar.
- Recognition page follows 01 source → 02 configuration → 03 queue, and the queue can cancel the selected job, delete the selected queued/finished job, or clear all finished jobs. Double-click a row to open the meeting.
- Default ASR chain: Silero VAD → optional DeepFilterNet denoise → **PhoWhisper Large** → Whisper Large-v3 cross-check. Previous-segment context improves continuity and can be disabled.
- **Zipformer Vietnamese INT8 via sherpa-onnx** is supported for fast CPU drafts; the runtime is bundled and the ~34 MB model downloads on demand.
- **DeepFilterNet denoising** runs on a 48 kHz derived copy (the original recording is never changed). The ~27 MB Windows tool is downloaded on demand and enabled in Settings.
- Model weights stay outside the installer; every downloaded model/tool is checked against a pinned SHA-256. Android Lite remains at 0.1.4.

## Install

**Android:** download the APK, allow installation from the browser/file manager, then grant microphone and notification permissions. Android 8.0+ on **arm64-v8a** devices.

**Windows:** run the setup EXE. It installs per-user under `%LOCALAPPDATA%\Programs\PQM Meeting`. Meeting data, models and configuration stay under `%LOCALAPPDATA%\PQM Meeting` and are preserved by upgrades/uninstall.

## Updates

Both apps read `update.json`, download over HTTPS, verify SHA-256, and require an explicit confirmation.

- **Android Lite:** Android opens its system installer; the user completes the install. No silent upgrade. Android remains at versionCode 5 / 0.1.4.
- **Windows Full:** the app closes, runs the verified installer silently, and reopens. It refuses while recording or while an AI job is running. Meeting data, models and configuration are preserved. If the helper cannot run, download the EXE above and install it manually.

## Privacy

No telemetry, no account, no automatic audio upload. Recordings stay on the device unless you export them or send them to a paired device over the local network.

## Repository scope

This public repository contains only this README, `update.json` and release binaries (APK/EXE). **Source code, model weights and signing keys are not published.**
