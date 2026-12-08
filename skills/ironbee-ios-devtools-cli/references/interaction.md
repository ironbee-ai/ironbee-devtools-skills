# Interaction Domain

Drive the UI: taps, gestures, text input, keys, back navigation and deep links. All coordinates are in **points** (the unit of snapshot bounds), never screenshot pixels; a point outside the screen is refused.

**Targeting.** Tools that act on one element take a target ONE way, resolved as **`--ref` > selector > `--x`/`--y`**:

- `--ref` from the last `a11y take-ui-snapshot` (no new read). A ref whose element left the screen fails with "Run a11y_take-ui-snapshot again".
- A selector: `--identifier` (exact), `--label` (exact), `--text` (substring of label, value or placeholder), resolved against a fresh tree. It waits for its element (`MOBILE_SELECTOR_WAIT_MS`, default 3000) and scrolls one that is off screen or under a bar into reach before it fails. When the keyboard may be covering the element, the error says so (dismiss it with `keyboard dismiss`).
- `--x` + `--y` in points: last resort only.

Gesture tools (`drag`, `pinch`, `multi-finger-tap`) take their target as a **single JSON object** flag (`--from`, `--to`, `--target`) holding one of `ref`, a selector (`identifier` / `label` / `text`) or `x` + `y`.

**`--settle`** (every tool here) waits for the screen to stop changing after the action and adds a `settle` field: `{ settled, changes: { added[], removed[], truncated }, refCount }` (lines that appeared, prefixed with their ref when actionable, and lines that disappeared), or `{ settled, screen[], refCount }` when there was no earlier read to compare with. The refs are refreshed, so act on the added lines' refs directly. If the report cannot be made, `settle` is `{ error }` and the action itself still happened (`interaction scroll` is the exception: there a failed settle is thrown as the tool's error, though the scroll happened). `--settle` is a switch: there is no `--no-settle` on these tools. `scroll --until` ignores `--settle`.

`--bundle-id` defaults to the app launched with `device launch-app`.

## interaction tap

Tap an element or a point. A ref or a selector taps the element's true center (for a labelled switch, the switch inside the row). `--count` taps the same point several times in one call (`--interval-ms` apart); `--hold-ms` holds each touch that long.

```bash
ironbee-ios-devtools-cli --json interaction tap --ref e5 --settle
ironbee-ios-devtools-cli --json interaction tap --label "Add to cart" --count 3
ironbee-ios-devtools-cli --json interaction tap --x 200 --y 640
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--ref` | string | Conditional¹ | — | Ref (`e1`, `e2`, …) from `a11y take-ui-snapshot`. |
| `--identifier` | string | Conditional¹ | — | Match by accessibility identifier (exact). |
| `--label` | string | Conditional¹ | — | Match by accessibility label (exact). |
| `--text` | string | Conditional¹ | — | Match by label, value or placeholder (substring). A selector, not text to type. |
| `--x` | number | Conditional¹ | — | Explicit x in points (with `--y`). |
| `--y` | number | Conditional¹ | — | Explicit y in points (with `--x`). |
| `--count` | number | No | `1` | Tap this many times, 1–50. |
| `--interval-ms` | number | No | `80` | With `--count`: pause between taps, 0–5000. |
| `--hold-ms` | number | No | — | Hold each touch this long (a long press), up to 10000. |
| `--bundle-id` | string | No | the current app | App to act on. |
| `--settle` | boolean | No | — | Wait for the screen to stop moving and report what changed. Switch only. |

¹ One target: a ref, a selector, or `--x` + `--y`. None ⇒ error.

**Output:** `tapped`, `x`, `y` (points), `count` (when more than one), `element` (what a ref or selector resolved to), `settle`.

## interaction double-tap

Double-tap an element or a point (zoom a map or photo, select a word). Target it like `interaction tap`.

```bash
ironbee-ios-devtools-cli --json interaction double-tap --ref e3 --settle
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--ref` | string | Conditional¹ | — | Ref from `a11y take-ui-snapshot`. |
| `--identifier` | string | Conditional¹ | — | Match by accessibility identifier (exact). |
| `--label` | string | Conditional¹ | — | Match by accessibility label (exact). |
| `--text` | string | Conditional¹ | — | Match by label, value or placeholder (substring). |
| `--x` | number | Conditional¹ | — | Explicit x in points (with `--y`). |
| `--y` | number | Conditional¹ | — | Explicit y in points (with `--x`). |
| `--bundle-id` | string | No | the current app | App to act on. |
| `--settle` | boolean | No | — | Report what changed. Switch only. |

¹ One target, as for `interaction tap`.

