# Interaction Domain

Drive the UI: taps, gestures, key events, back, text input, and deep links. For tools that take a target, PREFER a `ref` from the last read (`a11y take-ui-snapshot`, `sync wait-for`, `--settle`) or a selector (`resourceId` exact / `text` substring / `contentDesc` substring); use explicit `x`/`y` pixels only as a last resort. Target it ONE way. Object params (`--until`, `--from`, `--to`, `--target`) are single JSON-valued flags — do NOT split them.

**Selectors.** A selector means the window on top first (a dialog over the app), and within a window the element whose text IS the text asked for before one that only contains it. For `tap`, `double-tap`, `long-press`, `input-text` and the ends of `drag`, a selector that matches nothing yet waits for its element (`MOBILE_SELECTOR_WAIT_MS`, default 3000 ms), and one that matches an element whose centre is off screen is scrolled into reach first (not for `drag`, whose two ends must both be on screen). A match whose centre is on screen is used where it is, even under the keyboard: check `keyboard status` (and `keyboard dismiss`) first when a field may be covered. It still fails when the element never comes or the list ends. The `--target` of `pinch` / `multi-finger-tap` is matched on one read, with no wait.

**`--settle`.** Every interaction tool takes `--settle` (switch): after the action it waits for the screen to stop changing (up to 3 s) and adds a `settle` report — `{ settled, changes: { added, removed, truncated } | screen, refCount }`. `added` lines carry the ref of the element showing that text (`e12 Button "Checkout"`), so you can act on it straight away; `screen` (the whole screen as lines) comes instead of `changes` when there was no earlier read to compare with; `settled: false` means the screen was still changing at the deadline. The refs are refreshed, so no separate snapshot is needed. A report that cannot be made comes back as `settle.error`; the action itself already happened.

**Errors to expect.** A ref that is not on the current screen fails (read again). Through the on-device helper, an input the device did not take (a point outside the screen, no window to take a key) fails with the reason, and an input the helper lost part-way fails saying it may have been done in part — read the screen before doing it again. Neither is replayed through adb.

## interaction tap

Tap a point on screen. Target by ref, selector, or explicit pixels. `--count` taps the same point several times in one call (`--interval-ms` apart): adding 3 of an item is one call, not three. `--hold-ms` holds each touch that long (a long press).

```bash
ironbee-android-devtools-cli interaction tap --ref e5
ironbee-android-devtools-cli --json interaction tap --text "Sign in" --settle

# Three taps on "+" in one call, then report what changed
ironbee-android-devtools-cli --json interaction tap --content-desc "Increase quantity" --count 3 --settle
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--ref` | string | No | — | Ref (e1, e2, …) from the last read. |
| `--resource-id` | string | No | — | Match by resource-id (exact). |
| `--text` | string | No | — | Match by text (substring; exact text preferred). |
| `--content-desc` | string | No | — | Match by content-desc (substring). |
| `--x` | number | No | — | Explicit x pixel (with `--y`). |
| `--y` | number | No | — | Explicit y pixel (with `--x`). |
| `--count` | number | No | `1` | Tap this many times (1–50). |
| `--interval-ms` | number | No | `80` | With `--count`: pause between taps (0–5000). |
| `--hold-ms` | number | No | — | Hold each touch this long (1–10000), a long press. |
| `--settle` | boolean | No | — | Wait for the screen to stop moving and report what changed (fresh refs). Switch only. |

Output: `tapped`, `x`, `y`, `count` (when more than one), `settle`.

## interaction double-tap

Double-tap a point (e.g. zoom an image/map, or fire a double-tap gesture). Target like `interaction tap`.

```bash
ironbee-android-devtools-cli interaction double-tap --ref e3
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--ref` | string | No | — | Ref from the last read. |
| `--resource-id` | string | No | — | Match by resource-id (exact). |
| `--text` | string | No | — | Match by text (substring). |
| `--content-desc` | string | No | — | Match by content-desc (substring). |
| `--x` | number | No | — | Explicit x pixel (with `--y`). |
| `--y` | number | No | — | Explicit y pixel (with `--x`). |
| `--settle` | boolean | No | — | Wait for the screen to stop moving and report what changed. Switch only. |

