# ⚡ The ShadowForge Archives: Project Milestones

This document records the architectural progression of KageMux. From its beginning as a basic command-line script to a fully autonomous kinetic media workspace, each logged milestone represents a calculated enhancement in pipeline automation and container optimization.

***

### KageMux v1.3.5 (Shroud Decimal Episode & Filename Safety Fix)
This patch stops video resolution, bit-depth, frame-rate, and audio channel numbers from bleeding into Shroud decimal episode names, fixes dot-separated special and movie numbering, and hardens output filename and TimeWeaver folder checks.
* **No More Resolution or Technical Tag Bleed:** Updated Shroud Designation Engine so trailing tags such as `576p`, `1080p`, `10-bit`, `24fps`, `4k`, `6ch`, or `5.1` are ignored while genuine decimal episodes and three-to-four-digit episode numbers stay intact. Examples: `Trigun.1998.S01E04.576p.DVD.mkv` extracts `04` (not `04.576`), and `Show.S01E04.5.mkv` still extracts `04.5`.
* **Cleaner Dot-Separated Specials & Movies:** Fixed `OVA`, `OAD`, `ONA`, `Special`, `Movie`, `Film`, and promo (`PV`, `Trailer`, `CM`) parsing when filenames use dots as separators before technical tags. Examples: `Show.Movie.01.576p.DVD.mkv` extracts `Movie_01`, and `Show.OVA.10-bit.mkv` extracts `OVA` instead of `OVA_10`.
* **Hardened Output Filenames & TimeWeaver Checks:** Expanded automatic filename formatting and Pre-Flight override cleaning to strip hidden control, bidirectional display override, and path-separator characters while stripping trailing CRC32 tags safely in constant tail time. TimeWeaver also checks that each synchronized file stays directly inside its expected output folder before saving.

### KageMux v1.3.4 (Keep All Audio Tracks, ShadowSight Language Fix & Movie Year Filter)
This update adds an opt-in Keep All Audio Tracks mode for multi-dub releases, adds Hindi and full source-language preservation in ShadowSight Intercept, expands the Shroud release-year filter to cover classic and modern movies (`1900` to `2099`), and strengthens input and output sanitization.
* **Keep All Audio Tracks Toggle:** Added a new opt-in checkbox inside **Audio & Subtitle Rules** that disables same-language audio deduplication. Multi-dub releases (such as classic and remastered dubs or commentary tracks) keep every audio track with its original sanitized title while the Audio Fallback Priority list still picks one default track.
* **ShadowSight Hindi & Source-Language Preservation:** Added Hindi to KageMux's built-in language list (now 13 languages) and updated ShadowSight Intercept so any valid 3-letter source language tag outside the built-in list stays preserved instead of resetting to `Unknown / Undefined`.
* **Full Movie & Anime Release-Year Filter (`1900`-`2099`):** Expanded Shroud Designation Engine's year filter from `2023`-`2027` to `1900` through `2099`. Classic and modern movie years such as `1988` or `2001` are no longer mistaken for episode numbers or decimal suffixes. Example: `Akira 1988 [1080p].mkv` no longer picks `1988` as the episode number.
* **v1.3.4 Input & Rendering Hardening:** Enforced strict 3-letter language-tag validation, stripped leading option flags with bounded sanitization on track titles and tool output logs, switched ShadowSight audio labels to plain-text rendering, enforced strict boolean checks for `Keep All Audio Tracks`, and capped source filename parsing at 1,024 characters.

### KageMux v1.3.3 (Primary Dialogue Priority & Commentary Protection)
This hotfix ensures main show audio always wins over commentary and audio-description tracks in the same language, adds clear purge labels for dropped auxiliary tracks, and hardens commentary metadata checks.
* **Primary Dialogue Priority Over Commentary:** Upgraded same-language audio selection so main dialogue tracks always beat commentary and visually-impaired audio-description tracks, even when a commentary track uses a higher-tier codec, more channels, or a higher bitrate. Commentary and audio-description tracks are detected automatically from MKV container flags as well as English and Japanese track names, while single-track files keep their only track safely.
* **Clear Auxiliary Track Purge Logs:** Added a dedicated `Commentary / Auxiliary track` drop reason to `[PURGED]` audio log entries so users can see immediately why a commentary or audio-description stream was removed in favor of main dialogue.
* **Bounded Auxiliary Metadata Validation:** Enforced strict dictionary and boolean flag validation alongside length-capped, linear-time track-name checks so malformed MKV container flags or oversized track titles cannot trigger false matches or slow down batch scans.

