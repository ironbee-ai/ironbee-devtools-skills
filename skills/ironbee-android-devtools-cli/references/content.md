# Content Domain

Screenshots, screen recordings, screenshot comparison and recording contact sheets for the connected emulator. Screenshots are heavy (capture + encode + upload) — prefer `a11y take-ui-snapshot` for reading UI state; use these for visual-only verification. Object params (`--crop-to`) are single JSON-valued flags — do NOT split them.

## content take-screenshot

Capture a screenshot of the emulator screen. Saved to disk as `<name>-<timestamp>.<ext>`; the path is returned. Use for visual verification (layout, rendering, visible state) — NOT for reading UI structure. Set `--include-base64` only when the file cannot be read from the returned path (remote/container).

To look at a screenshot yourself, pass `--scale` (e.g. `0.4`): far fewer tokens to read. `--crop-to` (a ref or a selector) keeps only that element. `--normalize-status-bar` shows a fixed status bar (demo mode) for that capture and restores it after, so two captures of the same screen compare equal in `content compare-screenshots`.

```bash
ironbee-android-devtools-cli content take-screenshot --name home --format webp

# A small image to read back into context
ironbee-android-devtools-cli --json content take-screenshot --scale 0.4

# Only one element
ironbee-android-devtools-cli --json content take-screenshot --crop-to '{"resourceId":"com.example.app:id/cart_badge"}'

# A baseline meant for later comparison: lossless, fixed status bar
ironbee-android-devtools-cli --json content take-screenshot --name baseline --format png --normalize-status-bar

# Lossless PNG, also return base64 (e.g. running in a container)
ironbee-android-devtools-cli content take-screenshot --format png --include-base64
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--output-path` | string | No | OS temp dir | Directory to write the image into. |
| `--name` | string | No | `screenshot` | Base file name (without extension); a timestamp is appended. |
| `--include-base64` | boolean | No | `false` | Also return base64-encoded image data. Switch only. |
| `--format` | enum | No | `webp` | `webp` (~4x smaller, viewable), `png` (lossless), `avif` (~8x smaller, not always viewable). |
| `--quality` | number | No | `80` | Lossy quality 1–100 for webp/avif (ignored for png). Lower = smaller. |
| `--scale` | number | No | — | Scale the image down by this factor (0.1–1); ~0.4 for an image you will read. |
| `--crop-to` | object | No | — | JSON: keep only this element — `{"ref":"e5"}` or a selector `{"resourceId":"…"}` / `{"text":"…"}` / `{"contentDesc":"…"}`. Fails when the ref is not on the current screen or no visible element matches. |
| `--normalize-status-bar` | boolean | No | — | Show a fixed status bar (demo mode) for this capture; restored after. Switch only. |

Output: `filePath`, `cropped` (the cropped area in screen pixels, with `--crop-to`), `image` (only with `--include-base64`).

## content compare-screenshots

Compare a baseline screenshot with the screen now (or with a second file), pixel by pixel. Returns how much changed (`changedRatio`, 0–1), boxes around the changed areas (pixels of the baseline), and the path of a diff image: changed pixels in red over a dimmed copy of the current image.

A pixel counts as changed when its color moved by more than `--threshold` of the largest possible difference, so faint anti-aliasing noise does not count. A current image of another width is scaled to the baseline's width first. For a baseline you intend to compare again, take it with `content take-screenshot --normalize-status-bar --format png`, and capture the current image the same way (pass it as `--current`), so the clock and battery do not show up as changes. Without `--current` the tool captures the screen itself, with the live status bar.

```bash
# Baseline vs the screen now
ironbee-android-devtools-cli --json content compare-screenshots --baseline ./artifacts/baseline.png

# Both sides normalized, stricter tolerance, diff written next to them
ironbee-android-devtools-cli --json content take-screenshot --name after --format png --normalize-status-bar --output-path ./artifacts
ironbee-android-devtools-cli --json content compare-screenshots --baseline ./artifacts/baseline.png --current <filePath-from-above> --threshold 0.05 --output-path ./artifacts --name checkout-diff
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--baseline` | string | Yes | — | Path of the baseline image. |
| `--current` | string | No | a capture of the screen now | Path of the image to compare. |
| `--threshold` | number | No | `0.1` | Per-pixel color tolerance, 0–1. |
| `--output-path` | string | No | OS temp dir | Directory to write the diff image (and the live capture) into. |
| `--name` | string | No | `screenshot-diff` | Base file name of the diff image (without extension); a timestamp is appended. |

