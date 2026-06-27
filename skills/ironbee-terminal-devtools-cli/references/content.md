# Content Domain

Read a pane's output — either the raw scrollback stream or the rendered screen grid — and inspect the cursor. Prefer blocking on `sync wait-for` over polling these tools.

## content capture

Read a pane's output. Two modes:

- `stream` (default): the raw scrollback as the program emitted it — best for line-oriented programs (REPLs, shells, git/npm output). Supports **incremental reads**: pass the `cursor` returned by a previous call as `--since` to get only what was emitted since. Optional `--lines` (tail), `--grep` (keep matching lines), `--strip-ansi` (remove escape sequences).
- `screen`: the current rendered terminal grid (what a user would see now) — best for full-screen TUIs (vim, htop, less) where cursor positioning matters.

```bash
ironbee-terminal-devtools-cli --json content capture --pane-id <id>
ironbee-terminal-devtools-cli --json content capture --pane-id <id> --since 4096 --strip-ansi
ironbee-terminal-devtools-cli --json content capture --pane-id <id> --lines 50 --grep "ERROR"
ironbee-terminal-devtools-cli --json content capture --pane-id <id> --mode screen
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--pane-id` | string | Yes | — | Pane to read. |
| `--mode` | enum | No | `stream` | `stream` (raw scrollback) or `screen` (rendered grid). |
| `--since` | number | No | — | stream mode: cursor from a previous capture; read only newer output. |
| `--lines` | number | No | — | stream mode: return only the last N lines. |
| `--grep` | string | No | — | stream mode: keep only lines matching this regex. |
| `--strip-ansi` | boolean | No | `false` | stream mode: strip ANSI escape sequences from the output. Switch only — no `--no-strip-ansi` (the field defaults to `false`). |

Returns (stream) `content`, `cursor` (pass as `--since` next time), `truncated` (true if output was dropped before `since`); (screen) `screen`, `cols`, `rows`, `cursorX`, `cursorY`. Both include `mode`.

## content get-cursor

Return a pane's current cursor position and terminal dimensions — useful for asserting where a TUI has placed the cursor without dumping the whole screen.

```bash
ironbee-terminal-devtools-cli --json content get-cursor --pane-id <id>
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--pane-id` | string | Yes | — | Pane to inspect. |

Returns `cursorX` (0-based column), `cursorY` (0-based row), `cols`, `rows`.
