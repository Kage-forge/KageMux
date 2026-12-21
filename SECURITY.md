# Security Policy and Technical Architecture

KageMux is distributed as a closed-source, standalone Windows binary pair (`KageMux.exe` and `karasu.exe`). This document describes the verified security boundaries, integrity controls, and vulnerability reporting process for KageMux `v1.3.5`.

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `v1.3.5` | Yes |
| `< 1.3.5` | No |

## Core Security Guarantees

1. **Verified HTTPS/TLS 1.2+ Update Checks and SHA-256 Downloads:**
   - Update checks connect exclusively over HTTPS with TLS 1.2 or higher to `https://api.github.com/repos/Kage-forge/KageMux/releases/latest`.
   - Requests use conditional `ETag` headers (`If-None-Match`) to avoid wasting rate limits, apply a 1-hour cooldown to startup auto-checks (manual checks run immediately), and fall back to a strict HTTPS redirect check on `https://github.com/Kage-forge/KageMux/releases/latest` when shared networks hit rate limits.
   - Binary update downloads enforce an HTTPS domain allowlist (`github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`), reject untrusted redirects and embedded URL credentials, enforce a 150 MB payload ceiling, verify `Content-Length` completeness, confirm the Windows PE (`MZ`) header, and verify the exact 64-character SHA-256 digest published on GitHub Releases before staging handoff.
   - When an application directory is read-only or a verified release SHA-256 digest is unavailable, automatic replacement is disabled and KageMux opens the official GitHub Releases page in the user's browser instead.

2. **Strict Folder Containment and Atomic Binary Swaps (`karasu.exe`):**
   - The headless updater helper (`karasu.exe`) anchors all path validation to its own resolved executable directory and exits immediately if source or staged paths resolve outside that folder.
   - `karasu.exe` rejects symlinks on source, staged `.tmp`, target `KageMux.exe`, and backup paths, and enforces strict filename allowlists (`kagemux*.exe` and `.tmp`).
   - Before touching the installed binary, `karasu.exe` independently re-verifies the PE (`MZ`) header, 150 MB size limit, and expected SHA-256 digest using constant-time comparison.
   - Binary replacement uses a backup-and-swap sequence with transient Windows file-lock retries, automatic rollback to the `.old` backup on failure, staged `.tmp` cleanup on error, and a post-swap SHA-256 re-verification before relaunching `KageMux.exe`.