Output: `identical`, `changedRatio`, `changedPixels`, `regions[]` (`{left, top, width, height}` in baseline pixels, largest first), `width`, `height`, `diffPath`, `currentPath` (the live capture, when no `--current` was given), `scaled` (the current image was scaled to the baseline's width), `heightMismatch` (the heights differed; only the rows both have were compared — `identical` is then false).

## content start-recording

Start recording the emulator screen (`adb shell screenrecord`, H.264 MP4). Returns a `startTimestamp` (wall clock) so the video can be synced with other events. Stop with `content stop-recording` to pull the file. Only one recording per session: a second start keeps the running recording and answers `alreadyRecording: true` with the original `startTimestamp`.

`--show-touches` draws every touch on the screen, so taps and swipes show in the video (restored at the stop). On Android 13 and older one `screenrecord` stops after 3 minutes; a longer recording is made of parts, joined at the stop when `ffmpeg` is installed (else the parts are returned as separate files).

```bash
ironbee-android-devtools-cli content start-recording --bit-rate-mbps 8 --size 720x1600
ironbee-android-devtools-cli content start-recording --show-touches
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--bit-rate-mbps` | number | No | `8` | Video bit rate in Mbps (1–100; lower = smaller file). |
| `--size` | string | No | native | Downscale resolution as `WIDTHxHEIGHT`, e.g. `720x1600`. |
| `--time-limit-sec` | number | No | `0` | Max recording seconds; `0` = no limit (record until stopped). |
| `--show-touches` | boolean | No | — | Draw every touch on screen while recording. Switch only. |

Output: `recording`, `startTimestamp`, `alreadyRecording` (a recording was already running).

## content stop-recording

Stop the active recording, pull the mp4 off the device to disk as `<name>-<timestamp>.mp4`, and return its path (plus the original `startTimestamp` and `durationMs`). The video is registered as an artifact for the collector pipeline. A recording that cannot be copied to the host stays on the device, and the error says where it is.

```bash
ironbee-android-devtools-cli --json content stop-recording --name checkout-flow
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--output-path` | string | No | OS temp dir | Directory to write the mp4 into. |
| `--name` | string | No | `recording` | Base file name (without extension); a timestamp is appended. |

Output: `filePath`, `startTimestamp`, `durationMs`, `parts` (later parts of a long recording that could not be joined because `ffmpeg` is missing; `filePath` is then the first part).

## content make-contact-sheet

One PNG of a recording: the frames where the screen changed, in a grid, each labelled with its time — the whole run at a glance, at the token cost of one image, without playing the video. Without `--video-path` it uses the recording `content stop-recording` returned last in this session. `--max-frames` caps the tiles; when more frames changed than that, the biggest changes win (in time order). Needs a Mac (AVFoundation) or `ffmpeg` on the machine running the daemon.

```bash
# The session's last recording
ironbee-android-devtools-cli --json content make-contact-sheet

# A given video, 16 tiles, 4 per row
ironbee-android-devtools-cli --json content make-contact-sheet --video-path ./artifacts/checkout-flow.mp4 --max-frames 16 --columns 4 --output-path ./artifacts
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--video-path` | string | No | this session's last stopped recording | The recording. Fails when the session has none and no path is given. |
| `--max-frames` | number | No | `12` | Most tiles (2–36). |
| `--columns` | number | No | `4` | Tiles per row (1–8). |
| `--output-path` | string | No | OS temp dir | Directory for the sheet. |

Output: `filePath`, `frames[]` (`t` — seconds into the video, `change` — share of pixels changed), `duration` (seconds).
