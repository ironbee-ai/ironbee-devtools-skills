# Interaction Domain

Drive the UI: taps, gestures, key events, text input, and deep links. For tap-family tools, PREFER a `ref` from the last `a11y take-ui-snapshot` or a selector (`resourceId` / `text` / `contentDesc`); use explicit `x`/`y` pixels only as a last resort.

## interaction tap

Tap a point on screen. Target by ref, selector, or explicit pixels.

```bash
ironbee-android-devtools-cli interaction tap --ref e5
ironbee-android-devtools-cli interaction tap --text "Sign in"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--ref` | string | No | — | Ref (e1, e2, …) from `a11y take-ui-snapshot`. |
| `--resource-id` | string | No | — | Match by resource-id (exact). |
| `--text` | string | No | — | Match by text (substring). |
| `--content-desc` | string | No | — | Match by content-desc (substring). |
| `--x` | number | No | — | Explicit x pixel (with `--y`). |
| `--y` | number | No | — | Explicit y pixel (with `--x`). |

## interaction double-tap

Double-tap a point (e.g. zoom an image/map, or fire a double-tap gesture). Target like `interaction tap`.

```bash
ironbee-android-devtools-cli interaction double-tap --ref e3
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--ref` | string | No | — | Ref from `a11y take-ui-snapshot`. |
| `--resource-id` | string | No | — | Match by resource-id (exact). |
| `--text` | string | No | — | Match by text (substring). |
| `--content-desc` | string | No | — | Match by content-desc (substring). |
| `--x` | number | No | — | Explicit x pixel (with `--y`). |
| `--y` | number | No | — | Explicit y pixel (with `--x`). |

## interaction long-press

Press and hold a point (e.g. open a context menu, start a drag). Target like `interaction tap`.

```bash
ironbee-android-devtools-cli interaction long-press --ref e9 --duration-ms 800
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--ref` | string | No | — | Ref from `a11y take-ui-snapshot`. |
| `--resource-id` | string | No | — | Match by resource-id (exact). |
| `--text` | string | No | — | Match by text (substring). |
| `--content-desc` | string | No | — | Match by content-desc (substring). |
| `--x` | number | No | — | Explicit x pixel (with `--y`). |
| `--y` | number | No | — | Explicit y pixel (with `--x`). |
| `--duration-ms` | number | No | `600` | Hold duration in ms (must exceed the ~500ms long-press threshold). |

## interaction swipe

Swipe from (x1,y1) to (x2,y2) in screen pixels, optionally over `durationMs` (longer = slower drag; useful for fling vs. precise drag).

```bash
ironbee-android-devtools-cli interaction swipe --x1 540 --y1 1600 --x2 540 --y2 400 --duration-ms 300
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--x1` | number | Yes | — | Start x pixel. |
| `--y1` | number | Yes | — | Start y pixel. |
| `--x2` | number | Yes | — | End x pixel. |
| `--y2` | number | Yes | — | End y pixel. |
| `--duration-ms` | number | No | — | Swipe duration in ms (omit for default speed). |

## interaction scroll

Scroll the screen by swiping from the center. `direction` is the direction you want to move THROUGH content (`down` = reveal content further down = finger swipes up).

```bash
ironbee-android-devtools-cli interaction scroll --direction down
ironbee-android-devtools-cli interaction scroll --direction up --distance 800
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--direction` | enum | Yes | — | Direction to move through content: `up`, `down`, `left`, `right`. |
| `--distance` | number | No | ~60% of screen | Swipe distance in pixels. |
| `--duration-ms` | number | No | — | Swipe duration in ms. |

> Note: unlike the **browser** CLI's `interaction scroll` (which uses `--mode`/`--dx`/`--dy` and forbids `--direction`), the Android `interaction scroll` tool genuinely takes `--direction`.

## interaction input-text

Type text into the focused field. Optionally focus a target first via `ref`, `resourceId`, `contentDesc`, or `x`+`y`. With an IME backend active (default), this REPLACES the field (clear + commit, Unicode-safe) — pass `--append` to insert at the cursor instead. Without an IME it falls back to adb keystrokes.

```bash
ironbee-android-devtools-cli interaction input-text --resource-id "com.example.app:id/search" --text "coffee"
ironbee-android-devtools-cli interaction input-text --text " more" --append
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--text` | string | Yes | — | Text to type into the focused field. |
| `--append` | boolean | No | `false` | Insert at the cursor instead of replacing (IME backend only). |
| `--ref` | string | No | — | Optional ref to tap (focus) before typing. |
| `--resource-id` | string | No | — | Optional resource-id to focus before typing. |
| `--content-desc` | string | No | — | Optional content-desc to focus before typing. |
| `--x` | number | No | — | Optional x to tap before typing. |
| `--y` | number | No | — | Optional y to tap before typing. |

## interaction press-key

Send a key event via `input keyevent`. Accepts a numeric keycode or a symbolic name (case-insensitive, with or without the `KEYCODE_` prefix).

```bash
ironbee-android-devtools-cli interaction press-key --key BACK
ironbee-android-devtools-cli interaction press-key --key APP_SWITCH
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | — | Keycode number or name (e.g. `BACK`, `HOME`, `ENTER`, `APP_SWITCH`, `4`). |

## interaction deep-link

Open a deep link / URI via `am start -a android.intent.action.VIEW -d <uri>`. Optionally constrain to a package. Returns the raw `am start` output.

```bash
ironbee-android-devtools-cli interaction deep-link --uri "myapp://product/42" --package-name com.example.app
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--uri` | string | Yes | — | URI to open, e.g. `myapp://path` or `https://example.com`. |
| `--package-name` | string | No | — | Constrain the intent to this package. |
