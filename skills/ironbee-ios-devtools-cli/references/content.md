# Content Domain

Screenshots, screen recordings, screenshot comparison and contact sheets of the connected simulator. Screenshots are heavy (capture + encode + upload): prefer `a11y take-ui-snapshot` for reading UI state and text, and use these for visual-only verification.

Images are in **pixels**; snapshot bounds and taps are in **points**. `pointScale` (2 or 3 on current iPhones) is pixels per point: divide a pixel position by it before using it as a coordinate. Files are written as `<name>-<timestamp>.<ext>` into the output directory (default: the OS temp directory).

## content take-screenshot

Capture the simulator's screen, save it to disk and return the path. An app drawn in landscape comes out upright (wider than tall), with pixels laid out as the app's points are. Set `--include-base64` only when the file cannot be read from the returned path (remote/container).

- `--scale` (e.g. 0.4) makes the file that much smaller and far cheaper to read back into context; `pointScale` is adjusted.
- `--crop-to` keeps only one element: a single JSON object naming a ref or a selector (`ref`, `identifier`, `label`, `text`; no `x`/`y`).
- `--normalize-status-bar` shows a fixed status bar (9:41, full signal and battery) for this capture and restores it after, so two captures of one screen compare equal in `content compare-screenshots`.

```bash
ironbee-ios-devtools-cli --json content take-screenshot --name home --scale 0.4

# One element only, lossless
ironbee-ios-devtools-cli --json content take-screenshot --crop-to '{"ref":"e12"}' --format png

# A baseline meant to be compared again later
ironbee-ios-devtools-cli --json content take-screenshot --name baseline --format png --normalize-status-bar
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--output-path` | string | No | OS temp dir | Directory to write the image into. |
| `--name` | string | No | `screenshot` | Base file name (without extension). |
| `--include-base64` | boolean | No | `false` | Also return base64-encoded image data. Switch only. |
| `--format` | enum | No | `webp` | `webp` (small, viewable), `png` (lossless, exact pixel copy), `avif` (smallest, not always viewable). |
| `--quality` | number | No | `80` | Lossy quality 1–100 for webp/avif (ignored for png). |
| `--scale` | number | No | — | Scale the image down by this factor, 0.1–1. Use ~0.4 for an image you will read. |
| `--crop-to` | object | No | full screen | JSON: `{ref}` or a selector `{identifier, label, text}`. Keep only that element. |
| `--normalize-status-bar` | boolean | No | — | Fixed status bar for this capture; restored after. Switch only. |
| `--bundle-id` | string | No | the current app | App whose element `--crop-to` names. |

**Output:** `filePath`, `pointScale` (pixels per point; known once a UI snapshot was taken in this session), `cropped` (the cropped area in points, with `--crop-to`), `image` (`{data, mimeType}`, only with `--include-base64`).

## content start-recording

Start recording the simulator's screen (`simctl io recordVideo`). Returns a `startTimestamp` (wall clock, taken when the recording really started) so the video can be lined up with other events. The recording runs at the simulator's native resolution until `content stop-recording`. One recording per session: a second start keeps the running one and answers `alreadyRecording: true`. On a simulator that folds, the recording stays on the screen it started on: fold first, then record.

`--show-touches` draws every tap, press, swipe and gesture made through these tools onto the video at the stop (a dot under each finger, moving with it). Drawing re-encodes the video, which makes the stop take about a fifth of the recording's length longer, and needs a Mac.

```bash
ironbee-ios-devtools-cli --json content start-recording
ironbee-ios-devtools-cli --json content start-recording --codec hevc --show-touches
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--codec` | enum | No | `h264` | `h264` (plays everywhere) or `hevc` (smaller file). |
| `--show-touches` | boolean | No | — | Draw the touches onto the video at the stop. Switch only. |

**Output:** `recording`, `startTimestamp` (ISO-8601), `alreadyRecording`.

## content stop-recording

