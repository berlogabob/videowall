# Agent notes

Start here in a new session: `README.md` (what and why), `docs/ROADMAP.md` (state and next step), `docs/pi-setup.md` (the Pis).

Docs are part of every change. A commit that changes behaviour, commands, hardware facts or setup updates the matching doc in the same commit:
- `README.md`: summary, links;
- `docs/ROADMAP.md`: what's next (mark progress, remove done items, add new ones);
- `docs/pi-setup.md`: flashing and `scripts/pi-setup.sh`.

Rules from the owner:
- Python through `uv` only (`uv run`, `uv add`); never system pip. No Docker. No systemd until the MVP is stable: everything starts by hand with `uv run`. The server must also run on Windows.
- Docs in English.
- Keep it minimal: the server prepares everything (FFmpeg only, no Pillow), Pis only download and play (mpv).
- Two modes only: Mosaic (one file per screen) and Videowall (one picture split across all). "Same media" is not a separate mode.
- Rows and cols live only on the server; a Pi knows only its grid code: letter = column, number = row, A1 top-left (E5 is bottom-right of a 5×5), hostname `wall-a1`.

Gotchas the code doesn't show:
- Supabase is the free plan only; exceeding 5.5 GB egress restricts the org and pauses the project, and the owner cannot buy Pro. Keep polling slow (`POLL_S`/`BEAT_S` in `server/app.py`) and small (`server/db.py` `fetch` asks only for the newest `audit_log` id and reads the wall tables when it moved: a table the wall reads must be audited in openlabtwin), write only on change, state requests and megabytes per day for any new loop. The budget is data sent, under 30 MB a day for all loops (this server: about 12 MB). See openlabtwin decisions 0051 and 0065.
- openlabtwin (github.com/berlogabob/openlabtwin) is the one entry point: its office app will control the wall through Supabase tables `wall_state` / `wall_status` that this server polls. The office can't call this server directly (HTTPS page, plain-http LAN server).
- Lab access: the Mac reaches the lab over Tailscale; the node `techlab-01` (`ssh -i ~/.ssh/techlab TechLAB@techlab-01`) is the jump host and resolves `wall-a1.local`.
- `scripts/pi-setup.sh` has run on `wall-a1`; each new Pi first needs the one-time passwordless-sudo step in `docs/pi-setup.md`.
- The Mac's `/usr/bin/env bash` is bash 3.2: no `wait -n`, no empty arrays under `set -u` in scripts that run on the Mac.

Project record rules (openlabtwin is the record location):
- A commit that makes, changes or reverses a decision adds a decision record in openlabtwin `docs/decisions` (a reversal adds a new record and marks the old one superseded) and carries the trailer `Decision: NNNN short title`.
- Each working day gets a `docs/LOG.md` entry in openlabtwin (newest first).