Output: `doubleTapped`, `x`, `y`, `settle`.

## interaction long-press

Press and hold a point (e.g. open a context menu, start a drag). Target like `interaction tap`. To move what was picked up, use `interaction drag`.

```bash
ironbee-android-devtools-cli interaction long-press --ref e9 --duration-ms 800
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--ref` | string | No | — | Ref from the last read. |
| `--resource-id` | string | No | — | Match by resource-id (exact). |
| `--text` | string | No | — | Match by text (substring). |
| `--content-desc` | string | No | — | Match by content-desc (substring). |
| `--x` | number | No | — | Explicit x pixel (with `--y`). |
| `--y` | number | No | — | Explicit y pixel (with `--x`). |
| `--duration-ms` | number | No | `600` | Hold duration in ms (must exceed the ~500ms long-press threshold; at most 10000). |
| `--settle` | boolean | No | — | Wait for the screen to stop moving and report what changed. Switch only. |

Output: `longPressed`, `x`, `y`, `durationMs`, `settle`.

## interaction swipe

Swipe from (x1,y1) to (x2,y2) in screen pixels, optionally over `--duration-ms` (longer = slower drag; useful for fling vs. precise drag). For content scrolling by direction, prefer `interaction scroll`; to pick something up and move it, use `interaction drag`.

```bash
ironbee-android-devtools-cli interaction swipe --x1 540 --y1 1600 --x2 540 --y2 400 --duration-ms 300
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--x1` | number | Yes | — | Start x pixel. |
| `--y1` | number | Yes | — | Start y pixel. |
| `--x2` | number | Yes | — | End x pixel. |
| `--y2` | number | Yes | — | End y pixel. |
| `--duration-ms` | number | No | — | Swipe duration in ms (omit for default speed; at most 10000). |
| `--settle` | boolean | No | — | Wait for the screen to stop moving and report what changed. Switch only. |

Output: `swiped`, `settle`.

## interaction scroll

Scroll the screen by swiping from the center. `--direction` is the direction you want to move THROUGH content (`down` = reveal content further down = finger swipes up).

With `--until` (a selector) it scrolls step by step until that element is visible and returns it with a `ref` to tap — one call instead of a scroll and a dump per step. It looks before the first step and stops early when the list stops moving. Not finding the element is not an error: `found: false` with `stop` saying why.

```bash
ironbee-android-devtools-cli interaction scroll --direction down
ironbee-android-devtools-cli interaction scroll --direction up --distance 800

# Scroll down until "Terms of service" is visible, then tap its ref
ironbee-android-devtools-cli --json interaction scroll --until '{"text":"Terms of service"}'
ironbee-android-devtools-cli --json interaction scroll --direction right --until '{"resourceId":"com.example.app:id/card_7"}' --max-scrolls 20
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--direction` | enum | No | `down` | Direction to move through content: `up`, `down`, `left`, `right`. |
| `--distance` | number | No | ~60% of screen | Swipe distance in pixels; more than 90% of the screen is cut to 90%. |
| `--duration-ms` | number | No | — | Swipe duration in ms (at most 10000). |
| `--until` | object | No | — | JSON selector: scroll until an element matching it is visible — `{"resourceId":"…"}` (exact) / `{"text":"…"}` / `{"contentDesc":"…"}` (substring). |
| `--max-scrolls` | number | No | `12` | With `--until`: most scroll steps to take (1–50). |
| `--settle` | boolean | No | — | Plain scroll only: wait for the screen to stop moving and report what changed. Switch only. |

Output: `scrolled`, `from`, `to`; with `--until` also `found`, `stop` (`found` \| `edge-reached` — the list ended \| `no-progress` — it never moved \| `max-passes`), `scrolls`, `element` (the match: `ref`, `class`, `resourceId`, `text`, `contentDesc`, `bounds`, `tap`); `settle` with `--settle`.

