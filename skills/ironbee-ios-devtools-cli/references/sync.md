# Sync Domain

Wait, in one call, until the screen reaches a state, instead of taking snapshot after snapshot yourself. iOS has no `wait-for-network-idle` (a simulator has no per-device network control); wait for what the screen shows instead.

## sync wait-for

- `present` (default): an element matching the selector is on screen and a tap can reach it. Returns it with a `ref` you can tap right away. An element that was gone again before the screen settled (a toast) comes back without a `ref`, with a `note`.
- `absent`: no matching element is on screen (a spinner or a "Loading…" text went away). One that is only covered (under the keyboard or a bar) is still there. A failed read never counts as absent, nor does a tree too large to read whole.
- `stable`: the screen stopped changing for `--quiet-ms` (an animation or a load finished). Needs no selector.

Selector: `--identifier` (exact), `--label` (exact) or `--text` (substring of label, value or placeholder); `present` and `absent` need one. The session's refs are refreshed by the wait, as by `a11y take-ui-snapshot`. A timeout answers `satisfied: false`; it is **not** an error.

```bash
# Wait for the next screen's title
ironbee-ios-devtools-cli --json sync wait-for --text "Order confirmed" --timeout-ms 15000

# Wait for a spinner to go away
ironbee-ios-devtools-cli --json sync wait-for --state absent --identifier loading-spinner

# Wait for the screen to be still for one second
ironbee-ios-devtools-cli --json sync wait-for --state stable --quiet-ms 1000
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--state` | enum | No | `present` | `present`, `absent` or `stable`. |
| `--identifier` | string | Conditional¹ | — | Accessibility identifier, exact. |
| `--label` | string | Conditional¹ | — | Accessibility label, exact. |
| `--text` | string | Conditional¹ | — | Substring of the label, value or placeholder. |
| `--timeout-ms` | number | No | `10000` | Give up after this long, up to 120000. The CLI aborts any call after the global `--timeout` (default `30000` ms): for a longer wait raise it above `--timeout-ms` (`ironbee-ios-devtools-cli --timeout 70000 sync wait-for … --timeout-ms 60000`). |
| `--quiet-ms` | number | No | `500` | `stable` only: how long the screen must not change. |
| `--bundle-id` | string | No | the current app | App to watch. |

¹ `present` and `absent` need at least one selector; `stable` needs none.

**Output:** `satisfied`, `state`, `element` (`present`: the element, with its `ref` and tap point), `waitedMs`, `polls` (reads taken), `readable` (reads that answered), `lastError`, `note`.