### KageMux v1.3.2 (Opus 5.1 Audio Fix & Complete Purge Logs)
This patch refines surround audio scoring for efficient Opus 5.1 tracks, upgrades multi-track audio purge logging with clear channel, bitrate, and drop-reason details, and adds container metadata bounds and log sanitization hardening.
* **Opus 5.1 Surround Scoring Fix:** Lowered the low-bitrate surround cutoff for Opus 5.1+ tracks to 128 kbps while keeping the 192 kbps threshold for other lossy codecs (such as AAC, AC-3, and E-AC-3). Efficient 128 to 191 kbps Opus 5.1 encodes now keep their full surround channel score instead of dropping to stereo scoring.
* **Complete Multi-Track Audio Purge Logs:** Upgraded same-language audio evaluation so files with three or more tracks in the same language select the winning track first and log every purged track clearly. Each `[PURGED]` entry now displays the track's channel layout, bitrate (when available), and exact drop reason (`Starved surround`, `Lower codec/channel score`, `Lower bitrate`, or `Duplicate / Equal bitrate`).
* **v1.3.2 Metadata Bounds & Log Sanitization Hardening:** Enforced strict numeric and length bounds on parsed track IDs, attachment IDs, audio channel counts, bitrates, durations, and track names from MKV container metadata, restricted normalized language tags to valid two-to-three-letter codes, and expanded terminal escape, control-character, and bidirectional-override stripping across Core Resonance console reports, batch audit logs, and track names.

### KageMux v1.3.1 (The Guided Armory & ShadowSight UX Patch)
This update streamlines first-time dependency setup inside The Armory, improves ShadowSight Pre-Flight discoverability and persistence, and adds targeted security hardening across tool discovery and Pre-Flight scanning.
* **Guided Armory Dependency Onboarding:** Added live `Found` and `Missing` status badges beside `mkvmerge.exe`, `mkvextract.exe`, and `ffmpeg.exe` inside The Armory, paired with official **Get MKVToolNix** and **Get FFmpeg** download buttons, a **Copy WinGet Command** clipboard helper, and a one-click non-destructive **Auto-Detect** scan across Windows `PATH` and standard install folders that fills missing paths without replacing valid ones.
* **ShadowSight Pre-Flight UX & Persistence:** Updated the main routing checkbox to `Enable ShadowSight Intercept (Pre-Flight Queue & Track Overrides)` for clearer discoverability, saved the checkbox preference across app launches, and clarified the primary confirmation button inside ShadowSight to **Confirm & Start**.
* **v1.3.1 Discovery & Pre-Flight Hardening:** Added pure in-memory local-drive and NTFS Alternate Data Stream checks rejecting mixed-slash UNC and Windows device paths before any disk or network call, symlink target inspection blocking remote UNC and current-working-directory escapes while preserving local WinGet links, zero-subprocess Armory onboarding restricted to allowlisted HTTPS download hosts, and a 30-second timeout, safe UTF-8 decoding, and strict track ID validation on the Pre-Flight telemetry scan.

### KageMux v1.3.0 (The Audio Rules, Pre-Flight & Audit Trail Update)
This milestone introduces customizable audio and subtitle filtering, bitrate-aware audio scoring, an editable Pre-Flight filename queue inside ShadowSight Intercept, instant pre-run folder scans, and automatic archival batch reports alongside a full v1.3.0 security hardening pass.
* **Audio Priority Builder & Bitrate-Aware Scoring:** Replaced the fixed audio language dropdown with an **Audio & Subtitle Rules** window featuring a drag-and-drop (and Move Up/Down) language fallback chain that automatically migrates older settings. Upgraded audio track selection so higher-bitrate tracks win codec and channel ties before falling back to duration, while capping starved low-bitrate lossy 5.1+ surround tracks below 192 kbps to stereo-equivalent scoring.
* **Purge Unwanted Subtitles & Zero-Subtitle Safety Net:** Added an optional `Purge Unwanted Subtitles` toggle with a configurable keep-list (defaulting to English and Japanese) inside **Audio & Subtitle Rules**. Manually locked ShadowSight subtitle tracks and Forced/Signs & Songs tracks in kept languages are always preserved, and if zero tracks match the keep-list, KageMux automatically keeps all original subtitles with a warning.
* **Pre-Flight Verification Queue (ShadowSight Intercept):** Expanded ShadowSight Intercept with an editable filename table showing source files and projected output filenames before processing starts. Custom edits preserve CRC32 placeholder placement and pass strict filename sanitization and collision checks before muxing.
* **Instant Pre-Run File Count Scan (`[SCAN]`):** Added an immediate `[SCAN]` summary in Core Resonance whenever a file or folder is selected, dropped, or `Include Subfolders` is toggled, including a reminder when top-level scans find zero MKVs while nested MKVs exist.
* **Archival Audit Trail (`ShadowForge_Report_*.txt`):** Added automatic UTF-8 batch reports saved inside `KageMuxed` at the end of every batch (including aborted runs), recording active rules, output filenames, kept and dropped track counts, warnings, status, and final CRC32 checksums. When bypassing `KageMuxed`, in-place report writing stays off by default unless opted in so media folders stay clean.
* **v1.3.0 Security & Boundary Hardening:** Enforced strict non-negative integer track ID validation before tool execution, full-ancestry symlink and Windows junction containment across scans, output folders, and batch reports, strict Pre-Flight filename sanitization blocking path traversal, reserved Windows device names, and leading option flags, exclusive-create sanitized audit reports, and bounded 256 KB configuration file validation.

