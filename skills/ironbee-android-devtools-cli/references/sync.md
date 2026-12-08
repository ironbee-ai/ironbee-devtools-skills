# Sync Domain

Wait in one call instead of polling yourself: for a UI state (`sync wait-for` — an element appears, goes away, or the screen stops changing) or for the emulator's network to go quiet (`sync wait-for-network-idle`).

The CLI aborts any call after the global `--timeout` (default `30000` ms). For a wait longer than that, raise it above the tool's `--timeout-ms` (`ironbee-android-devtools-cli --timeout 70000 sync wait-for … --timeout-ms 60000`).

## sync wait-for

Wait until the screen reaches a state:

- `present` (default): an element matching the selector is visible. Returns it with a `ref` you can tap right away. An element that was gone again before the screen settled (a toast) comes back without a `ref`, with a `note`.
- `absent`: no matching element is visible (a spinner or a "Loading…" text went away). A failed read never counts as absent.
- `stable`: the screen stopped changing for `--quiet-ms` (an animation or a load finished). Needs no selector.

Selector: `--resource-id` (exact), `--text` or `--content-desc` (substrings); `present` and `absent` need one. The session's refs are refreshed by the wait, as by `a11y take-ui-snapshot`. A timeout answers `satisfied: false` — not an error.

```bash
# Wait for the home screen's title, then tap the returned ref
ironbee-android-devtools-cli --json sync wait-for --text "Welcome back"

# Wait for a spinner to go away
ironbee-android-devtools-cli --json sync wait-for --state absent --resource-id "com.example.app:id/progress" --timeout-ms 20000

# Wait for an animation or a load to finish
ironbee-android-devtools-cli --json sync wait-for --state stable --quiet-ms 800
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--state` | enum | No | `present` | `present`, `absent` or `stable`. |
| `--resource-id` | string | Conditional¹ | — | Match by resource-id (exact). |
| `--text` | string | Conditional¹ | — | Match by text (substring). |
| `--content-desc` | string | Conditional¹ | — | Match by content-desc (substring). |
| `--timeout-ms` | number | No | `10000` | Give up after this long (at most 120000). |
| `--quiet-ms` | number | No | `500` | `stable` only: how long the screen must not change. |

¹ `present` / `absent` need at least one selector; `stable` takes none.

Output: `satisfied`, `state`, `element` (`present`: the element with its `ref` and `tap` point), `waitedMs`, `polls` (reads of the screen taken), `readable` (reads that answered), `lastError`, `note`.

## sync wait-for-network-idle

Wait until the emulator's network stays quiet for `--idle-time-ms`, or fail after `--timeout-ms`. Works by sampling byte counters from `/proc/net/dev` over adb — no MITM proxy or trusted CA required, so it sees all traffic including HTTPS and QUIC/HTTP3. The count is device-wide (all non-loopback interfaces), not per-app, so unrelated background traffic on the emulator also counts: raise `--idle-threshold-bytes` if background chatter keeps it from settling.

```bash
ironbee-android-devtools-cli sync wait-for-network-idle
ironbee-android-devtools-cli sync wait-for-network-idle --timeout-ms 15000 --idle-time-ms 750
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--timeout-ms` | number | No | `30000` | Max wait in ms before failing. |
| `--idle-time-ms` | number | No | `500` | Network must stay quiet this many ms to resolve. |
| `--idle-threshold-bytes` | number | No | `4096` | Idle when bytes transferred within one poll interval (rx+tx, all non-loopback interfaces) is ≤ this. |
| `--poll-interval-ms` | number | No | `250` | Polling interval in ms (each poll reads `/proc/net/dev`). Min 50. |
