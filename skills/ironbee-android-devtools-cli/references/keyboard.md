# Keyboard Domain

The soft keyboard covers what is under it: check whether it is up before tapping near the bottom of the screen, and hide it when it is in the way.

## keyboard status

Whether the soft keyboard is on screen, and its bounds (pixels) when known.

```bash
ironbee-android-devtools-cli --json keyboard status
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| (none) | — | — | — | No arguments. |

Output: `visible`, `frame` (when visible and known: `{x1, y1, x2, y2}` in pixels).

## keyboard dismiss

Hide the soft keyboard with the back key, which hides the keyboard before it would navigate. Answers whether it is gone.

```bash
ironbee-android-devtools-cli --json keyboard dismiss
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| (none) | — | — | — | No arguments. |

Output: `dismissed`, `how` (`not-visible` — it was not up, nothing was pressed \| `back-key`), `reason` (when `dismissed: false`: the keyboard stayed after the back key).
