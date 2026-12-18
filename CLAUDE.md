# Creator Studio (`creator-studio`)

Windowed desktop hub for Omri's creator workflow, on the **home PC**. The rebuilt,
screen-first successor to the old tray-only "Studio Flow" (renamed in-app to
**Creator Studio**, v2.0.0). Its star feature is **DJI Osmo Pocket auto-import**.

> Renamed 2026-07-02 from "Studio Flow" (app, folder, repo and remote are all `creator-studio` now; settings still live in `%LOCALAPPDATA%\StudioFlow`). Details: `docs/HISTORY.md`.

## What it does
- **Osmo import (the reason it exists):** plug in the camera → **the import starts
  by itself** ("Plug in and it imports" below) and the window opens on its progress;
  with that switched off, review the auto-detected **sessions** → Start. It copies the
  full-quality `.MP4`s (skips the `.LRF` proxy + `.SRT` sidecar) to a dated folder,
  **losslessly merges** clips the camera auto-split into one recording, and
  optionally **transcribes Hebrew**. Never re-copies an already-imported clip.
- **Silent mic lock:** keeps the mic pinned at a target % in the background. Status shows on the home screen.
- **VSL publishing:** after Resolve renders a sales video, one action puts it on
  **Wistia** and points an Event-Engine event's sign-up page at it. Same pipeline from
  the CLI (`publish_vsl.py`) and from the app's 🎯 tile.
- **Tiles for the rest:** launch DaVinci Resolve + its Control Center dashboard,
  Tailscale E: drive mapping, and audio normalization, which **hands off to
  video-prep** (see below).

## Read before you touch

