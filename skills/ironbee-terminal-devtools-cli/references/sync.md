# Sync Domain

Block until a pane's output matches a pattern (`wait-for`) or goes quiet (`wait-for-idle`). Use these to synchronize with a program before sending more input — the right alternative to fixed delays. Both return a `cursor` for chaining incremental reads.

## sync wait-for

Block until a pane's output matches a regular expression, or until `--timeout-ms` elapses. The right way to synchronize with an interactive program — e.g. wait for a shell prompt, a "ready" line, or a REPL banner before sending the next input.

`--target` selects what to match against:

- `stream` (default): the raw output stream. By default matches against all currently-buffered output plus anything that arrives — so a result already emitted (e.g. from a previous send-keys round-trip) still matches. Pass a `--since` cursor (from a previous wait/capture) to ignore already-seen output for precise incremental waits. The returned `cursor` lets you chain the next wait/capture.
- `screen`: the rendered grid — best for TUI state.

Matching is against the **raw** output (ANSI escapes are NOT stripped), so when waiting on colored text write an escape-tolerant pattern or match a plain substring of the line.

```bash
ironbee-terminal-devtools-cli --json sync wait-for --pane-id <id> --pattern '>>> '
ironbee-terminal-devtools-cli --json sync wait-for --pane-id <id> --pattern 'Server listening' --since 1024 --timeout-ms 20000
ironbee-terminal-devtools-cli --json sync wait-for --pane-id <id> --pattern 'NORMAL' --target screen
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--pane-id` | string | Yes | — | Pane to watch. |
| `--pattern` | string | Yes | — | JavaScript regular expression to match against the output. |
| `--target` | enum | No | `stream` | `stream` (raw output) or `screen` (rendered grid). |
| `--since` | number | No | whole buffer | stream target: only match output after this cursor. |
| `--timeout-ms` | number | No | `TERMINAL_WAIT_TIMEOUT_MS` (10000) | Max time to wait. |

Returns `matched`, `timedOut`, `match` (matched text, on a match), `before` (stream target: output from the wait start through the match), `cursor` (for chaining).

## sync wait-for-idle

Block until a pane has produced no output for `--idle-ms` milliseconds (or until `--timeout-ms` elapses) — a good heuristic for "the command finished and the prompt is back" when there is no clean marker to `sync wait-for` on. A pane whose process has exited counts as idle.

```bash
ironbee-terminal-devtools-cli --json sync wait-for-idle --pane-id <id>
ironbee-terminal-devtools-cli --timeout 40000 --json sync wait-for-idle --pane-id <id> --idle-ms 1000 --timeout-ms 30000
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--pane-id` | string | Yes | — | Pane to watch. |
| `--idle-ms` | number | No | `TERMINAL_IDLE_QUIET_MS` (500) | Quiet period that counts as idle. |
| `--timeout-ms` | number | No | `TERMINAL_WAIT_TIMEOUT_MS` (10000) | Max time to wait. |

Returns `idle` (true if the pane went idle before timeout) and `cursor` (current stream cursor, for chaining captures).
