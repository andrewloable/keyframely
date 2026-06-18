# Keyframely

**A Flash-style, browser-based timeline & keyframe animation studio.** Drag objects on a canvas, set keyframes, tween them with a full easing library, and export a frame-accurate MP4 — all in a single HTML file with no build step.

Built for creatives producing animated on-screen creatives (the spiritual successor to the old Macromedia Flash workflow), using nothing but HTML, Canvas, CSS, and the browser's native video encoder.

---

## Features

- **Canvas stage** with configurable size and background color.
- **Objects** — rectangles, circles, and images. Add images via the toolbar or drag-and-drop straight onto the stage.
- **Timeline** with per-object tracks, keyframes, and tween spans. Scrub the playhead, drag keyframes to retime them, and double-click a cell to toggle a keyframe.
- **Direct manipulation** — select an object to get transform handles: drag to move, pull the corners/edges to resize, and use the top handle to rotate (hold <kbd>Shift</kbd> to snap to 15°). Every edit writes a keyframe at the current frame.
- **Animatable properties** — position, scale (X/Y independently), rotation, and opacity.
- **31 tween types** — the full canonical easing set (Sine, Quad, Cubic, Quart, Quint, Expo, Circ, Back, Elastic, Bounce — each in *in* / *out* / *in-out* — plus Linear), with a live curve preview. Easing is per-keyframe and governs the tween that starts at it.
- **Playback** — play/pause, frame stepping, adjustable FPS and total frame count.
- **Frame-accurate MP4 export** via the browser's native WebCodecs H.264 encoder. The exporter walks the timeline frame by frame, so output is exact regardless of machine speed — no dropped or duplicated frames.
- **Standalone HTML export** — generates a self-contained looping player you can host anywhere.
- **Save / load projects** as portable JSON (images are embedded, so projects are fully self-contained).

No dependencies are bundled. The MP4 exporter loads a small muxer library from a CDN on demand; everything else runs from the single file.

---

## Quick start

No install, no build tooling.

```bash
git clone https://github.com/<your-username>/keyframely.git
cd keyframely
```

Then open `index.html` in a modern browser. That's it.

> **Tip:** MP4 export must run from a real browser tab (not inside a sandboxed preview/iframe), because it loads the muxer from a CDN and uses WebCodecs.

---

## Usage

1. Add a rectangle, circle, or image from the toolbar.
2. Click the object on the stage to select it, then drag / resize / rotate it.
3. Move the playhead to a later frame and reposition the object — this creates a new keyframe and tweens between them.
4. Pick a **tween type** in the Properties panel for the selected keyframe.
5. Press play to preview, then **Export MP4**.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| <kbd>Space</kbd> | Play / pause |
| <kbd>←</kbd> / <kbd>→</kbd> | Step one frame back / forward |
| <kbd>Delete</kbd> / <kbd>Backspace</kbd> | Delete the selected object |
| <kbd>Shift</kbd> + rotate | Snap rotation to 15° increments |

---

## Exporting

- **MP4** — frame-accurate H.264 via WebCodecs + [`mp4-muxer`](https://github.com/Vanilagy/mp4-muxer). Dimensions are rounded to even numbers as H.264 requires. Plays in every standard video player and platform.
- **HTML** — a single self-contained `.html` file that loops the animation on a canvas. Drop it on any static host or CDN.
- **Project (JSON)** — save and reload your work. Images are inlined as data URLs, so the file is portable.

---

## Browser support

| Feature | Requirement |
| --- | --- |
| Editor (timeline, canvas, tweening) | Any modern browser |
| MP4 export | A browser with **WebCodecs** — Chrome, Edge, Opera, or Safari 16.4+ (recent Firefox) |

If WebCodecs isn't available, the editor and HTML/JSON exports still work; only the MP4 button is affected.

---

## How it works

Everything is plain Canvas 2D plus vanilla JavaScript:

- Each object stores a list of keyframes; properties are linearly interpolated between them and shaped by the keyframe's easing function.
- The stage re-renders every frame from the interpolated state — there's no DOM/CSS animation, so it behaves identically on screen and on export.
- MP4 export reuses the exact same render path, feeding each frame to `VideoEncoder` with an explicit timestamp and applying backpressure so nothing is skipped.

---

## Roadmap

Aimed at making Keyframely a first-class tool for **HTML5 display-ad creatives**:

- [ ] IAB standard size presets (300×250, 728×90, 320×50, 160×600, 300×600, 970×250, …)
- [ ] Ad-network-ready HTML5 banner export: `ad.size` meta tag, `clickTag` / exit handling, loop limits (≤15s / 3 loops), and a file-size budget indicator (Google's ~150 KB cap)
- [ ] Backup static image export
- [ ] Per-property easing and a custom cubic-bézier curve editor
- [ ] Onion skinning, layer grouping, and basic drawing tools

---

## Contributing

Issues and pull requests are welcome. Since the project is a single self-contained file, the easiest way to develop is to open it directly in a browser and edit.

---

## License

[MIT](LICENSE) — replace with your preferred license.