**Output:** `doubleTapped`, `x`, `y`, `settle`.

## interaction long-press

Press and hold an element or a point (open a context menu, start a drag). Target it like `interaction tap`. iOS recognizes a long press after about 500 ms.

```bash
ironbee-ios-devtools-cli --json interaction long-press --label "Photo 1" --duration-ms 800 --settle
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--ref` | string | Conditional¹ | — | Ref from `a11y take-ui-snapshot`. |
| `--identifier` | string | Conditional¹ | — | Match by accessibility identifier (exact). |
| `--label` | string | Conditional¹ | — | Match by accessibility label (exact). |
| `--text` | string | Conditional¹ | — | Match by label, value or placeholder (substring). |
| `--x` | number | Conditional¹ | — | Explicit x in points (with `--y`). |
| `--y` | number | Conditional¹ | — | Explicit y in points (with `--x`). |
| `--duration-ms` | number | No | `600` | Hold duration in ms, up to 30000. |
| `--bundle-id` | string | No | the current app | App to act on. |
| `--settle` | boolean | No | — | Report what changed. Switch only. |

¹ One target, as for `interaction tap`.

**Output:** `longPressed`, `x`, `y`, `durationMs`, `settle`.

## interaction input-text

Type text into a field. With a target (`--ref`, `--identifier`, `--label`, or `--x` + `--y`) the field is tapped first to focus it, then its content is **replaced** by `--text` (an empty `--text ""` just clears it); `--append` adds to what is there. A target given as `--x` + `--y` only focuses: the field's content cannot be read there, so the text is added to it. Without a target the text goes to whatever already has keyboard focus and nothing is cleared.

When a target was given, the field is read back afterwards: `verified` tells whether it now holds what was asked for (exactly `--text`, or the previous content followed by `--text` with `--append`), and `value` is what it holds. They can differ when the app formats or auto-corrects input, or when a field selects its content on tap so that an append replaces it. A secure (password) field cannot be read back, so `verified` is absent there.

A `--text` that ends in a newline is submitted with the return key, once, and is not read back. Typing is paced per character. `keyboardVisible: false` (reported without a target, and with a target that cannot be read back) means no keyboard was on screen and the text probably went nowhere.

```bash
ironbee-ios-devtools-cli --json interaction input-text --identifier search-field --text "coffee"
ironbee-ios-devtools-cli --json interaction input-text --identifier search-field --text " beans" --append

# End with a newline to submit (bash/zsh ANSI-C quoting)
ironbee-ios-devtools-cli --json interaction input-text --label "Search" --text $'coffee\n' --settle
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--text` | string | Yes | — | Text to type. Empty clears the targeted field; a trailing newline submits. |
| `--ref` | string | No | — | Ref of the field to focus first. |
| `--identifier` | string | No | — | Accessibility identifier (exact) of the field to focus first. |
| `--label` | string | No | — | Accessibility label (exact) of the field to focus first. |
| `--x` | number | No | — | x in points to tap (focus) first (with `--y`). |
| `--y` | number | No | — | y in points to tap (focus) first (with `--x`). |
| `--append` | boolean | No | `false` | Add to the field instead of replacing its content. Switch only. |
| `--bundle-id` | string | No | the current app | App to act on. |
| `--settle` | boolean | No | — | Report what changed. Switch only. |

There is no `--text` selector on this tool: `--text` is the text to type.

**Output:** `typed`, `focused` (a target was tapped first), `cleared` (previous content removed), `verified`, `value`, `keyboardVisible`, `warning`, `settle`.

## interaction swipe

Swipe from (`--x1`,`--y1`) to (`--x2`,`--y2`) in points. By default the finger moves at one speed and lifts, which a list takes as a flick: the content keeps coasting, further the faster the swipe (`--duration-ms` sets the travel time). `--precise` eases the finger to a stop instead, so the content moves by the distance dragged: use it to drag something to an exact place. A swipe that starts at the left edge goes back in a navigation stack; one that starts at the bottom edge leaves the app. To move through content by direction, prefer `interaction scroll`.

```bash
ironbee-ios-devtools-cli --json interaction swipe --x1 200 --y1 700 --x2 200 --y2 250
ironbee-ios-devtools-cli --json interaction swipe --x1 60 --y1 400 --x2 300 --y2 400 --precise --settle
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--x1` | number | Yes | — | Start x in points. |
| `--y1` | number | Yes | — | Start y in points. |
| `--x2` | number | Yes | — | End x in points. |
| `--y2` | number | Yes | — | End y in points. |
| `--duration-ms` | number | No | default pace | Travel time in ms, up to 30000. |
| `--precise` | boolean | No | — | Ease out to a stop: content moves by the distance dragged and does not coast. Switch only. |
| `--bundle-id` | string | No | the current app | App to act on. |
| `--settle` | boolean | No | — | Report what changed. Switch only. |

