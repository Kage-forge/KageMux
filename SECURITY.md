# Security Policy and Technical Architecture

KageMux is distributed as a closed-source, standalone Windows binary pair (`KageMux.exe` and `karasu.exe`). This document describes the verified security boundaries, integrity controls, and vulnerability reporting process for KageMux `v1.2.12`.

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `v1.2.12` | Yes |
| `< 1.2.12` | No |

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
   - Dependency lookup validates local-only absolute `.exe` paths, rejects network UNC paths (`\\` or `//`) and control characters, coerces missing or explicit `null` configuration values safely to empty strings, excludes the current working directory (`.`) when scanning the system `PATH` for `ffmpeg.exe`, and keeps processing actions disabled until valid local tools are configured.
   - Triggering **Sever Forge** (or closing the window during a batch) signals thread-safe cancellation, terminates active MKVToolNix or FFmpeg subprocesses, stops in-progress CRC32 hashing, prevents partial outputs from being committed, and deletes temporary workspaces.

4. **Non-Destructive Output Protection and Isolated Workspaces:**
   - Source MKV files are never modified or overwritten in place.
   - Working files are written inside unique hidden temporary directories (`.kagemux_tmp_*`) that are skipped during recursive scans and cleaned up automatically on completion, error, or abort.
   - Outputs must pass non-empty file verification before being moved to their final destination. If bypassing the `KageMuxed` output folder would match a source or existing filename, KageMux automatically appends `_kagemux` and numeric suffixes (`_1`, `_2`, etc.) to prevent silent overwrites.
   - Folder scans (including optional **Include Subfolders** traversal, nested MKV detection, TimeWeaver, and Nexus Assembler) enforce strict symlink and Windows junction containment. Traversal never follows links, skips symlinks and Windows junctions on both subdirectories and files, requires resolved targets to remain strictly inside the selected root folder, and refuses to create or write outputs through symlink or junction output directories (`KageMuxed` or `Nexus_Assembled`).
   - During Phantom Reconstruct, embedded subtitle font attachments are always recovered and embedded `image/*` cover art attachments are recovered when **Keep Embedded Cover Art** is enabled. All recoverable attachments are filtered to non-negative integer IDs and recognized font or image MIME types/extensions, extracted via `mkvextract.exe` into the isolated temporary workspace under fixed internal filenames rather than untrusted metadata names, and reattached only after stripping control characters, path separators, invalid Windows filename characters, and leading CLI flag prefixes from attachment names and validating MIME types. Any failed or empty attachment extraction logs a warning and continues container repair safely without failing the batch, and **Sever Forge** cancels active extraction cleanly.

5. **Zero Usage Tracking and Scoped Local State:**
   - KageMux collects zero usage data, analytics, crash telemetry, or media library metadata.
   - Outbound network traffic is limited to GitHub Release update checks/downloads and explicit user clicks on the Ko-fi support link or GitHub Releases link.
   - Settings save atomically via temporary file replacement with disk sync and fall back to `%APPDATA%\KageMux` when the app runs from a read-only folder such as `Program Files`.
   - Optional Windows Context Menu integration writes only to the current-user registry hive (`HKEY_CURRENT_USER\Software\Classes\Directory\shell\KageMux`), requires no administrator privileges, and removes its entries when disabled.

## Verifying Release Integrity

Before running a downloaded release, verify its SHA-256 hash in PowerShell against the official checksums listed on the [GitHub Releases](https://github.com/Kage-forge/KageMux/releases) page.

### Official `v1.2.12` Checksums

| File | Size | SHA-256 |
| :--- | :--- | :--- |
| `KageMux_v1.2.12.zip` | 40.05 MB | `007B52851C100DE2D4980ABA9467DF3A1FEA739734FFF1905A49D40A41B65069` |
| `KageMux.exe` | 33.72 MB | `DF18B1D553B09EAB8CC50392304311A8E22EC3F599BB1CDB71B504A480AD4FCA` |
| `karasu.exe` | 7.00 MB | `723384A520E471A66623A7398688A9A4E193B024E0CAB06DAB8568175765C8C9` |

### PowerShell Verification Commands

```powershell
Get-FileHash .\KageMux_v1.2.12.zip -Algorithm SHA256
Get-FileHash .\KageMux.exe -Algorithm SHA256
Get-FileHash .\karasu.exe -Algorithm SHA256
```

## Reporting a Vulnerability

1. Do not open a public issue with exploit details.
2. Use GitHub's **Private Vulnerability Reporting** tab (`Security` -> `Report a vulnerability`) to report issues privately.