> Note: unlike the **browser** CLI's `interaction scroll` (which uses `--mode`/`--dx`/`--dy` and forbids `--direction`), the Android `interaction scroll` tool genuinely takes `--direction`.

## interaction input-text

Type text into the focused field. Optionally focus a target first via `ref`, `resourceId`, `contentDesc`, or `x`+`y` (tapped before typing). By default this REPLACES the field: the on-device helper sets the focused field's text directly (any characters) and reads it back (`verified`). Pass `--append` to insert at the cursor instead. When the helper cannot set the text, a bundled IME is used (`ANDROID_IME_ENABLE`, default on; clear + commit, Unicode-safe), else adb keystrokes, which only INSERT (no clear) and may be unreliable on controlled fields. The output `backend` tells you which path ran.

When no field has input focus the call fails (there is nowhere to type) — pass the field as the target, or tap it first.

```bash
ironbee-android-devtools-cli --json interaction input-text --resource-id "com.example.app:id/search" --text "coffee"
ironbee-android-devtools-cli interaction input-text --text " more" --append
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--text` | string | Yes | — | Text to type into the focused field. |
| `--append` | boolean | No | `false` | Insert at the cursor instead of replacing (adb keystrokes always insert). Switch only. |
| `--ref` | string | No | — | Optional ref to tap (focus) before typing. |
| `--resource-id` | string | No | — | Optional resource-id to focus before typing. |
| `--content-desc` | string | No | — | Optional content-desc to focus before typing. |
| `--x` | number | No | — | Optional x to tap before typing. |
| `--y` | number | No | — | Optional y to tap before typing. |
| `--settle` | boolean | No | — | Wait for the screen to stop moving and report what changed. Switch only. |

Output: `typed`, `focused` (a target was tapped first), `cleared` (the field was cleared first), `backend` (`helper` \| `ime` \| `keystroke`), `verified` (helper: the field read back exactly the text; not reported for password fields), `readBack` (helper: what the field holds, when it differs), `warning` (the field did not take the text directly and it went in through the keyboard, unchecked — check it with a snapshot), `settle`.

## interaction press-key

Send a key event. Accepts a numeric keycode or a symbolic name (case-insensitive, with or without the `KEYCODE_` prefix); a name that is no key name is refused.

```bash
ironbee-android-devtools-cli interaction press-key --key ENTER
ironbee-android-devtools-cli interaction press-key --key APP_SWITCH
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | — | Keycode number or name (e.g. `BACK`, `HOME`, `ENTER`, `APP_SWITCH`, `TAB`, `DEL`, `DPAD_DOWN`, `4`). |
| `--settle` | boolean | No | — | Wait for the screen to stop moving and report what changed. Switch only. |

Output: `pressed`, `key`, `settle`.

## interaction back

Go back, as the system back gesture does: closes the keyboard, a dialog or a sheet first, else leaves the screen. Answers `changed`: whether the screen is different afterwards (an app that handles back itself may do nothing — or leave the app).

```bash
ironbee-android-devtools-cli --json interaction back --settle
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--settle` | boolean | No | — | Wait for the screen to stop moving and report what changed. Switch only. |

Output: `pressed`, `changed`, `settle`.

## interaction deep-link

Open a deep link / URI via `am start -a android.intent.action.VIEW -d <uri>`. Optionally constrain to a package. Returns the raw `am start` output (includes warnings/errors when no activity handles the URI).

```bash
ironbee-android-devtools-cli --json interaction deep-link --uri "myapp://product/42?ref=a&src=b" --package-name com.example.app --settle
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--uri` | string | Yes | — | URI to open, e.g. `myapp://path` or `https://example.com`. |
| `--package-name` | string | No | — | Constrain the intent to this package. |
| `--settle` | boolean | No | — | Wait for the screen to stop moving and report what changed. Switch only. |

Output: `opened`, `output` (raw `am start` output), `settle`.

## interaction drag

