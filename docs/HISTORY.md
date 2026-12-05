# History

## Moved from CLAUDE.md (2026-12-05)

> Renamed 2026-07-02 from "Studio Flow": app, folder, GitHub repo, and git remote
> are all **`creator-studio`** now. Pre-rebuild tray build recoverable at git tag
> `studioflow-tray-final`. (If the local folder is somehow still
> `mic-volume-tracker`, a Windows lock blocked the rename — reboot and
> `mv mic-volume-tracker creator-studio`.)

**What happened:** on the laptop, an import started via `POST /api/osmo/import`
was still copying ~85 min later when the camera-detect window started a second
one. Both copied the same clips into the same `S:\DJI Pocket Archive\<date>`:
the manifest was only saved after *all* copies, so the second job saw every clip
as new, and it re-opened same-sized finished files with `"wb"`, truncating them.

- **Verified 2026-09-29 on the home PC** (the new code, a 20 s cut of a real Osmo
  clip, the checkout at `cf7d728`): `vps` 22 s and `local` 12 s (GPU), each a Hebrew
  `.srt` and nothing else; a missing file → `ERROR: file not found: …` as the error.

- ✅ **Verified against a real Osmo Pocket 4 card (2026-07-03):** filenames
  (`DJI_<ts>_NNNN_D.MP4`) group into sessions correctly and the lossless merge is
  exact. `SESSION_MAX_GAP` (5 s) left as-is — no adjustment needed.
- ✅ **Verified against real Wistia (2026-08-20).** A real 6s clip uploaded
  through `wistia.upload` (18 progress callbacks over the streamed body),
  processed to `ready` in seconds, and its `media_url` parsed cleanly through
  Event-Engine's own `vsl.py` — then a real `/register/<slug>` page rendered the
  player at 16:9 with a live browsing context, and the embed URL serves 200
  publicly. **API access is NOT gated on this account** (the open question when
  this was built): `GET /v1/account.json` and `/v1/projects.json` both answer.
  - Account is **`omri-iram.wistia.com`**, so `wistia_subdomain` = `omri-iram`
    if the prettier `…/medias/<id>` link is ever wanted. Left unset by default:
    `fast.wistia.net` needs no subdomain to be right, and both parse.
  - Existing projects: `Hello's first folder`, `Sample live event`,
    `AI Challange` (10899727) — set `wistia_project_id` to file uploads there.
