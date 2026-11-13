# Camera Wall

A dependency-free, single-file webcam wall for your browser.

## Use it

**Hosted:** <https://imaginary.github.io/camera-wall> — allow camera access when prompted.

### Run locally

Camera access requires a secure context, so serve the page over localhost:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Features

- Responsive 1–5 × 1–5 camera grid, defaulting to 2 × 2
- Per-view camera, resolution, and frame-rate selection
- Per-camera mute and volume controls
- Auto-hiding controls, enlarged view, and fullscreen
- Preserves each camera's native aspect ratio
- One `index.html`, no build step, no dependencies

## Controls

- Hover or tap a view to show its controls.
- Double-click a view to enlarge it; press Esc to restore.
- Press `F` to toggle fullscreen.
- Use the **Rows** / **Columns** dropdowns in the header to resize the grid.

## Notes

- Camera and microphone access require HTTPS or localhost.
- Many simultaneous streams may exceed the browser's or machine's limits.
- Selecting the same camera in two views may fail on some systems.

## License

MIT — see [LICENSE](LICENSE).