### KageMux v1.2.12 (The Subfolder Scope & Phantom Font Patch)
This update makes folder scanning safer by default, enables automatic subtitle font recovery during Phantom Reconstruct repairs, and strengthens path and link containment across all processing pipelines.
* **Include Subfolders Toggle (Safer Default Scans):** Added a persistent `Include Subfolders` checkbox (off by default) in the main routing panel so processing a folder only scans top-level MKV files and leaves nested `Extras` or `OP+ED` subfolders untouched unless turned on. When a top-level scan finds no MKV files while nested MKV files exist, KageMux logs a clear reminder to enable `Include Subfolders`.
* **Always-On Phantom Reconstruct Font Recovery:** Upgraded Phantom Reconstruct to automatically extract and reattach valid embedded subtitle fonts (`.ttf`, `.otf`, `.ttc`, `.woff`, `.woff2`) into its isolated hidden temporary workspace alongside optional cover art when `Keep Embedded Cover Art` is checked. All recovered attachments pass ID, filename, and MIME sanitization, failed extractions log a warning without stopping the batch, and **Sever Forge** cancels active extraction cleanly.
* **Symlink, Junction & Local Tool-Path Hardening:** Enforced strict symlink and Windows junction containment across folder scans (ShadowForge, Phantom Reconstruct, TimeWeaver, and Nexus Assembler) and output folder writes (`KageMuxed` and `Nexus_Assembled`). Hardened dependency validation to allow local absolute `.exe` paths only (blocking network UNC paths and control characters) and safely coerce missing or explicit `null` configuration values on startup.

### KageMux v1.2.11 (The Cover Art Preservation Patch)
This update adds optional embedded cover art preservation across MKV optimization and repair workflows while keeping existing subtitle font retention and non-destructive defaults unchanged.
* **Keep Embedded Cover Art Toggle:** Added a persistent `Keep Embedded Cover Art` option (off by default) in the main routing panel so users can keep embedded posters and cover images (such as `cover.png`) inside processed MKV files instead of stripping them.
* **ShadowForge Attachment Preservation:** Updated the ShadowForge pipeline to retain all valid embedded attachments (both subtitle fonts and cover art images) whenever `Keep Embedded Cover Art` is checked, while keeping its default behavior of preserving subtitle fonts and stripping embedded images when unchecked.
* **Safe Phantom Reconstruct Cover Recovery:** Upgraded Phantom Reconstruct to extract embedded `image/*` cover attachments with `mkvextract` into the isolated hidden temporary workspace and reattach them cleanly during MKVMerge container rebuilds. Attachment IDs, filenames, and MIME types are validated and sanitized before reattachment, failed or missing cover extractions log a warning and continue safely without breaking the batch, and **Sever Forge** cancels active cover extraction cleanly on demand.

### KageMux v1.2.10 (The Sever Forge & Standalone Episode Patch)
This update resolves an episode parsing gap on standalone `E##` filenames, introduces the Sever Forge emergency stop control across all four processing pipelines, and eliminates GitHub API update rate-limit errors.
* **Sever Forge (Emergency Stop):** Replaced the locked primary action button with a crimson `Sever Forge` button whenever ShadowForge, Phantom Reconstruct, TimeWeaver, or Nexus Assembler is running. Clicking it immediately terminates active MKVToolNix and FFmpeg subprocesses, cancels in-progress CRC32 hashing, blocks partial files from being written, purges hidden temporary workspaces, and outputs a clearly marked aborted batch report. Closing the window during a run also triggers clean subprocess termination so no background encoders are left orphaned.
* **Standalone Episode Tag Recognition:** Expanded Shroud episode extraction to recognize standalone `E##` tags (such as `Fmc E01` or `Fmc E02_kagemux`), dotted/hyphenated `Ep` and `Episode` labels, and spaced season tags (`S01 E01`, `S00 E01`), eliminating accidental `00` fallbacks while continuing to ignore hex CRC tags and resolution numbers.
* **Zero-Quota Update Checks & Rate-Limit Fallback:** Upgraded the GitHub updater to send conditional `ETag` checks (zero API quota on unchanged releases), apply a 1-hour cooldown to startup auto-checks while keeping manual checks immediate, and automatically fall back to the GitHub Releases web redirect whenever the GitHub API rate limit is reached on shared or VPN networks.

