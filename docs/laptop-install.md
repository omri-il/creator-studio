# Laptop install: how the laptop runs the app

Moved unchanged from CLAUDE.md (2026-12-05). The hard rules (never an installer during a copy, never write the laptop settings.json from a Claude desktop session) stay in CLAUDE.md.

## Laptop install (2026-09-23)

The Omnibook laptop runs the same installed build (`C:\Program Files\Creator Studio`,
startup shortcut on) so plugging the Osmo in there opens the import window too.
Built on the laptop itself: `py -3.10` + Inno Setup were installed with winget, and
Inno Setup went in **per-user**, so `ISCC.exe` is at
`%LOCALAPPDATA%\Programs\Inno Setup 6\`, not the `Program Files (x86)` path
`build.bat` looks for — call it directly. Defender did not flag this build.

- **Home-PC drives on the laptop** come from `laptop-setup\map-video-drive.ps1`
  (scheduled task `MapVideoDrive`, every 2 min, runs from the main checkout's
  `laptop-setup\`): home `E:` → **`E:`** (same letter, so `E:\…` paths resolve
  identically) and home `D:` → **`S:`** (laptop `D:` is taken; `S:` is Remote-HDD's
  own letter for home `D:`), and since 2026-10-24 home `F:` (the 1 TB HDD) → **`F:`**.
  Shares are Remote-HDD's `DriveE`/`DriveD`/`DriveF`, `netshare` creds stored via `cmdkey`.

- **A laptop import is only as fast as the laptop's internet upload** when the
  laptop is away from home. Measured 2026-09-23 (~0.8 MB/s, a 12.6 GB clip ≈ 4 h):
  the camera was 99.8% idle (2.5 ms reads), the home PC's `D:` 99.6% idle
  (0.8 ms writes), and each SMB write to `S:` took 2.4 s. The laptop was on
  another network (`10.0.0.x`, a different ISP than home's `192.168.1.x`), so
  Tailscale's "direct" path still crossed the internet. SMB signing/encryption are
  off, so nothing to gain there. To import big clips fast: plug the camera into
  the **home PC**, or be on the home network.
  **Transcription has the same trap in reverse:** `vps` transcription runs ffmpeg
  on the machine that started it, so a laptop away from home first pulls the
  *whole video* back from `S:` (~0.4 MB/s — 2.9 GB ≈ 2 h) just to make a small MP3.
  Run it on the home PC instead (its app, `POST /api/osmo/transcribe` with the
  `D:\…` path — takes minutes). Done that way for `0063` on 2026-09-23. Measure before blaming the camera:
  `PhysicalDisk(F:)\% Idle Time` vs `SMB Client Shares(...drived)\Avg. sec/Write`.
- **Installing on the home PC over SSH** (how it was done 2026-09-23): `scp` the
  installer over, then run it with `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /LOG=…`.
  A reinstall keeps the earlier task choices, so the startup shortcut stays. The
  silent install does **not** relaunch the app (`skipifsilent`), and starting the
  exe from the SSH shell would put it in invisible session 0. Relaunch through a
  one-off scheduled task with `-LogonType Interactive` for
  **`$env:COMPUTERNAME\omrii`**, then delete the task. ⚠️ Over SSH,
  `$env:USERDOMAIN` is `WORKGROUP`, and a task registered for that account
  silently never runs. Verify with `GET /api/osmo/active` (only new builds have it).
- **Works there:** detection, copy, merge, and **`vps` transcription** — since
  2026-09-29 from the laptop's own davinci-automation checkout (before: the home
  PC's retired `E:\` copies over SMB), under the laptop's `py -3.10`. ⚠️ That
  interpreter needs **`requests`** (`py -3.10 -m pip install
  requests`): without it every transcription fails with `ModuleNotFoundError`
  after three retries. It was missing until 2026-09-23 17:53, so the earlier
  "verified" note did not cover a real run. Installed and re-run then. `local`
  there has no NVIDIA GPU, so it runs on the CPU (hours for a long clip) — use `vps`.
  **Home-PC only:** the DaVinci tiles' Resolve work.
