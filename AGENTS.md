# AGENTS.md

## Cursor Cloud specific instructions

`yt-dlp` is a Python (>=3.10) command-line audio/video downloader. There is no GUI
and no long-running server — it is a CLI invoked per-command. Project management
normally uses `hatch`/`uv`, but in this environment dependencies are installed into
a local virtualenv at `.venv` (created by the startup update script).

### Environment notes
- The update script creates/refreshes `.venv` and installs `yt-dlp` as an editable
  install plus the `dev` dependency group (ruff, autopep8, pytest, pre-commit).
- `ffmpeg`/`ffprobe` are available system-wide and are auto-detected for
  postprocessing/merging.
- No JavaScript runtime (deno) is installed. YouTube extraction now requires a JS
  runtime for full format support and will print a warning without one; YouTube may
  also be IP-blocked from this environment ("Video unavailable"). Prefer a generic
  direct-media URL when you need to demonstrate a real download end-to-end.

### Activating the environment
Activate the venv so the `yt-dlp`, `pytest`, `ruff`, and `autopep8` console scripts
are on `PATH`:
```
source .venv/bin/activate
```
Alternatively call binaries directly, e.g. `.venv/bin/yt-dlp` or
`.venv/bin/python -m yt_dlp`.

### Run
- `yt-dlp <URL>` (or `python -m yt_dlp <URL>`) — see `README.md` for full usage.

### Lint (see `CONTRIBUTING.md` "DEVELOPER INSTRUCTIONS")
- `ruff check .`
- `autopep8 --diff .`

### Test
- `python -m devscripts.run_tests <test>` is the canonical runner, but note it shells
  out to the bare `pytest` command — so the venv MUST be activated (or `.venv/bin` on
  `PATH`), otherwise it silently falls back to `unittest` and fails. Running
  `python -m pytest ...` directly also works.
- Offline/core suite: `python -m devscripts.run_tests core` (or `make offlinetest`).
- Download tests (network, often flaky/blocked here): `python -m devscripts.run_tests download`.
- A single extractor test: `python -m devscripts.run_tests <ExtractorName>`.