Press and hold `--from`, move to `--to`, hold, and release: drag-and-drop, moving a list row, a slider thumb, a map. Each end is a ref, a selector or `x`/`y` in pixels, and both must be on screen at once (neither is scrolled into view). The hold at the start (default 600 ms) is what picks an item up where a plain swipe would only scroll; `--hold-start-ms 0` for a slow pan.

Played through the on-device helper. Without the helper a drag is played with `adb input draganddrop` (`backend: input`), which holds for the system long-press time whatever `--hold-start-ms` says; where that is not available the tool fails rather than play a swipe.

```bash
# Move a list row onto another
ironbee-android-devtools-cli --json interaction drag --from '{"ref":"e14"}' --to '{"ref":"e9"}' --settle

# Slide a thumb by pixels, no pick-up hold
ironbee-android-devtools-cli --json interaction drag --from '{"x":200,"y":1200}' --to '{"x":900,"y":1200}' --hold-start-ms 0 --move-ms 400
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--from` | object | Yes | — | JSON: where the finger presses — `{"ref":"e5"}`, `{"resourceId":"…"}` / `{"text":"…"}` / `{"contentDesc":"…"}`, or `{"x":…,"y":…}`. |
| `--to` | object | Yes | — | JSON: where the finger lets go (same shape as `--from`). |
| `--hold-start-ms` | number | No | `600` | Hold before moving (0–5000). |
| `--move-ms` | number | No | `600` | Duration of the move (1–10000). |
| `--hold-end-ms` | number | No | `300` | Hold before releasing (0–5000). |
| `--settle` | boolean | No | — | Wait for the screen to stop moving and report what changed. Switch only. |

Output: `dragged`, `from` / `to` (`{x, y}` pixels), `backend` (`helper` \| `input`), `settle`.

## interaction pinch

Two fingers on opposite sides of a point, spreading or closing by `--scale` (2 = zoom in, 0.5 = zoom out) and turning by `--rotation-degrees` (clockwise positive) — zoom a map or a photo, rotate it. Aimed at `--target` (a ref, a selector or `x`/`y` in pixels) or the screen's center. Give `--scale`, `--rotation-degrees`, or both. Needs the on-device helper.

```bash
# Zoom in on the map
ironbee-android-devtools-cli --json interaction pinch --scale 2 --target '{"resourceId":"com.example.app:id/map"}' --settle

# Rotate a photo 90 degrees clockwise around the screen center
ironbee-android-devtools-cli --json interaction pinch --rotation-degrees 90
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--scale` | number | Conditional¹ | `1` | Spread factor (0.1–10): above 1 zooms in, below 1 zooms out. |
| `--rotation-degrees` | number | Conditional¹ | — | Turn, clockwise positive (−360–360). |
| `--target` | object | No | screen center | JSON: `{"ref":"e5"}`, a selector, or `{"x":…,"y":…}`. |
| `--radius` | number | No | a fifth of the target's shorter side (at least 40) | Each finger's start distance from the center, in pixels. |
| `--duration-ms` | number | No | `500` | Gesture duration (at most 10000). |
| `--settle` | boolean | No | — | Wait for the screen to stop moving and report what changed. Switch only. |

¹ At least one of `--scale` / `--rotation-degrees` is required.

Output: `pinched`, `center` (`{x, y}`), `radius`, `settle`.

## interaction multi-finger-tap

Tap with 2–5 fingers at once, in a row centered on `--target` (a ref, a selector or `x`/`y` in pixels; default the screen center). Needs the on-device helper.

```bash
ironbee-android-devtools-cli --json interaction multi-finger-tap --fingers 2 --target '{"resourceId":"com.example.app:id/map"}'
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--fingers` | number | Yes | — | Number of fingers (2–5). |
| `--target` | object | No | screen center | JSON: `{"ref":"e5"}`, a selector, or `{"x":…,"y":…}`. |
| `--spacing` | number | No | `120` | Pixels between fingers. |
| `--hold-ms` | number | No | `60` | How long the fingers stay down (at most 5000). |
| `--settle` | boolean | No | — | Wait for the screen to stop moving and report what changed. Switch only. |

Output: `tapped`, `fingers`, `center` (`{x, y}`), `settle`.