Stop the active recording, write the video to disk and return its path, plus the original `startTimestamp` and `durationMs`. The video is re-encoded smaller first (longer side at most `IOS_RECORDING_MAX_SIDE` px, default 1280; `0` keeps it as recorded), since the simulator records at full resolution. It is registered as an artifact for the collector pipeline.

The stop can outlast the CLI's global `--timeout` (default `30000` ms): the re-encode grows with the recording's length, and `--show-touches` adds about a fifth of that length. When the CLI gives up first, the daemon still writes the file but its `filePath` never reaches you, so raise `--timeout` for a long recording (`ironbee-ios-devtools-cli --timeout 300000 --json content stop-recording --name checkout-flow`).

The simulator records in portrait, so an app turned to landscape lies on its side in the video. `orientations` says where to turn it: from `atMs` (ms into the video) on, turn the video `turn` degrees clockwise to see it upright, until the next mark. `fileTurn` is the turn the file itself already carries (it begins turned when the recording began with the app turned).

```bash
ironbee-ios-devtools-cli --json content stop-recording --name checkout-flow
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--output-path` | string | No | OS temp dir | Directory to write the video into. |
| `--name` | string | No | `recording` | Base file name (without extension). |

**Output:** `filePath`, `startTimestamp`, `durationMs`, `fileTurn`, `orientations[]` (`atMs`, `orientation`, `turn`; absent when the video plays upright as it is), `compacted` (re-encoded smaller), `sizeBytes`, `touchesShown` (with `--show-touches`), `warning` (the recorder had to be ended and the movie may not play).

## content compare-screenshots

Compare a baseline screenshot with the screen now (or with a second file), pixel by pixel. Returns how much changed (`changedRatio`, 0–1), boxes around the changed areas (pixels of the baseline, largest first), and the path of a diff image: changed pixels in red over a dimmed copy of the current image. A pixel counts as changed when its color moved by more than `--threshold` of the largest possible difference, so faint anti-aliasing noise does not count. A current image of another width is scaled to the baseline's first (`scaled: true`).

For a baseline you intend to compare again, take it with `content take-screenshot --normalize-status-bar --format png`, and capture the same way here, so the clock and battery do not show up as changes.

```bash
# Baseline (the filePath an earlier take-screenshot returned) against the live screen
ironbee-ios-devtools-cli --json content compare-screenshots --baseline ./baseline.png

# Two files
ironbee-ios-devtools-cli --json content compare-screenshots --baseline before.png --current after.png --threshold 0.05
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--baseline` | string | Yes | — | Path of the baseline image. |
| `--current` | string | No | a capture of the screen now | Path of the image to compare. |
| `--threshold` | number | No | `0.1` | Per-pixel color tolerance, 0–1. |
| `--output-path` | string | No | OS temp dir | Directory to write the diff image into. |
| `--name` | string | No | `screenshot-diff` | Base file name of the diff image (without extension). |

**Output:** `identical`, `changedRatio`, `changedPixels`, `regions[]` (changed areas, largest first), `width`, `height`, `diffPath`, `currentPath` (the live capture, when no `--current` was given), `scaled`, `heightMismatch`.

## content make-contact-sheet

One PNG of a recording: the frames where the screen changed, in a grid, each labelled with its time. The whole run at a glance, without playing the video. When more frames changed than `--max-frames`, the biggest changes win. Needs a Mac (AVFoundation) or ffmpeg on the machine.

```bash
# The recording content stop-recording returned last in this session
ironbee-ios-devtools-cli --json content make-contact-sheet

# A given video, more tiles
ironbee-ios-devtools-cli --json content make-contact-sheet --video-path ./checkout-flow.mp4 --max-frames 24 --columns 6
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--video-path` | string | No | this session's last stopped recording | The recording. With none, the call fails and says to pass one. |
| `--max-frames` | number | No | `12` | Most tiles, 2–36. |
| `--columns` | number | No | `4` | Tiles per row, 1–8. |
| `--output-path` | string | No | OS temp dir | Directory for the sheet (written as `contact-sheet-<timestamp>.png`). |

**Output:** `filePath`, `frames[]` (`t` time, `change`), `duration`.