3. **Subprocess Safety and Emergency Termination (Sever Forge):**
   - External tools (`mkvmerge.exe`, `mkvextract.exe`, `ffmpeg.exe`, and `karasu.exe`) are always executed via explicit argument lists (`shell=False`) with `stdin` detached (`DEVNULL`) and `CREATE_NO_WINDOW` set.
   - Track IDs and attachment IDs parsed from container metadata (including the ShadowSight Pre-Flight telemetry scan) are strictly validated as bounded non-negative 32-bit signed integers (`0` to `2,147,483,647`, rejecting booleans, negative values, non-integers, and overflow values) before scoring, tool execution, or dialog rendering. The Pre-Flight `mkvmerge.exe -J` telemetry scan enforces a 30-second timeout, safe UTF-8 decoding with replacement (`errors="replace"`), and JSON object root validation.
   - Parsed audio and subtitle metadata enforces strict numeric and string bounds: audio bitrate tags (`tag_bps`) reject non-finite numbers, strings longer than 64 characters, and values above `10^12` bps; audio channel counts are bounded to `1` through `64` (falling back safely to `2` when invalid); duration fields reject non-finite or negative values and oversized strings; codec identifiers and track names are length-capped before inspection; and ISO 639-2 language tags normalize strictly to exact 3-letter lowercase ASCII codes (inputs are capped at 64 characters, control/bidirectional/BOM characters are rejected, hyphen/underscore segments must be ASCII alphanumeric, recognized 2-letter and 3-letter aliases including `hi` -> `hin` map cleanly, and invalid values default to `und`).
   - ShadowSight Intercept renders audio track labels explicitly in plain-text mode (`PlainText`) so untrusted container titles cannot be interpreted as HTML or rich text, and preserves unrecognized valid 3-letter source language tags safely instead of coercing them to `und`.
   - Auxiliary and commentary audio detection enforces strict container-metadata validation and linear-time pattern matching: track property bags must be dictionaries, MKV commentary and visually-impaired flags require strict boolean true values (ignoring truthy strings or integers), raw track names are truncated at 1,024 characters and sanitized to a 256-character cap before inspection, and name classification uses a bounded, ReDoS-safe pattern with no nested quantifiers.
   - Dependency lookup and Armory **Auto-Detect** perform pure in-memory local Windows drive-letter and NTFS Alternate Data Stream (`:`) checks before any disk or network call, rejecting mixed-slash UNC paths (`\\`, `//`, `\/`, `/\`), Windows device prefixes, relative paths, and control characters. During `PATH` and standard Windows install-folder discovery, symlink targets are inspected to block remote UNC paths, device prefixes, and current-working-directory escapes while preserving valid local WinGet links. Missing or explicit `null` configuration values coerce safely to empty strings, **Auto-Detect** only populates missing or invalid fields without overwriting valid paths, and processing actions stay disabled until valid local tools are configured.
   - Guided Armory dependency onboarding executes zero subprocesses: **Get MKVToolNix** and **Get FFmpeg** enforce an HTTPS host allowlist (`mkvtoolnix.download` and `www.gyan.dev`) before opening the user's browser, and **Copy WinGet Command** only copies static commands to the clipboard without running them.
   - Triggering **Sever Forge** (or closing the window during a batch) signals thread-safe cancellation, terminates active MKVToolNix or FFmpeg subprocesses, stops in-progress CRC32 hashing, prevents partial outputs from being committed, and deletes temporary workspaces.

4. **Non-Destructive Output Protection and Isolated Workspaces:**
   - Source MKV files are never modified or overwritten in place.
   - Working files are written inside unique hidden temporary directories (`.kagemux_tmp_*`) that are skipped during recursive scans and cleaned up automatically on completion, error, or abort.
   - Outputs must pass non-empty file verification before being moved to their final destination. If bypassing the `KageMuxed` output folder would match a source or existing filename, KageMux automatically appends `_kagemux` and numeric suffixes (`_1`, `_2`, etc.) to prevent silent overwrites.
   - Folder scans (including instant pre-run `[SCAN]` checks, optional **Include Subfolders** traversal, nested MKV detection, TimeWeaver, and Nexus Assembler), output directories (`KageMuxed` and `Nexus_Assembled`), and batch audit report targets enforce full-ancestry symlink and Windows junction checks. Traversal never follows links, skips symlinks and Windows junctions on subdirectories and files, requires resolved targets to remain strictly inside the selected root folder, and refuses to create or write outputs or reports through symlink or junction paths. TimeWeaver also verifies that each resolved final output path stays directly inside the expected target directory or `KageMuxed` folder before moving the synchronized file.
   - Automatic output filename formatting (plain mode and Shroud mode across source stems, show titles, group names, resolutions, media types, and CRC values) and editable filenames in the ShadowSight Pre-Flight Verification Queue are strictly sanitized before execution. KageMux strips C0/C1 control characters (`0x00`-`0x1F`, `0x7F`-`0x9F`), Unicode BOM, bidirectional override characters (`U+202A`-`U+202E`, `U+2066`-`U+2069`), path separators (`/`, `\`), and invalid Windows characters; prevents dot-only stems, drive prefixes, UNC paths, parent-directory traversal (`..`), Windows reserved device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1` to `COM9`, `LPT1` to `LPT9`), and leading option flags (`-`, `@`); enforces a 200-character filename cap on overrides; falls back to `Unknown_Title` or the generated default filename when an edit is invalid; and strips trailing legacy CRC32 tags in bounded O(1) tail time to avoid quadratic backtracking on long whitespace-padded stems.
   - Episode and special extraction validates string inputs, caps source filenames at 1,024 characters before matching, uses bounded digit quantifiers, and enforces linear ReDoS-safe episode and unit-tag boundaries blocking resolution, bit-depth, frame-rate, channel-layout, codec, and 4-digit ASCII release-year (`1900` to `2099`) suffixes from bleeding into decimal episode numbers or special tags.
   - Batch audit reports (`ShadowForge_Report_YYYYMMDD_HHMMSS.txt`), Core Resonance console file reports (`Target` and `[PURGED]` entries), streamed child subprocess output lines, and normalized audio and subtitle track names pass through centralized text sanitization that strips ANSI CSI, OSC, 8-bit CSI (`0x9B`), and 2-byte ESC terminal escape sequences, C0/C1 control characters (`0x00`-`0x1F`, `0x7F`-`0x9F`), Unicode BOM, bidirectional override characters, and newlines/line separators. Track titles passed to `mkvmerge` or rendered in ShadowSight are truncated at 1,024 characters, capped at 256 sanitized characters, and stripped of leading whitespace and CLI option flags (`-`, `@`). Streamed child subprocess stdout lines logged to Core Resonance are truncated at 2,048 characters and capped at 1,024 sanitized characters, and purge reason labels are capped at 120 characters. Audit reports also verify full-ancestry symlink and junction safety, skip linked targets, and open output files with exclusive creation so existing files are never overwritten.
   - During Phantom Reconstruct, embedded subtitle font attachments are always recovered and embedded `image/*` cover art attachments are recovered when **Keep Embedded Cover Art** is enabled. All recoverable attachments are filtered to non-negative integer IDs and recognized font or image MIME types/extensions, extracted via `mkvextract.exe` into the isolated temporary workspace under fixed internal filenames rather than untrusted metadata names, and reattached only after stripping control characters, path separators, invalid Windows filename characters, and leading CLI flag prefixes from attachment names and validating MIME types. Any failed or empty attachment extraction logs a warning and continues container repair safely without failing the batch, and **Sever Forge** cancels active extraction cleanly.