- Laptop install, installer, SMB drive letters, laptop-vs-home-PC speed: `docs/laptop-install.md`.
- DJI Mic backup (`laptop-setup\mic-backup.ps1`, task `DJIMicBackup`, laptop only, never deletes, never touches the mic's files): `docs/mic-backup.md`.
- How to run a VSL publish (CLI and tile): `docs/vsl-publishing.md`.
- Past stories, incidents and the long "why" texts: `docs/HISTORY.md` (section "Moved from CLAUDE.md 2026-12-18" holds the full original text of the sections shortened below).
- Tests: `py -3.10 -m pytest tests/ -q` (84 passed on 2026-12-05; if the default temp folder gives `PermissionError` on Windows, add `--basetemp=<a folder you own>`).

## Audio normalization lives in video-prep, not here

The 🔊 tile's `פתח נרמול אודיו` button calls `POST /api/audio/open` →
`davinci.open_video_prep()`, which starts video-prep if it is down and returns
`http://127.0.0.1:5005/#normalize` for the browser to open.
- `audio_tools.py`, `/api/audio/analyze` and `/api/audio/normalize` were deleted. Never add a second
  normalizer here: one implementation, in video-prep (`video-prep/loudness.py`).
- Tile can't open video-prep → check `~/Projects/video-prep/serve.bat` exists (`davinci.HAS_VIDEOPREP`).
  video-prep autostarts on logon.

## Architecture
A native window (**pywebview + WebView2**) whose UI is an HTML/CSS/JS app served by
an **embedded Flask** backend on `127.0.0.1:5015`. Background threads run silently:
the mic lock and the Osmo camera-watcher. **Closing the window hides it to a small
tray icon** (background threads keep running); quit from the tray. Heavy work runs as
jobs the UI polls (the `jobs.py` pattern from video-prep).

## Files
| File | Role |
|---|---|
| `tracker.py` | Entry point: Flask thread + `MicMonitor` + camera watcher + tray + pywebview window. |
| `server.py` | Flask app: serves `web/` and the JSON API. |
| `settings_store.py` | Shared paths (incl. `DAVINCI_AUTOMATION_DIR`), `settings.json` (in `%LOCALAPPDATA%\StudioFlow`), ffmpeg resolution, app constants. |
| `mediatools.py` | `probe` (+ `creation_time`), recursive `find_videos`, lossless `join` (concat demuxer + `-c copy`) + progress. Ported from video-prep `fftools.py`. |
| `osmo_import.py` | Camera detect, DCIM scan (skip `.LRF`/`.SRT`), **session grouping**, idempotent copy, import orchestration (copy → merge → transcribe). |
| `mic.py` | `get/set_mic_volume`, headless `MicMonitor` (silent lock loop). |
| `davinci.py` | Resolve launch, project create, dashboard/bot/watch launchers, Tailscale drive map. New projects land in the shared `Resolve Shared Library` (`new_project.py`'s own default). |
| `jobs.py` | In-memory job registry + progress (UI polls `GET /api/job/<id>`). Jobs carry a `kind`; `run(..., exclusive=…)` raises `JobBusy` instead of starting a second one. |
| `web/` | `index.html`, `app.css`, `app.js`: RTL "control-room" UI (Rubik/Heebo, amber+teal on near-black). |
| `wistia.py` | Wistia Upload API client. **Streams** the file with a real `Content-Length` (`_MultipartBody`). `media_url()` is the canonical link (matches Event-Engine's `vsl.py` regex). |
| `eventengine.py` | Client for Event-Engine's token-guarded `/api/media/*`. Errors say what to fix, never raw HTTP codes. |
| `vsl_publish.py` | The pipeline both surfaces share: config, `latest_video`, the size warning, `publish()`. |
| `publish_vsl.py` | The CLI. `--latest`, `--pick`, `--event`, `--dry-run`; copies the link to the clipboard. |
| `tests/test_osmo.py` | Grouping/timeline/manifest logic, `plan_dest`, `.part` copies, per-clip manifest. |
| `tests/test_osmo_lock.py` | One-import-at-a-time rule, through the real Flask routes. |
| `tests/test_transcribe.py` | Scripts from the davinci-automation checkout; backend → `--engine`; error tail; timeout ends the whole chain. |
| `tests/test_wistia.py` · `test_publish_vsl.py` · `test_vsl_routes.py` | The VSL pipeline, network stubbed. |
| `tests/test_auto_import.py` | Plug-in auto import. |

## How session grouping works (the "smart merge")
DJI splits one long recording into ~4 GB chunks that are **contiguous in time**;
separate takes leave a real gap. `osmo_import`:
1. gives every clip a `start`/`end`: embedded `creation_time` if all clips have it,
   else filesystem `mtime` − duration (`assign_timeline`);
2. groups consecutive clips when the gap is ≤ `SESSION_MAX_GAP` (5 s) **and** video
   params (w×h, fps, codec) match (`group_sessions`). Threshold is tunable.

**Idempotency:** an `imported.json` manifest in the backup root, keyed by
`filename|size`; already-imported clips are greyed and never re-copied.

## One import at a time, and copies that can't lie
Since the 2026-09-23 double import (story in `docs/HISTORY.md`). Three load-bearing rules:
- **One Osmo import per app.** `POST /api/osmo/import` answers **409** + `busy: true` +
  the running job while one runs; `POST /api/osmo/transcribe` is refused during an
  import or another transcribe. A running transcribe does not block an import.
  `GET /api/osmo/active` returns the running import; the import view shows its progress
  with **no Start button**. Check-and-register is under one lock in `jobs.py`.
  ⚠️ Per process only: two machines importing into the same share (home PC `D:` =
  laptop `S:`) are not locked; the two rules below protect that case.
- **The manifest is written after every clip** (`record_imported`), re-read and merged
  before each write, saved via temp file + `os.replace` (half-written JSON reads as `{}` = re-import all).
- **Copies go to `<name>.part` and are renamed on success.** A file under its final name
  is always complete: `plan_dest` reuses a same-sized one, sends a different-sized one's
  clip to `<stem>_<size><ext>` (never overwrites), restarts a stale `.part`. A failed copy deletes its `.part`.
  ⚠️ Old dated folders (builds before 2026-09-23) can hold **truncated files under the
  real name** (e.g. `2026-09-22` 0-byte `…0064_D.MP4`). Clean up by hand after comparing sizes with the card.

## Plug in and it imports
`tracker._camera_watcher` calls `server.start_auto_import()` when a **DJI** camera appears
(any other card keeps review-then-Start): same `run_import`, defaults from
`osmo_import.auto_options` (merge, transcribe with the saved engine, keep originals),
same one-import lock. Tray notification at start and end; the window attaches to the
running job. On the home PC davinci-automation's **Workshop watch** then pairs the take
with the OBS recording within ten minutes.
- **The switch** "ייבוא אוטומטי כשמחברים את ה-Osmo" (`osmo_auto_import`, default on; `POST /api/osmo/config {"auto_import"}`).
- 🚨 **Never into a backup folder whose drive is missing or IS the camera**
  (`backup_root_usable`). Then it only notifies and opens the window.
- ⚠️ **An installer run while the camera is plugged in can kill a copy** that started by
  itself: check `/api/osmo/active` first.

## Transcription (one truth per topic)
- Lossless merge = the same concat-demuxer `-c copy` as `video-prep/fftools.py`, carried
  in `mediatools.join` so the `.exe` is self-contained.
- Transcription **shells out** to davinci-automation's ONE entry point:
  `scripts\transcription\transcribe_auto.py <mp4> --output <dest>\<stem>.srt --engine vps|local`.
  **Never call `transcribe_via_vps.py` / `transcribe-hebrew.py` from here.**
  `transcribe_backend` setting (default **`vps`**):
  - `vps` → VPS **whisper-agent** only: a 32 kbps MP3 to Tailscale `100.94.153.60:8080` (OpenAI Whisper, uses credits).
  - `local` → ivrit-ai on this PC's GPU, then CPU if the GPU fails (hours on a long file).
  Only the `.srt` is written. Routing: `osmo_import.transcribe_cmd` / `_run_transcribe`;
  picked in the import screen and via `POST /api/osmo/config`. `--engine auto` is not offered.
- Resilient: the transcribe phase retries with backoff (`transcribe_one`); the done screen's
  **🎙️ תמלל (N)** button re-transcribes missing outputs (`POST /api/osmo/transcribe` → `osmo_import.transcribe_files`).
- Backend internals (CUDA DLLs, VPS chunking, local crash `0xC0000409`): `docs/transcription-notes.md`.

## davinci-automation's scripts come from its checkout
`settings_store.DAVINCI_AUTOMATION_DIR` = `~\Projects\davinci-automation` (same path on
home PC and laptop). Transcription and the DaVinci tile (`davinci.NEW_PROJECT_SCRIPT` /
`IMPORT_PROXY_SCRIPT`, which also decide whether the tile shows) take scripts from there.
- **Never `E:\DaVinci Automation\scripts\`**: retired 2026-09-06, stale copies only.
- **A machine runs whatever its davinci-automation checkout has** ("עדכון הדשבורד" or
  `git pull --ff-only` there). No rebuild here for a change to those scripts.
- **The installed app runs the code it was BUILT from** (`C:\Program Files\Creator Studio\CreatorStudio.exe`;
  PyInstaller compiles path constants in). A change here reaches a machine only through
  rebuild + reinstall; `git pull` changes nothing that runs. `dist\CreatorStudio` is stale until the next build.
- **The time limit must end the whole chain** (app → `transcribe_auto.py` → engine → ffmpeg):
  `subprocess.run(timeout=…)` kills only the first; `_kill_tree` runs `taskkill /F /T`.
  Output is one UTF-8 pipe (`PYTHONIOENCODING`, `PYTHONUNBUFFERED`, stderr folded in);
  `_error_tail` drops the generic "every transcription engine failed" line.
- ⚠️ **`local` cannot run from an SSH session on the home PC**: `C:\Users\omrii\.cache\huggingface`
  is a junction to `E:\cache\huggingface` and SSH refuses junctions (`OSError: [Errno 22]`).
  The desktop app is fine. For an SSH test set `HF_HOME=E:\cache\huggingface`.

## Run / build
- **Dev:** `run.bat` → opens the window (`py -3.10 tracker.py`). Server: `localhost:5015`.
- **Tests:** `py -3.10 -m pytest tests/ -q`.
- **Build installer:** `build.bat` → PyInstaller (`mic_tracker.spec`, **UPX off**: it
  corrupts the WebView2/.NET DLLs) → Inno Setup (`installer.iss`) →
  `dist\installer\CreatorStudio-Setup-2.0.0.exe` (GUID `7C1E9A44-…`; kills the old
  `StudioFlow.exe` and removes its startup shortcut). `build.bat` ends with `pause`:
  run the two steps directly when scripting headless.
- ⚠️ **Defender flags every fresh build** as `Trojan:Win32/Bearfoos.A!ml` (false positive) and
  quarantines it mid-install ("CreateProcess failed; code 225"). Fix per rebuilt exe:
  Windows Security → Protection history → the Bearfoos entry → Actions → Allow.

## Config / defaults
- Osmo backup root default: `D:\DJI Pocket Archive` (`osmo_import.DEFAULT_BACKUP_ROOT`,
  dated subfolder per import; persisted as `osmo_backup_root`). ⚠️ Home-PC path: on the
  laptop `D:` is an empty card-reader slot, so override it there.
- Default import actions all ON: merge sessions, transcribe Hebrew, keep originals.
- Transcription engine defaults to the VPS whisper-agent (`transcribe_backend` = `vps`; Omri's preference).
- Mic: first-run default **unlocked**. When locked, target defaults to 90% (`mic_locked`/`mic_lock_target`).
- Requires the **DJI in USB mass-storage (drive-letter) mode**, not MTP. Detection
  excludes REMOTE drives so the Tailscale `E:` mapping is never taken for a camera.

## Laptop install
The Omnibook runs the same installed build (`C:\Program Files\Creator Studio`). How-to: `docs/laptop-install.md`.
- **`osmo_backup_root` on the laptop** = `S:\DJI Pocket Archive` in `%LOCALAPPDATA%\StudioFlow\settings.json`.
  Never leave it on the `D:\…` default there.
- 🚨 **Never write or read that file straight from a Claude desktop session**: files a session
  creates under `%LOCALAPPDATA%` / `%APPDATA%` land in Claude's hidden MSIX copy
  (`%LOCALAPPDATA%\Packages\Claude_pzs8sxrjxfjjc\LocalCache\…`) and the app never sees them.
  Use the app's import screen or a one-off scheduled task (smoothzoom CLAUDE.md → Install / update).
  `run.bat` from a session has the same problem.
- 🚨 **Never run an installer while an import is copying**: it kills `CreatorStudio.exe` mid-file.
  Check `GET http://127.0.0.1:5015/api/osmo/active` on that machine (non-null = busy);
  on the home PC `Get-SmbOpenFile` lists archive files the laptop has open. The silent
  install does not reopen the app; start it afterwards.
- ⚠️ **Never judge "is it copying?" by file size, modified time or CPU**: an open file shows
  old values in every listing, and the copy loop is I/O-bound (~0% CPU).

## DJI Mic backup
A plain script + scheduled task in `laptop-setup\`, **not part of the app** (no rebuild/reinstall). Details: `docs/mic-backup.md`.

## VSL publishing (Wistia -> Event-Engine)
How to run it and why Wistia, not YouTube: `docs/vsl-publishing.md`.
- **Config:** copy `.env.example` → `.env`. Secrets live there and ONLY there: `WISTIA_API_TOKEN`,
  `EVENT_ENGINE_TOKEN` (must equal `MEDIA_API_TOKEN` in that instance's `.env`).
  Preferences in `settings.json` (readable, gitignored): `wistia_project_id`, `wistia_subdomain`,
  `event_engine_url`, `vsl_exports_dir`. The panel shows whether each token is present, never its value.
- 🚨 **The upload is streamed, never buffered** (`wistia._MultipartBody`, 1 MiB chunks, own
  `Content-Length`). `requests.post(files=…)` with a 10 GB master takes the machine down.
- **A failed event update is a PARTIAL success:** `publish()` returns `event_error` with the
  link, never raises (else a re-upload). Both surfaces say "paste it in by hand".
- **No compression, on purpose:** a big file is warned about, then uploaded. Compression lives in video-prep.
- **Stdlib only** (`urllib`, no `requests`/`python-dotenv`): a new dependency means touching
  `mic_tracker.spec` and re-testing the build.
- ⚠️ Leftover Wistia asset **`ppryk9q0ie`** "[TEST] Creator Studio pipeline check, safe to delete". Delete it whenever.
