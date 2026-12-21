# ⚡ KageMux

[![Version](https://img.shields.io/badge/Version-v1.3.5-blue.svg)](https://github.com/Kage-forge/KageMux/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6.svg)](#how-to-install-windows)
[![Python](https://img.shields.io/badge/Built_With-Python-3776AB.svg)](#)
[![PyQt6](https://img.shields.io/badge/UI-PyQt6-41CD52.svg)](#)
[![Engine](https://img.shields.io/badge/Engine-MKVToolNix_%26_FFmpeg-4E5D94.svg)](#required-free-tools)
[![License](https://img.shields.io/badge/License-Proprietary_Freeware-585B70.svg)](./LICENSE)

KageMux is a free, standalone Windows app that cleans, renames, repairs, and organizes MKV video batches automatically.

It prepares MKV folders for media servers like Plex and Jellyfin or encoding tools like HandBrake and StaxRip. KageMux pairs with MKVToolNix and FFmpeg to remove duplicate audio, pick the best subtitles, and keep filenames consistent. Your original source files stay safe because KageMux never overwrites them.

> **Repository Notice:** This GitHub repository hosts official KageMux Windows releases, user documentation, and issue tracking only. KageMux is free, standalone proprietary software, and its source code is not published here.

## Key Features

* **⚡ ShadowForge Engine (Automated MKV Optimizer):** Cleans track metadata, keeps the best audio per language, and sets the right default audio and subtitle tracks.
* **🛑 Sever Forge (Emergency Stop):** Halts any running batch immediately, stops active MKVToolNix or FFmpeg jobs, and deletes temporary files without saving partial videos.
* **🏷️ Shroud Designation Engine (Batch File Renamer):** Extracts episode numbers and special tags (`OP`, `ED`, `OVA`, `OAD`, `ONA`, `Special`, `Movie`, `Film`, `Trailer`). Keeps real decimal episodes like `04.5` while ignoring resolution, bit-depth, and audio channel tags like `576p`, `10-bit`, or `5.1`. Strips old CRC32 hashes, skips release years (`1900` to `2099`), and blocks cloud-unsafe characters. Pairs media type (`TV / Web`, `Blu-ray`, `DVD`, `SR DVD`) with resolution (`1080p` to `480p`). Example: `Show Name E01 [1080p].mkv` becomes `(Hi10)_Show_Name_-_01_(1080p)_(Group)_(A1B2C3D4).mkv`.
* **🛡️ Omni-Linguist Subtitle Matrix (Smart Subtitle Picker):** Ranks English and untagged subtitles by format (`ASS`/`SSA`, `SRT`, `PGS`) and source (fansub, streaming, disc). Sets the top full track as default and flags Signs & Songs and SDH tracks clearly.
* **🎚️ Audio Priority Builder (Custom Audio Order, Keep All Audio Tracks & Bitrate Selection):** Drag and drop languages in **Audio & Subtitle Rules** to set your preferred audio fallback order. When two tracks tie in score, higher bitrate audio wins automatically. Turn on `Keep All Audio Tracks` to keep every audio track in every language, such as extra dubs or commentary. KageMux still picks one default track from your priority order.
* **🧹 Purge Unwanted Subtitles (Optional Subtitle Cleanup):** Remove extra subtitle languages while keeping the languages you choose. If no tracks match your list, KageMux keeps all original subtitles automatically.
* **👁️ ShadowSight Intercept (Pre-Run Review Window):** Turn on `Enable ShadowSight Intercept (Pre-Flight Queue & Track Overrides)` to review tracks and filenames before starting. KageMux remembers this checkbox between launches. Fix wrong audio tags across 13 built-in languages, including Hindi. If a track uses another valid source language tag, KageMux keeps that tag intact. Lock a default subtitle and click **Confirm & Start**.
* **📋 Pre-Flight Verification Queue (Editable Output Names):** Opens inside ShadowSight so you can review and edit projected output filenames before processing starts.
* **🔍 Instant Pre-Run Scan (`[SCAN]`):** When you pick a folder or toggle `Include Subfolders`, KageMux counts matching MKV files immediately.
* **📄 Archival Audit Trail (`ShadowForge_Report_*.txt`):** Saves an automatic batch report inside `KageMuxed` with output filenames, track counts, warnings, and final checksums.
* **🌌 Nexus Assembler (Multi-Track Folder Merger):** Scans a folder to merge matching external audio tracks, subtitles, and `Fonts` folders into base MKVs. Detects subtitle languages across 10 languages from subtitle headers, dialogue lines, folder names, and filenames.
* **🛠️ Phantom Reconstruct (Corrupted MKV Repair):** Extracts raw video, audio, and subtitle streams with FFmpeg and rebuilds damaged MKVs into healthy files.
* **🔤 Phantom Font Recovery (Automatic Subtitle Font Retention):** Extracts and restores embedded subtitle fonts automatically during Phantom Reconstruct repairs. When damaged MKV files are rebuilt, your stylized ASS subtitles keep their original fonts.
* **🖼️ Keep Embedded Cover Art (Optional Poster Retention):** Keeps embedded posters and cover images inside your MKV files during optimization and repair. Leave it off to remove cover images while keeping subtitle fonts in ShadowForge.
* **📁 Include Subfolders (Optional Deep Folder Scan):** Keeps subfolder scanning off by default so nested Extras or OP+ED folders stay untouched. When you want to process nested folders at once, turn this option on.
* **⏱️ TimeWeaver (Variable Frame Rate Sync):** Extracts original VFR timestamps from source MKVs and applies them to newly encoded videos to fix lip-sync.
* **🔄 The Karasu Protocol (Verified Background Updates):** Checks GitHub Releases cleanly and verifies each update with a SHA-256 fingerprint before installing. Swaps `KageMux.exe` cleanly in place so your Windows shortcuts never break.
* **⚙️ The Armory (Guided Tool Setup and Right-Click Menu):** Shows live `Found` or `Missing` badges for MKVToolNix and FFmpeg. Includes official **Get MKVToolNix** and **Get FFmpeg** download buttons plus a **Copy WinGet Command** helper. Click **Auto-Detect** to fill missing tools from Windows `PATH` and standard install folders without replacing working paths. Also adds an optional Windows folder right-click shortcut without administrator permission.

## Audio Scoring Hierarchy

When an MKV holds multiple audio tracks for the same language, KageMux scores each track and keeps the winner. If you turn on `Keep All Audio Tracks`, KageMux keeps every audio track. It still uses these rules to pick one default track.

1. **Primary Dialogue First:** Main episode audio always beats commentary and audio-description tracks in the same language. This rule holds even when commentary has a higher codec score or bitrate.
2. **Lossless and High-Res (300 points):** FLAC, TrueHD, DTS-HD MA, and Opus.
3. **Surround Dolby (200 points):** AC-3, E-AC-3, and standard Dolby Digital.
4. **Standard Audio (100 points):** AAC and AAC-LC.
5. **Channel Bonus (+10 points per channel):** A healthy 5.1 track beats a 2.0 track with the same codec. Low-bitrate lossy surround audio drops to stereo scoring (below 128 kbps for Opus, or below 192 kbps for other lossy codecs).
6. **Bitrate Tie-Breaker:** If two tracks tie in score, KageMux keeps the higher-bitrate track.
7. **Duration Tie-Breaker:** If two tracks still tie, KageMux keeps the longer track.

## Required Free Tools

KageMux runs on top of two free Windows utilities. Install them before using KageMux.

* **MKVToolNix (Required):** Powers ShadowForge, Nexus Assembler, and TimeWeaver using `mkvmerge.exe` and `mkvextract.exe`. Download from the [MKVToolNix Official Site](https://mkvtoolnix.download/).
* **FFmpeg (Required for Phantom Reconstruct):** Powers corrupted MKV repair using `ffmpeg.exe`. Download from [FFmpeg Windows Builds](https://gyan.dev/ffmpeg/builds/) (the `ffmpeg-git-full.7z` package works well).

## How to Install (Windows)

1. Open the [Releases](https://github.com/Kage-forge/KageMux/releases) page.
2. Download **KageMux_v1.3.5.zip**.
3. Extract `KageMux.exe` and `karasu.exe` into the same folder on your drive.
4. Keep both files together so verified updates work smoothly.
5. Double-click `KageMux.exe` to start KageMux.

## First-Time Setup (The Armory)

KageMux locks processing buttons at startup until it confirms your MKVToolNix and FFmpeg paths.

1. Launch `KageMux.exe` so it can scan common folders for MKVToolNix and FFmpeg.
2. If KageMux finds every tool, the main buttons unlock automatically.
3. If any tool shows a `Missing` badge, click **Configure Armory**.
4. Click **Get MKVToolNix**, **Get FFmpeg**, or **Copy WinGet Command** to install missing tools.
5. After installing, click **Auto-Detect** to fill missing tool paths automatically without changing working ones.
6. If needed, click **Locate** beside any missing tool to select the `.exe` file manually.
7. Click **Save Configuration** once every tool shows `Found` to unlock the workspace.

## Windows SmartScreen Notice

KageMux is a free, standalone app without a paid commercial certificate yet. If Windows SmartScreen shows a warning, follow these steps:

1. Click **More info** on the SmartScreen window.
2. Click **Run anyway**.

You can check the SHA-256 file fingerprint on the [Releases](https://github.com/Kage-forge/KageMux/releases) page before you run the app.

## For Security Reviewers

* Read [SECURITY.md](./SECURITY.md) for update verification, folder containment, subprocess safety, SHA-256 checksums, and private vulnerability reporting.
* Read [LICENSE](./LICENSE) for the full **Proprietary Freeware** license terms.
* Read [archives.md](./archives.md) for the complete version-by-version release history.

## Support the Forge

KageMux is free to use and collects zero usage data. If it saves you time, you can buy me a coffee to support ongoing updates:

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/kageforge)
