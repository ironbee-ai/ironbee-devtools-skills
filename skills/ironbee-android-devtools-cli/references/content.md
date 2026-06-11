# Content Domain

Screenshots and screen recordings of the connected emulator. Screenshots are heavy (capture + encode + upload) — prefer `a11y take-ui-snapshot` for reading UI state; use these for visual-only verification.

## content take-screenshot

Capture a screenshot of the emulator screen (`adb exec-out screencap`). Saved to disk; the path is returned. Use for visual verification (layout, rendering, visible state) — NOT for reading UI structure. Set `--include-base64` only when the file cannot be read from the returned path (remote/container).

```bash
ironbee-android-devtools-cli content take-screenshot --name home --format webp

# Lossless PNG, also return base64 (e.g. running in a container)
ironbee-android-devtools-cli content take-screenshot --format png --include-base64
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--output-path` | string | No | OS temp dir | Directory to write the image into. |
| `--name` | string | No | `android-screenshot` | Base file name (without extension). |
| `--include-base64` | boolean | No | `false` | Also return base64-encoded image data. |
| `--format` | enum | No | `webp` | `webp` (~4x smaller, viewable), `png` (lossless), `avif` (~8x smaller, not always viewable). |
| `--quality` | number | No | `80` | Lossy quality 1–100 for webp/avif (ignored for png). Lower = smaller. |

## content start-recording

Start recording the emulator screen (`adb shell screenrecord`, H.264 MP4). Returns a `startTimestamp` (wall clock) so the video can be synced with other events. Stop with `content stop-recording` to pull the file.

```bash
ironbee-android-devtools-cli content start-recording --bit-rate-mbps 8 --size 720x1600
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--bit-rate-mbps` | number | No | `8` | Video bit rate in Mbps (1–100; lower = smaller file). |
| `--size` | string | No | native | Downscale resolution as `WIDTHxHEIGHT`, e.g. `720x1600`. |
| `--time-limit-sec` | number | No | `0` | Max recording seconds; `0` = no limit (record until stopped). |

## content stop-recording

Stop the active recording, pull the mp4 off the device to disk, and return its path (plus the original `startTimestamp` and `durationMs`). The video is registered as an artifact for the collector pipeline.

```bash
ironbee-android-devtools-cli content stop-recording --name checkout-flow
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--output-path` | string | No | OS temp dir | Directory to write the mp4 into. |
| `--name` | string | No | `android-recording` | Base file name (without extension). |