5. **Zero Usage Tracking and Scoped Local State:**
   - KageMux collects zero usage data, analytics, crash telemetry, or media library metadata.
   - Outbound network traffic is limited to GitHub Release update checks/downloads and explicit user clicks on the Ko-fi support link, GitHub Releases link, or allowlisted Armory download links (`mkvtoolnix.download` and `www.gyan.dev`).
   - Configuration files (`kagemux_config.json`) enforce bounded validation before use: files over 256 KB are skipped, language lists are capped at 128 scanned entries and normalized to recognized ISO 639-2 codes, boolean flags (including `enable_shadowsight` and `keep_all_audio`) are strictly checked (`is True`, rejecting truthy strings or integers), and malformed or null tool paths are coerced safely to empty strings. Settings save atomically via temporary file replacement with disk sync and fall back to `%APPDATA%\KageMux` when the app runs from a read-only folder such as `Program Files`.
   - Optional Windows Context Menu integration writes only to the current-user registry hive (`HKEY_CURRENT_USER\Software\Classes\Directory\shell\KageMux`), requires no administrator privileges, and removes its entries when disabled.

## Verifying Release Integrity

Before running a downloaded release, verify its SHA-256 hash in PowerShell against the official checksums listed on the [GitHub Releases](https://github.com/Kage-forge/KageMux/releases) page.

### Official `v1.3.5` Checksums

| File | Size | SHA-256 |
| :--- | :--- | :--- |
| `KageMux_v1.3.5.zip` | `41.09 MB` | `0F8AD2C52DB8558D38DD0A3B10FFAD3387491D3BCE49AA18C415C370EEAB5710` |
| `KageMux.exe` | `34.82 MB` | `02C4C49D193214E91764A5F9B0EFD9BB4B5F59CEE0CBB5F721D918BBF8D3F336` |
| `karasu.exe` | `7.00 MB` | `723384A520E471A66623A7398688A9A4E193B024E0CAB06DAB8568175765C8C9` |

### PowerShell Verification Commands

```powershell
Get-FileHash .\KageMux_v1.3.5.zip -Algorithm SHA256
Get-FileHash .\KageMux.exe -Algorithm SHA256
Get-FileHash .\karasu.exe -Algorithm SHA256
```

## Reporting a Vulnerability

1. Do not open a public issue with exploit details.
2. Use GitHub's **Private Vulnerability Reporting** tab (`Security` -> `Report a vulnerability`) to report issues privately.