### KageMux v1.2.9 (The Cinema Nomenclature & Hardening Update)
This release expands the Shroud Designation Engine for theatrical features and extended disc releases while completing a full pre-release security and stability hardening pass across the updater, file pipelines, and Windows integration.
* **Expanded Special & Feature Extraction:** Updated Shroud parsing to capture `OAD` and `ONA` tags alongside `OVA`, and added dedicated `Movie` and `Film` pattern matching (generating `Movie_XX` for numbered entries or `Movie` for standalone features).
* **Movie Title Redundancy Filter:** Added a formatting guard that omits the redundant `- Movie` segment when the user's custom Show Title already includes `Movie` or `Film`.
* **Verified Karasu Auto-Updates:** Hardened the Karasu updater to enforce HTTPS-only GitHub download domains and redirects over TLS 1.2+, verify file completeness, Windows executable headers, and SHA-256 digests before swapping binaries, and confine swaps strictly to the application folder. If KageMux is installed in a read-only folder or a release digest is unavailable, the updater safely opens the official GitHub release page instead.
* **Non-Destructive Output & Collision Protection:** Protected original source MKV files and batch outputs from silent overwrites. When bypassing the `KageMuxed` folder produces the same filename as the source, KageMux appends `_kagemux` before `.mkv` (and `_1`, `_2`, etc. for any duplicate output names), preserves 8-character hex filenames from stripping down to an empty stem, and requires non-empty output verification before finalizing files.
* **Isolated Temporary Workspaces & Safer Path Handling:** Moved ShadowForge, Phantom Reconstruct, TimeWeaver, and Nexus Assembler temporary files into unique hidden workspaces that always clean up on exit or failure and are skipped during recursive scans. Resolved all queued input paths to absolute paths and hardened FFmpeg auto-detection to ignore the current working directory.
* **Resilient Config & Windows Context Menu:** Upgraded configuration saving to atomic writes with an automatic fallback to `%APPDATA%\KageMux` when running from a read-only folder like `Program Files`. Hardened Windows Context Menu registration to cleanly handle errors and stale keys, and aligned the compiled executable output directly to `KageMux.exe` so shortcuts and context-menu entries stay valid across updates.

### KageMux v1.2.7 (The CRC32 Amputation Protocol)
This release eliminated duplicate checksum suffixes when reprocessing previously tagged media files.
* **Pre-Flight Legacy Hash Stripping:** Added a pre-flight sanitization pass that detects and removes trailing 8-character hex CRC32 tags from source filenames before episode parsing, standalone CRC appending, or Shroud renaming.

### KageMux v1.2.6 (The Tiered Omni-Linguist Update)
This scoring overhaul replaced flat subtitle weights with a two-tier evaluation hierarchy and deeper codec metadata inspection.
* **Two-Tier Subtitle Scoring Matrix:** Rebuilt the Omni-Linguist Subtitle Matrix with Tier 1 Format Architecture scores (`ASS`/`SSA`/SubStation = 3,000, `SRT`/SubRip/Text = 2,000, bitmap/other = 1,000) combined with Tier 2 Source Designation weights (Fansub = +500, Streaming = +200, neutral fallback = +150, BD/`PGS` = +100).
* **Deep Codec Metadata Inspection:** Expanded subtitle track detection to read both primary codec names and internal container codec identifiers so SubStation Alpha and SubRip variants are classified accurately during scoring and Phantom Reconstruct extraction.

### KageMux v1.2.4 (The Reverse Telemetry & Year Guard Patch)
This regex hardening pass resolved episode misidentification on titles containing leading digits or modern release years.
* **Right-to-Left Loose Episode Matching:** Replaced forward single-match fallback parsing with reverse token scanning (`1`-`4` digits), ensuring trailing episode numbers take precedence over leading numbers in show titles.
* **Release Year Exclusion:** Expanded the numeric exclusion filter to ignore `2023`, `2024`, `2025`, `2026`, and `2027` alongside resolution and codec integers (`1080`, `720`, `480`, `2160`, `264`, `265`).
* **ShadowSight UI Text Fix:** Corrected a stray double ampersand in the ShadowSight Intercept checkbox label.

