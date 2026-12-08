# Keyboard Domain

The software keyboard: whether it is up, and putting it away. The keyboard covers what is under it, so a tap near the bottom of the screen may land on it.

## keyboard status

Whether the software keyboard is on screen, its frame (points) and what its return key reads (Return, Done, Go, Search, Next, …). Use it before tapping near the bottom of the screen.

```bash
ironbee-ios-devtools-cli --json keyboard status
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--bundle-id` | string | No | the current app | App the keyboard belongs to. |

**Output:** `visible`, `frame` (points), `returnKey`.

## keyboard dismiss

Put the software keyboard away. Tried in order: the keyboard's own hide key (iPad), a Done button on a toolbar above it, and a return key that finishes (Done, Go, Search, Send) — never a plain Return, which would add a line to a multi-line field. With `--submit` it also presses Return when the focused field is single-line (Return cannot add a line there; it submits the field, so a search runs or a form may send).

```bash
ironbee-ios-devtools-cli --json keyboard dismiss
ironbee-ios-devtools-cli --json keyboard dismiss --submit
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--bundle-id` | string | No | the current app | App the keyboard belongs to. |
| `--submit` | boolean | No | — | Also press Return on a single-line field (submits it). Switch only. |

**Output:** `dismissed`, `how`, `key`, or `dismissed: false` with `reason`.
