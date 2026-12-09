# MyMeetily fork

Fork of [Zackriya-Solutions/meetily](https://github.com/Zackriya-Solutions/meetily) with one behaviour change:
**transcribe after recording** instead of live.

Git remotes: `origin` is this fork ([fdlrules4ever/meetily](https://github.com/fdlrules4ever/meetily), branch
`main`), `upstream` is Zackriya-Solutions/meetily. The fork's commits sit on top of upstream `2166bc6`.

## What is different from upstream

- **Recording Settings → "Transcribe After Recording"** (on by default). Records audio only. When the
  recording stops, the saved file is transcribed with the batch path used by Retranscribe, the summary
  is generated (template `standard_meeting`, configured summary model) and a Windows notification is
  shown. Turn it off for upstream's live transcription. Audio is always saved in this mode.
  - Pipeline: `frontend/src-tauri/src/audio/post_recording.rs` (commands `start_post_recording_processing`,
    `get_post_recording_status`, event `post-recording-status`).
  - Started from `frontend/src/hooks/useRecordingStop.ts` after the meeting is saved; progress banner on
    the meeting page (`usePostRecordingStatus.ts`, `PostRecordingBanner.tsx`).
  - Starting a recording in this mode only checks that the configured speech model is downloaded
    (`validate_transcription_model_downloaded`); it is loaded once, after the recording.
- **Settings → Prompts:** edit summary templates (structured form) and the base instructions of the final
  summary prompt (rules 2-8; rule 1 "write in English" stays fixed for the translation step). Overrides are
  stored in `%APPDATA%\Meetily\templates\` and `%APPDATA%\Meetily\prompts\summary_instructions.md`
  (`summary/templates/loader.rs`, `summary/instructions.rs`, `components/SummaryPromptSettings.tsx`).
- **Updates:** no automatic update check at startup and no updater artifacts. Upstream updates would
  replace this build. Check manually from About if needed.
- **"You" / "Others" speaker labels.** In record-only mode the unmixed microphone and system audio are
  also saved as `tracks/mic.mp4` and `tracks/system.mp4` (64 kbit/s, next to the mixed `audio.mp4`, which
  is unchanged and still used for playback). Retranscription transcribes the two tracks separately and
  stores `mic` / `system` in the existing `transcripts.speaker` column. Microphone lines that repeat the
  call audio at the same moment (laptop speakers instead of a headset) are dropped. Without any call
  audio (in-person meeting) lines stay unlabelled. The summary model receives "Me:" / "Others:" prefixes.
  Older recordings and imports have no tracks and are transcribed from the mixed file as before.
  - Recording: `pipeline.rs` (`track_sender`), `recording_saver.rs` (`start_track_accumulation`),
    `incremental_saver.rs` (`new_track`). Transcription: `retranscription.rs`, `speaker_tracks.rs`.
    UI: `VirtualizedTranscriptView.tsx`, `lib/speaker.ts`.
- **"Still recording?" reminder.** Recording Settings → "Still Recording Reminder" (default: after 1 minute,
  options off to 30 minutes). The pipeline's VAD on the mixed microphone + call audio marks every moment it
  hears speech; a watcher started with each recording shows a notification once nobody has spoken for that long,
  then every 10 minutes while it stays quiet. Speech (not loudness) resets it; paused time doesn't count. The
  setting is read when a recording starts. `audio/recording_watch.rs`, hook in `pipeline.rs` (`mark_speech`).
- **Stop when the call ends (Windows).** Recording Settings → "Stop When the Call Ends" (on by default). Call
  apps (Teams, Zoom, a browser with Meet) hold the microphone for the whole call, also while muted, and release
  it when the call ends. Every 5 s the recording watch lists the other programs with an active capture session
  on any microphone (WASAPI audio sessions, Meetily itself excluded). After a call of at least 2 minutes is over,
  the recording stops once nobody has spoken for a minute, at the latest 10 minutes after the call; rejoining
  cancels it. It stops like the tray's Stop (saved, transcribed, summarized) and shows a notification. Logs list
  the program names holding the microphone. Apps that keep the microphone open all the time (e.g. noise
  suppression tools) prevent the stop. `audio/call_detection.rs`, `audio/recording_watch.rs`.
  Not implemented on macOS; the route there would be CoreAudio's process list (macOS 14.4+).
- **Recording indicator.** While recording: red dot on the tray icon (orange when paused) with the recording
  time in its tooltip, red dot on the taskbar button (Windows overlay icon) and a Dock badge (macOS, untested).
  The tray icon matters most, because closing the window hides it to the tray. `recording_indicator.rs`, applied
  from `tray::update_tray_menu_async`.
- **Whisper thread count:** upstream computes a thread count per machine but never passes it to
  whisper.cpp, which then uses its default of 4. `whisper_engine.rs` now calls `set_n_threads`.
- **Welcome screen:** says the transcript is made after recording, and why (only while "Transcribe After
  Recording" is on). Leftover: `components/TranscriptView.tsx` still says "live transcription" in its empty
  state. `MeetingDetails/TranscriptPanel.tsx` imports it but renders `VirtualizedTranscriptView`, so it never shows.

## Building on Windows (verified 2026-11-21)

Prerequisites: VS 2022 Build Tools with the C++ workload, CMake, rustup, Node 22.

1. **Rust 1.99.1** (upstream CI pin). Rust 1.100 changed the `target/` build-dir layout, which breaks
   `ort-sys 2.0.0-rc.10`'s DLL copy step.
   ```powershell
   rustup toolchain install 1.99.1 --profile minimal
   rustup override set 1.99.1
   ```
2. **libclang 20** for `whisper-rs-sys` bindgen. LLVM 23 makes it generate empty (opaque) structs.
   Point `LIBCLANG_PATH` at an LLVM 20 `bin` folder that has `libclang.dll` and `..\lib\clang\20\include`
   (locally: `.toolchain\llvm20\bin`, taken from the official `clang+llvm-20.1.8-x86_64-pc-windows-msvc.tar.xz`).
3. **ONNX Runtime 1.22.0.** The GitHub URL in `frontend/src-tauri/build/onnxruntime.rs` returns 404
   (the `microsoft/onnxruntime` repo was unreachable on 2026-11-21). Take `onnxruntime.dll`,
   `onnxruntime_providers_shared.dll` and `LICENSE` (as `onnxruntime-LICENSE.txt`) from the NuGet package
   `Microsoft.ML.OnnxRuntime` 1.22.0 (`runtimes/win-x64/native/`) into
   `frontend/src-tauri/binaries/onnxruntime/`. Their SHA-256 match the pins in `onnxruntime.rs`, which the
   build script re-verifies.
4. **llama-helper sidecar:**
   ```powershell
   cargo build -p llama-helper --release
   Copy-Item target\release\llama-helper.exe frontend\src-tauri\binaries\llama-helper-x86_64-pc-windows-msvc.exe
   ```
5. **pnpm 9.15.9** (repo pin). pnpm 10+ ignores `pnpm.overrides` and tries to reinstall `node_modules`
   when running scripts. Locally `.toolchain\bin\pnpm(.cmd)` forwards to `npx -y pnpm@9.15.9`; put it
   first on `PATH` so Tauri's `beforeBuildCommand` uses it too.
   ```powershell
   cd frontend
   pnpm install --frozen-lockfile --ignore-scripts
   pnpm run tauri:build
   ```
   Output: `target\release\bundle\msi\*.msi` and `target\release\bundle\nsis\*-setup.exe`.
6. **GPU (Vulkan), same as upstream's Windows release.** Without it Whisper runs on the CPU only, which
   is far too slow for large models. `scripts/auto-detect-gpu.js` picks CPU when it sees an NVIDIA GPU
   without the CUDA toolkit, so force the feature. Vulkan SDK 1.4.309.0 (upstream's CI pin) installs
   without admin rights and without system changes:
   ```powershell
   .\VulkanSDK-1.4.309.0-Installer.exe --root "$PWD\.toolchain\vulkan-sdk\1.4.309.0" --accept-licenses --default-answer --confirm-command install copy_only=1
   ```
   Then, before step 5's build:
   ```powershell
   $env:VULKAN_SDK = "$PWD\.toolchain\vulkan-sdk\1.4.309.0"
   $env:PATH = "$env:VULKAN_SDK\Bin;$env:PATH"
   $env:TAURI_GPU_FEATURE = "vulkan"
   ```
   The app uses the system's `vulkan-1.dll` (installed with any current GPU driver).

   Measured 2026-11-23 on an RTX 4070 Laptop GPU (8 GB): Retranscribe with `medium-q5_0` handled 27.7 min of
   speech in 3 min 38 s. The CPU-only build, for comparison, had no transcript for a 37-minute meeting on
   `large-v3-q5_0` after more than 2 hours. Not measured yet: `large-v3` and `turbo` on the GPU. Parakeet is
   faster (about 1 minute) but its transcripts were clearly worse in the trial, so use Whisper.
7. **Installer for other machines (not tried yet).** A local build compiles whisper.cpp for the build
   machine's CPU (`GGML_NATIVE`), so its installer can crash on older processors. Before sharing an installer,
   build it portable the way upstream's Windows release does (`.github/workflows/build-windows.yml`, step
   "Configure portable Windows native build"). From the repo root, before step 5's build:
   ```powershell
   $env:CMAKE_PROJECT_INCLUDE = "$PWD\.github\force-portable-ggml.cmake".Replace('\', '/')
   $env:RUSTFLAGS = "-C target-cpu=x86-64-v2"
   ```
   Upstream also runs `.github/verify-portable-ggml.cjs` on the build folder before bundling to check the
   result. Share the installer as a GitHub Release of the fork.

Notes: Installers are
unsigned (SmartScreen warns). The app identifier is unchanged (`com.meetily.ai`), so it installs over
official Meetily and keeps its meetings, models and settings.

**After moving the repo folder:** two things stay tied to the old path. Rerun step 1's `rustup override set
1.99.1` in the new folder (`rustup override unset --nonexistent` drops the old entry), and rerun step 5's
`pnpm install`, because pnpm's links in `frontend\node_modules` are absolute. Then run `cargo clean`
(a full rebuild follows): build scripts such as tauri's keep absolute paths in their cached output, and the
next build fails with `failed to read plugin permissions ... app_hide.toml` under the old path.
In Git Bash, put `.toolchain/bin` on `PATH` as `/c/...`; a `C:/...` entry is split at the colon and the
global pnpm runs instead.

## Installing a local build

Run `target\release\bundle\nsis\*-setup.exe`. It installs for the current user into `%LOCALAPPDATA%\meetily`.

When an AI agent runs inside the Claude desktop app on Windows, its commands run in the app's MSIX container:
writes to AppData are redirected to `AppData\Local\Packages\Claude_*\LocalCache`. Start installers with
`explorer.exe <path to setup.exe>` so they install for real, and don't write to `%APPDATA%` from there.

## Testing notes (2026-11-25)

- The VAD unit tests load `onnxruntime.dll` from the test binary's folder. Copy
  `frontend\src-tauri\binaries\onnxruntime\onnxruntime.dll` into `target\debug\deps`, otherwise Windows
  picks the older copy in `System32`.
- The Parakeet test `cancelled_near_complete_artifact_is_resumed_on_retry` fails inside the Claude sandbox
  (it starts a local HTTP server). The fork does not change that code.

## Status and next steps

Verified on Windows 11:

| Feature | Status |
| --- | --- |
| Transcribe after recording, summary, notification | works in the installed app (2026-11-21) |
| Settings → Prompts | works in the installed app (2026-11-21) |
| GPU (Vulkan) build, Whisper threads | Retranscribe ran on the NVIDIA GPU (2026-11-23) |
| "You" / "Others" labels | work in real calls (2026-11-25) |
| "Still recording?" reminder, recording indicator | built and committed, not yet checked in the app |
| Stop when the call ends | built and committed, not yet checked with a real Teams call |
| Anything on macOS | never compiled or run |

Plan: first a trial on a couple of real meetings, then show it to colleagues. Mac distribution only if they
want it; don't start on it before the trial is done.

Open ideas, not started:

- Clicking the "summary ready" notification opens that meeting's summary. Windows only, via
  tauri-winrt-notification's `on_activated`; macOS is unaffected.
- A portable installer (build step 7) as a GitHub Release of the fork.
- Offer the feature commits upstream as a PR (first candidates: `ebbdacf` transcribe after recording,
  `4639bef` Prompts settings), without the fork's chore commit `d96ef2a`.

### Mac distribution (plan, not started)

Most colleagues use Macs. An unsigned Mac build hits Gatekeeper ("Open Anyway") and loses its microphone and
screen-recording permissions on every update, so a Mac build has to be signed and notarized.

- Build on GitHub Actions macOS runners (free for a public repo), starting from upstream's
  `.github/workflows/build-macos.yml`. Adapt it to run without upstream's private secrets
  (`TAURI_SIGNING_PRIVATE_KEY*`, `MEETILY_RSA_PUBLIC_KEY`, `SUPABASE_*`) and keep it `workflow_dispatch` only.
- Sign with a Developer ID Application certificate and notarize, using an Apple Developer Program membership.
  The workflow reads `APPLE_CERTIFICATE`, `APPLE_CERTIFICATE_PASSWORD`, `APPLE_ID`, `APPLE_PASSWORD`
  (app-specific password) and `APPLE_TEAM_ID`. The repo owner adds these as GitHub secrets; never paste them
  into a chat or commit them.
- Give the Mac build its own bundle identifier (not `com.meetily.ai`) so macOS permissions don't clash with
  official Meetily. This also gives it its own data folder, separate from official Meetily.
- Decide first whether to sign under a personal or a company Apple Developer account: its name shows as the
  developer.
- The fork's Rust and TypeScript changes have never been compiled on macOS; the first CI run is that test.