### KageMux v1.2.3 (The ShadowSight Audio Matrix Update)
This update expanded ShadowSight Intercept from subtitle-only selection into full pre-flight audio and subtitle telemetry control.
* **Manual Audio Language Mapping:** Expanded the ShadowSight Intercept modal with per-track audio language selectors (12 ISO 639-2 options) for standard ShadowForge runs, overriding incorrect source audio metadata before the scoring engine evaluates tracks.
* **1 MB Updater Buffering:** Increased the background update downloader buffer size from 16 KB to 1 MB for faster release transfers.
* **Themed Context Menus:** Applied palette-matched menu styling across the entire application so right-click and dropdown menus match ShadowForge Dark and Obsidian Ronin themes.

### KageMux v1.2.2 (The Content-Aware Nexus Update)
This upgrade gave the Nexus Assembler direct content inspection to classify external subtitle files accurately even when folder names are generic.
* **Subtitle Content & Header Parsing:** Added `.ass`/`.ssa` header tag inspection and dialogue sampling (detecting Hangul, Japanese Kana, Chinese Hanzi, Cyrillic, and common English words) after stripping inline style overrides.
* **Expanded Language & Scope Guards:** Broadened folder and filename tag matching across 10 languages (`eng`, `jpn`, `chi`, `kor`, `spa`, `fre`, `ger`, `rus`, `por`, `ita`), excluded the target root folder and `KageMuxed` output folder from parent-folder language matching, and defaulted remaining unidentified assets to English.

### KageMux v1.2.1 (The Shroud Media Matrix & Rate-Limit Update)
This release decoupled source media type from video resolution in the Shroud UI and hardened the updater against GitHub API throttling.
* **Decoupled Media Type & Resolution Selectors:** Split the Shroud resolution dropdown into separate `Type` (`TV / Web`, `Blu-ray`, `DVD`, `SR DVD`) and `Res` (`1080p`, `810p`, `720p`, `576p`, `540p`, `480p`) controls, dynamically formatting `BD_`, `DVD_`, and `SR_` prefixes.
* **GitHub API 403 Rate-Limit Handling:** Added HTTP 403 rate-limit detection (60 unauthenticated requests/hr) to the update checker, showing an informational notice on manual checks and logging a quiet warning on startup checks.

### KageMux v1.2.0 (The Nexus Assembler Update)
This major architectural deployment transitions the application from a strict subtractive container optimizer into a universal media assembly workspace.
* **The Nexus Assembler Module:** Integrated a universal multi-track multiplexing engine directly into the graphical interface. The system executes an agnostic recursive scan to locate base video files and seamlessly absorbs identically named external audio streams, subtitle scripts, and global fonts into a unified master container.
* **Dynamic Language Inference:** Engineered an automated parsing routine within the Nexus loop. The engine actively reads folder nomenclature to assign the correct ISO 639-2 language tags to external assets during the injection process.
* **Omni-Linguist Matrix Refinement:** Restructured the subtitle parsing matrix to mathematically score all duplicate SDH and Signs & Songs tracks. The engine now routes all isolated subsets through the full codec hierarchy, ensuring that superior formats like `.ass` or `.srt` permanently capture the forced designation over weaker retail streams like `.pgs`.
* **Fused Tag Extraction:** Enhanced the Shroud Designation Engine to seamlessly bypass fused season integers (such as S01 or S2). This allows the system to accurately isolate embedded media tags (including OP, ED, OVA, and SP) without breaking the alphanumeric episode sequence or triggering zero-state fallbacks.

### KageMux v1.1.9 (Matrix Decoupling & Interface Polish)
This structural revision optimized the graphical interface for a logical top-to-bottom workflow and purged native Windows rendering artifacts.
* **ShadowSight Intercept Integration:** Officially renamed the interactive pre-flight window and moved it higher in the visual hierarchy to ensure a proper sequential setup.
* **Decoupled Output Routing:** Detached the CRC32 hashing mechanism from the directory pathing logic. Operators can now append hashes independently and skip the `KageMuxed` directory to output files right next to the source files.
* **State Machine Locking:** Built an autonomous lock that visually disables the standalone CRC checkbox the moment the Shroud Engine is armed, stopping conflicting hashing loops.
* **Interface Rendering Polish:** Applied strict QSS transparency rules to the `QScrollArea` to override default operating system graphics, injecting a modern rounded scrollbar. Additionally, removed redundant text from progress labels to let native PyQt6 bars handle numerical tracking.

### KageMux v1.1.8 (The ShadowSight Intercept Protocol)
This update deployed a manual override function to bypass automated mathematical track evaluations.
* **Interactive Pre-Flight Scan:** Integrated a thread-safe intercept that pauses the background processor before multiplexing initiates. The engine parses the first MKV file and generates a graphical modal displaying all available subtitle streams.
* **Mathematical Obliteration:** Modified the subtitle matrix to accept manual commands. The system now assigns a 500,000-point override to the user's targeted track, safely ignoring standard tie-breaker algorithms (like ASS versus SRT comparisons).
* **Nameless Track Synchronization:** Built a metadata fallback that applies "Unknown Track" to empty subtitle streams in both the UI and the core engine, ensuring forced selections never fail from string matching errors.