**Output:** `swiped`, `settle`.

## interaction scroll

Scroll with a drag across the screen's center. `--direction` is the way you move THROUGH content (`down` = see what is further down = the finger moves up). The finger eases out to a stop, so the content moves by about the distance dragged and does not coast: the same call scrolls by the same amount every time. Use `interaction swipe` for exact coordinates or for a fling.

With `--until` (a selector, single JSON object) it scrolls step by step until that element is on screen and returns it with a `ref` to tap: one call instead of a scroll and a snapshot per step. It looks before the first step (no scroll when the element is already there). When the element is in the tree but off screen, each step runs along its column and, without `--direction`, toward it. It stops early when the list stops moving: `stop` says `found`, `edge-reached` (end of the list), `no-progress` (wrong direction, or nothing scrollable where it dragged) or `max-passes`.

```bash
ironbee-ios-devtools-cli --json interaction scroll --direction down
ironbee-ios-devtools-cli --json interaction scroll --direction up --distance 300

# Scroll until an element is on screen, then tap the returned ref
ironbee-ios-devtools-cli --json interaction scroll --until '{"label":"Privacy Policy"}' --max-scrolls 20
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--direction` | enum | No | `down` | `up`, `down`, `left`, `right`. With `--until` and no direction, toward the element when it is in the tree. |
| `--distance` | number | No | 60% of the screen | Drag distance in points. One longer than the screen is cut to a drag that stays on it. |
| `--duration-ms` | number | No | `300` | Travel time in ms, up to 30000. |
| `--until` | object | No | — | JSON: `{identifier, label, text}` (identifier / label exact, text substring; at least one). Scroll until a match is on screen. |
| `--max-scrolls` | number | No | `12` | With `--until`: most scroll steps, up to 50. |
| `--bundle-id` | string | No | the current app | App to act on. |
| `--settle` | boolean | No | — | Report what changed. Switch only. Ignored with `--until`, which returns the found element instead. |

