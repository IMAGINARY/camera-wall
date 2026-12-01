# AGENTS.md

## Project shape

- Single-file static app: all HTML/CSS/JS lives in `index.html`. No build step, dependencies, tests, linter, or CI. Keep it that way unless explicitly asked.
- Serve from the repo root with `python3 -m http.server 8000` and open <http://localhost:8000>. Camera/microphone access requires localhost or HTTPS.
- There are no automated tests. Verify UI changes in Chrome. If camera access is unavailable, inject a `navigator.mediaDevices` stub before load that returns canvas `captureStream()` video (and optionally Web Audio audio).

## Invariants

- Tiles are dynamic: 1–5 rows × 1–5 columns. `applyGridSize()` sets `--grid-rows` / `--grid-cols` and creates or removes tiles; don't assume four.
- When creating a tile, populate its camera menu from the current devices (`fillSelect(tile, buildLabelMap(devices))`); otherwise new views have an empty camera dropdown.
- When removing a tile, stop its stream and clear `controlsTimer` (see `applyGridSize`). Restore enlarged mode before resizing the grid.
- Streams start video-only. Audio is acquired lazily on unmute, preferring the microphone with the same `groupId` as the camera, then the default mic. Never request audio in the initial camera call; a denied mic would block video. Audio defaults muted.
- Resolution and frame rate use `ideal` constraints. `object-fit: contain` preserves the camera's aspect ratio; don't switch it to `cover`.
- Per-camera controls auto-hide via the `.controls-visible` class. The settings popover is a generic container; add future controls as `.settings-section`s.
- Enlarged mode fills the window: the header is hidden and the grid padding/gap plus the tile border/radius drop to zero. Per-camera controls remain the way out, so keep them working while enlarged.
- Auto-hide must not be pinned by leftover focus: dropdowns blur after `change` and the expand toggle blurs after switching. Only an open settings popover deliberately keeps the per-camera controls visible.
- Keep the page self-contained: no external CSS/JS/fonts/images; the favicon is a data URI.

## Conventions

- Commits use Conventional Commits with an imperative subject of 72 characters or fewer.