### KageMux v1.1.7 (The Recursive Blindness Patch)
This logic update hardened the batch renaming sequence against internal string processing failures.
* **Underscore Delimiter Integration:** Restructured the Shroud episode extraction logic to natively accept underscores (`_`) as valid data boundaries.
* **Word Boundary Elimination:** Removed strict `\b` regex limitations that previously forced the engine to output episode `00` when processing files previously named by KageMux. The application can now safely loop its own naming outputs without dropping sequence numbers.

### KageMux v1.1.6 (The Absolute Pathing Hotfix)
This urgent patch protected the core configuration file from temporary data corruption during shell launches.
* **Current Working Directory Anchor:** Fixed a configuration reset error caused by the Windows Context Menu integration. The engine now finds its installation path using an absolute `sys.executable` command instead of relying on the volatile Windows shell CWD.
* **Rogue File Prevention:** This pathing anchor permanently stops the application from dropping blank `kagemux_config.json` templates into media folders during right-click execution.

### KageMux v1.1.5 (The OS Integration Update)
This release elevated the application from a standalone tool into a deeply embedded Windows media workspace.
* **Windows Context Menu Injection:** Built native operating system integration. Operators can toggle system integration inside the Armory Configuration to generate a local registry key, granting them the ability to right-click any folder to launch the workspace with the path pre-loaded.
* **The Karasu Nomenclature Override:** Adjusted the Karasu courier to permanently fix Windows Shell version drift. The updater now takes the old versioned file just to delete it, outputting the new binary specifically as `KageMux.exe` so local shortcuts never break.

### KageMux v1.1.4 (The URL Sanitization Patch)
This update broadened the Shroud Designation validation matrix to stop URL-breaking characters prior to file creation.
* **Expanded Character Ban:** Automatically blocks brackets (`[` and `]`), ampersands (`&`), and plus signs (`+`) from user inputs to prevent URL encoding errors and storage API routing crashes.
* **Automated Failsafe Scrubbing:** Replicated the validation array inside the core renaming code to autonomously remove illegal characters in the background if the GUI checks are bypassed.

### KageMux v1.1.3 (The B2 Routing Override)
This hotfix implemented strict input cleaning to fix routing conflicts with external cloud platforms and URL shorteners.
* **Comma Neutralization:** Built a GUI intercept to immediately stop execution and trigger a warning modal if a comma (`,`) is found in the Show Title or Fansub Group text boxes.
* **Database Integrity:** Modified the core formatting engine to automatically strip commas from the final string, ensuring structural compliance with B2 storage systems.

### KageMux v1.1.2 (The Decimal Decoupling Hotfix)
This rapid logic update overhauled the regex targeting matrix to fix episode extraction bugs triggered by alphanumeric formats and dot-delimited text.
* **Alphanumeric OP/ED Capture:** Improved the capture groups to seamlessly handle alphanumeric theme variations (such as `NCED01`), fixing a boundary error that defaulted these media files to `00`.
* **Resolution Tag Bleed:** Separated base integers from following decimals via a `clean_decimal` function. This explicitly ignores video resolution tags (like `.1080` or `.264`), preventing them from contaminating the fractional episode syntax.

### KageMux v1.1.1 (The Nomenclature Patch)
This update refined the Shroud episode extraction logic to isolate irregular release formats without catching excess metadata.
* **Irregular Format Isolation:** Improved the regex engine to target `OVA`, `ONA`, `Special`, and `SP` variables. The system flawlessly grabs these tags and their integers while dropping trailing resolution metadata like `(BD_1080p)`.
* **Season 0 Preservation Protocol:** Built an explicit bypass for `S00` metadata anomalies. Rather than stripping the season tag and forcing a collision with standard episodes, the system safely preserves the `S00Exx` string for prequels and specials.

### KageMux v1.1.0 (The Courier Protocol)
This significant deployment established fully autonomous updating mechanics and delivered major UI aesthetic optimizations.
* **The Karasu Handoff Protocol:** Built a headless background executable (`karasu.exe`) to bypass Windows file locks. KageMux downloads the payload asynchronously, hands the file to Karasu, and terminates itself. Karasu handles the binary swap, deletes the `.old` file, and reboots the application.
* **Bilateral Control Layout:** Split the top navigation bar into a dynamically stretched format. Theme and Armory settings are anchored left, while the Update checker and Ko-fi portal are anchored right for perfect geometric balance.
* **Shroud Designation UI Polish:** Rebalanced UI proportions by granting 75% space to the Title input and 25% to the Group input. Added an 8-pixel top margin to visually detach inputs from the activation switch.