> Note: like the Android CLI (and unlike the **browser** CLI's `interaction scroll`, which uses `--mode`/`--dx`/`--dy`), the iOS `interaction scroll` genuinely takes `--direction`.

**Output:** `scrolled`, `from`, `to` (`{x, y}` in points); with `--until`: `scrolls` (steps taken), `found`, `stop`, `element` (with its ref); without `--until`: `settle` when `--settle` was passed.

## interaction press-key

Press a key. Names are case-insensitive (a `KEYCODE_` prefix is ignored): `HOME` (the home button: leaves the app), `ENTER` / `RETURN` (the keyboard's return key: submits a search or a form field), `DELETE` / `DEL` / `BACKSPACE`, `SPACE`. Keyboard keys go to the field that has focus, so focus one first (`interaction tap` or `interaction input-text`); `keyboardVisible: false` means no keyboard was on screen and the key probably went nowhere. To replace a field's content use `interaction input-text`, which clears it first.

Not available: arrow keys, TAB and ESCAPE. iOS has no `BACK` key (`--key BACK` fails and points to `interaction back`).

```bash
ironbee-ios-devtools-cli --json interaction press-key --key ENTER --settle
ironbee-ios-devtools-cli --json interaction press-key --key DELETE --count 5
ironbee-ios-devtools-cli --json interaction press-key --key HOME
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | — | `HOME`, `ENTER`, `RETURN`, `DELETE`, `DEL`, `BACKSPACE`, `SPACE`. |
| `--count` | number | No | `1` | How many times to press it, up to 200. |
| `--bundle-id` | string | No | the current app | App to act on. |
| `--settle` | boolean | No | — | Report what changed. Switch only. |

**Output:** `pressed`, `key`, `keyboardVisible` (for keyboard keys), `warning`, `settle`.

## interaction back

Go back one screen. iOS has no Back key, so this taps the navigation bar's back button; when the screen has none it swipes in from the left edge, the gesture that pops a navigation stack. `changed: false` means there was nothing to go back to here: a sheet or a full-screen cover is closed with its own button (Close, Cancel, Done) or by dragging it down.

```bash
ironbee-ios-devtools-cli --json interaction back --settle
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--bundle-id` | string | No | the current app | App to act on. |
| `--settle` | boolean | No | — | Report what changed. Switch only. |

**Output:** `method` (`button` | `edge-swipe`), `changed`, `settle`.

## interaction deep-link

Open a deep link or a URL the way a tap on a link would: a custom scheme (`myapp://path`) opens the app that registered it, a universal link opens its app when the association is set up, any other https URL opens Safari. The first time a custom scheme is opened in a simulator, iOS asks "Open in <app>?": answer it with `alert accept`. An unregistered scheme is an error.

```bash
ironbee-ios-devtools-cli --json interaction deep-link --uri "myapp://product/42" --settle
ironbee-ios-devtools-cli --json alert accept   # first time only: "Open in <app>?"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--uri` | string | Yes | — | URI to open, e.g. `myapp://path` or `https://example.com`. |
| `--settle` | boolean | No | — | Report what changed. Switch only. |

There is no `--bundle-id` / `--package-name` on this tool: the scheme picks the app.

**Output:** `opened`, `uri`, `settle`.

## interaction drag

Press and hold `--from`, move to `--to`, hold, and release: drag-and-drop, moving a list row, a slider thumb, a map. Each end is a single JSON object: a ref, a selector, or `x`/`y` in points. The hold at the start is what makes an item "pick up" where a plain swipe would only scroll; set `--hold-start-ms 0` for a slow pan instead.

```bash
ironbee-ios-devtools-cli --json interaction drag --from '{"ref":"e4"}' --to '{"ref":"e9"}' --settle
ironbee-ios-devtools-cli --json interaction drag --from '{"label":"Volume"}' --to '{"x":320,"y":410}' --hold-start-ms 0
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--from` | object | Yes | — | JSON: where the finger presses — `{ref}`, a selector (`{identifier}`, `{label}` or `{text}`) or `{x, y}`. |
| `--to` | object | Yes | — | JSON: where the finger lets go — same shape as `--from`. |
| `--hold-start-ms` | number | No | `600` | Hold before moving, 0–5000. |
| `--move-ms` | number | No | `600` | Time the move takes, up to 10000. |
| `--hold-end-ms` | number | No | `300` | Hold before releasing, 0–5000. |
| `--bundle-id` | string | No | the current app | App to act on. |
| `--settle` | boolean | No | — | Report what changed. Switch only. |

**Output:** `dragged`, `from`, `to` (`{x, y}` in points), `settle`.

## interaction pinch

Two fingers on opposite sides of a point, spreading or closing by `--scale` (2 = zoom in to twice the spread, 0.5 = zoom out) and turning by `--rotation-degrees` (clockwise positive) at the same time: zoom a map or a photo, rotate it. Aimed at `--target` or the screen's center. Give `--scale`, `--rotation-degrees`, or both.

```bash
ironbee-ios-devtools-cli --json interaction pinch --scale 2 --target '{"identifier":"map"}' --settle
ironbee-ios-devtools-cli --json interaction pinch --rotation-degrees 90
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--scale` | number | Conditional¹ | — | End spread over start spread, 0.1–10: >1 zooms in, <1 zooms out. |
| `--rotation-degrees` | number | Conditional¹ | — | Degrees to turn, -360–360, clockwise positive. |
| `--target` | object | No | the screen center | JSON: `{ref}`, a selector (`{identifier}`, `{label}` or `{text}`) or `{x, y}`. |
| `--radius` | number | No | a fifth of the target's shorter side | Start distance of each finger from the center, in points. |
| `--duration-ms` | number | No | `500` | Time the gesture takes, up to 10000. |
| `--bundle-id` | string | No | the current app | App to act on. |
| `--settle` | boolean | No | — | Report what changed. Switch only. |

¹ At least one of `--scale` / `--rotation-degrees`.

**Output:** `pinched`, `center` (`{x, y}`), `radius`, `settle`.

## interaction multi-finger-tap

Tap with 2–5 fingers at once, in a row centered on `--target` (default the screen center): for gestures an app binds to a two- or three-finger tap.

```bash
ironbee-ios-devtools-cli --json interaction multi-finger-tap --fingers 2 --settle
ironbee-ios-devtools-cli --json interaction multi-finger-tap --fingers 3 --target '{"ref":"e2"}' --spacing 50
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--fingers` | number | Yes | — | How many fingers, 2–5. |
| `--target` | object | No | the screen center | JSON: `{ref}`, a selector (`{identifier}`, `{label}` or `{text}`) or `{x, y}`. |
| `--spacing` | number | No | `40` | Distance between fingers in points. |
| `--hold-ms` | number | No | `60` | How long the fingers stay down, up to 5000. |
| `--bundle-id` | string | No | the current app | App to act on. |
| `--settle` | boolean | No | — | Report what changed. Switch only. |

**Output:** `tapped`, `fingers`, `center` (`{x, y}`), `settle`.