### KageMux v1.0.3 (The Shroud Fortification)
This rapid update fortified the Shroud Designation Engine to fix Windows pathing errors and deploy intelligent fractional episode padding.
* **Fractional Episode Synchronization:** Built dynamic integer padding for decimal formats. When a fractional episode is detected (like `05.5`), it zero-pads the base integer (`05.0`) to guarantee correct alphanumeric sorting in Windows.
* **Nomenclature Preservation:** Calibrated regex parameters to capture accurate OP and ED string variations instead of aggressively replacing them with generic tags.
* **Strict Character Sanitization:** Hardened the naming logic to actively purge illegal Windows characters (`< > : " / \ | ? *`), completely preventing `[WinError 123]` crashes.
* **Extraction Failsafes:** Modified extraction parameters with strict word boundaries to stop the engine from misidentifying hex CRC values as episode numbers.

### KageMux v1.0.0 (The Architectural Ascension)
This major milestone transitioned KageMux from a basic script into a high-performance Python app by adopting PyQt6 and standardized naming systems.
* **PyQt6 Framework Migration:** Completely overhauled the graphical interface with native PyQt6. Deployed dynamic QSS styling with two aesthetic profiles (ShadowForge Dark and Obsidian Ronin) and thread-safe background processing.
* **Shroud Designation Engine:** Added an autonomous batch renaming protocol to synthesize show titles, resolutions, and fansub groups into a strict format (`(Hi10)_Title_-_01_(1080p)_(Group)_(CRC).mkv`).
* **Omni-Linguist Subtitle Fail-Safe:** Improved the subtitle matrix to intercept blank or `und` metadata, guaranteeing disguised "Signs and Songs" tracks never hijack the default MKV path.
* **Void-State Diagnostics:** Added a diagnostic toggle to the terminal. When armed, the engine catches fatal memory faults and prints raw Python stack traces for rapid debugging.
* **Cyclic Redundancy Bypass:** Rebuilt the batch filter to safely ingest MKV files containing preexisting CRC hashes while maintaining a strict anti-loop barrier for `KageMuxed` directories.

### KageMux v0.9.1 (The Global Routing Update)
This release deployed global audio routing, tightened fallback parameters, and modernized the interface visuals.
* **Global Audio Routing Matrix:** Added a native dropdown to define target languages (Chinese, Korean, English, or Auto) before batch execution. The system dynamically assigns the MKV `Default` flag to the chosen stream.
* **Intelligent Fallback Parameters:** Built a non-blocking fallback loop. If a file lacks the targeted language, the system defaults to Japanese routing to guarantee uninterrupted processing.
* **Missing Tag Inference:** Improved the parsing logic to handle undefined audio streams by reading raw track titles to infer and map the correct ISO 639-2 tags.
* **Modernized UI Rendering:** Bypassed Windows rendering limits on dropdown menus by applying custom X11 styling declarations to match the proprietary dark theme perfectly.

### KageMux v0.8.17 (The Telemetry & Metadata Patch)
This update fixed aggressive metadata erasure bugs and introduced smart language telemetry harvesting.
* **Intelligent Telemetry Harvesting:** The audio engine was upgraded to intercept embedded ISO 639-2 MKV tags, running them through an internal dictionary to output clean, standardized track data.
* **Metadata Preservation Protocol:** Fixed a logic bug that assigned blank text to non-standard audio streams. The engine gracefully falls back to original track names to prevent media players from displaying generic placeholders.
* **Strict Language Flagging:** The engine now explicitly forces the `--language` command flag across all audio tracks to ensure perfect hardware player recognition.

### KageMux v0.8.16 (The TimeWeaver Unification Update)
This patch bridged secondary tools into the global pathing rules and fixed graphical UI anomalies.
* **TimeWeaver Pipeline Unification:** Connected synchronization outputs directly to global routing logic. The system now automatically calculates CRC32 checksums or targets the `KageMuxed` directory based on main user settings.
* **Persistent Taskbar Branding:** Fixed a Windows API bug triggered by drag-and-drop actions by declaring a default global icon sequence for all spawned windows.
* **Transient Modal Architecture:** Configured child dialog boxes to act as transient dependents of the main interface, unlocking local drag-and-drop mechanics for internal text boxes.
* **Streamlined Nomenclature:** Removed redundant "VFR" phrasing across all graphical surfaces to build a cleaner "TimeWeaver" feature identity.

### KageMux v0.8.14 (The Synchronization Milestone)
This major update deployed synchronization tools and overhauled subtitle metadata handling for advanced splitters.
* **VFR TimeWeaver Module:** Added a dual-directory sync tool. The engine uses `mkvextract` to rip Variable Frame Rate timecodes from a source folder and injects them into new encodes, restoring lip-sync automatically.
* **Strict SDH Inclusivity:** Rebuilt the subtitle engine to prioritize Hearing Impaired tracks. The system assigns `Default` and `Hearing Impaired` flags directly to the SDH track for immediate accessibility playback.
* **Standardized Forced Flags:** Fixed LAV Splitter logic issues by reserving the `Forced Display` flag exclusively for "Signs & Songs" tracks, strictly matching MKVToolNix guidelines.
* **Pristine Core Resonance Logging:** Muted raw progress spam from the terminal, allowing the engine to compile files silently while generating clean final reports.

### KageMux v0.8.10 (The Paradox Protocol)
* **Metadata Singularity Enforcement:** Mirrored the internal MKVToolNix GUI logic by forcing the app to strip leftover `Default` flags from secondary streams, ensuring a single default path.
* **Forced Display Overrides:** Shifted subtitle multiplexing parameters from outdated syntax to the modernized `--forced-display-flag` for maximum hardware support.

### KageMux v0.8.5 (The Inclusivity Override)
* **SDH Exclusivity Targeting:** Modified the subtitle logic to stop standard English selection if an SDH track is detected, placing accessibility in the primary slot.
* **Metadata Protection Ring:** Rebuilt the tagging script to preserve unique ripper group identifiers rather than overwriting them with generic normalized languages.

### KageMux v0.8.0 (The Kinetic Telemetry Milestone)
This release drastically reduced user friction by adding OS-aware drag-and-drop processing.
* **Kinetic Drag and Drop Engine:** Operators can drag single files or massive TV batch folders directly from Windows Explorer into the UI for instant pathing.
* **Intelligent Dependency Detection:** The system automatically hunts for MKVToolNix and FFmpeg in default system directories during startup, bypassing manual configuration completely.
* **Native Taskbar Identity:** Hooked into the Windows Shell API to display proprietary branding on the local taskbar.
* **UI State Synchronization:** Progress bars automatically reset to zero the moment a new target is processed.

### KageMux v0.7.2 (The Environment Integration Update)
* **Automated Armory Paths:** Established the foundation for intelligent startup scanning, letting the system verify background dependencies using Windows PATH variables.

### KageMux v0.7.1 (The Metadata Fallback Patch)
This update brought critical resilience mechanics to stop data loss when handling malformed source files.
* **Advanced Tie-Breaker Protocol:** When two duplicate audio codecs of exact quality tie in points, the engine checks physical track length to preserve the full stream while purging truncated samples.
* **Corrupt Header Fallbacks:** If a media file lacks standard duration metadata, the engine runs an aggressive secondary scan to calculate length via embedded byte tags.
* **Lore-Accurate Telemetry:** Updated the terminal to dynamically alter the final summary header based on the active processing pipeline.

### KageMux v0.7.0 (The Architectural Refactor)
* **Unified Scoring Matrix:** Streamlined audio evaluation logic to boost processing speed, lower memory use, and ensure stability across both pipelines.
* **Core Resonance Summaries:** Stopped terminal text spam during multiplexing. The app silently aggregates removals and prints a clean file-by-file summary report at completion.

### KageMux v0.6.3 (The Omni-Linguist Patch)
* **Intelligent Subtitle Parsing:** The system standardizes complex subtitle tags while keeping critical source acronyms intact (like `[CR]`, `[AMZN]`).
* **Serialized Subtitle Metadata:** Unified custom text attributes into clean naming conventions (`(Signs & Songs)`, `(SDH)`).
* **Tactical Visual Overhaul:** Deployed a dark visual aesthetic across the entire interface to lower eye strain during encoding workflows.

### KageMux v0.6.2 (The Core Engine Baseline)
This foundational release established the ShadowForge architecture and advanced automated logic.
* **The ShadowForge Engine:** Deployed the primary audio matrix to filter tracks by codec tier and channel arrays.
* **The Phantom Reconstruct Pipeline:** Added the emergency fallback protocol to repair corrupt headers by extracting naked streams via FFmpeg and rebuilding them.
* **Dual-Audio Routing:** Added automatic recognition of Japanese and English audio to map Default and Forced subtitle flags.
* **Automated Hash Generation:** Injected CRC32 checksum generation to automatically append verification numbers to final filenames.
* **The Armory Configuration:** Added a UI window for operators to manually link backend executable files.

### KageMux v0.3 Release (Initial Prototype)
* **CLI Engine Wrapper:** The foundational proof-of-concept interface that wrapped raw command-line utilities into a basic graphical container.
* **Basic Batch Automation:** Enabled simple folder parsing to negate the need for file-by-file manual track isolation.