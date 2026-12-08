# Interaction Domain

Send input to a pane: named keystrokes / key combos via `send-keys`, or raw literal text via `send-text`. After sending, read output with `content capture` or block with `sync wait-for`. `--keys` is a variadic array: list the tokens one after another (`--keys "ls -la" Enter`). A JSON array (`--keys '["ls -la","Enter"]'`) arrives as one token and is typed as literal text.

## interaction send-keys

Send keystrokes to a pane. Each item in `--keys` is either literal text or a named key, using **tmux send-keys syntax**:

- Named keys: `Enter`, `Tab`, `Escape`, `Space`, `BSpace`, `Up` / `Down` / `Left` / `Right`, `Home`, `End`, `PageUp` / `PageDown`, `Insert`, `Delete`, `F1`..`F12`.
- Control combos: `C-c` (Ctrl-C), `C-d`, `C-z`, ...
- Meta / Alt combos: `M-x`, ...
- Anything else is sent as literal text.

To type a command and run it: `--keys "ls -la" Enter`. Set `--literal` to send every item verbatim with no key-name lookup (e.g. to type text that happens to equal a key name).

```bash
ironbee-terminal-devtools-cli interaction send-keys --pane-id <id> --keys "ls -la" Enter
ironbee-terminal-devtools-cli interaction send-keys --pane-id <id> --keys C-c
ironbee-terminal-devtools-cli interaction send-keys --pane-id <id> --keys Up Enter Down --literal
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--pane-id` | string | Yes | — | Target pane. |
| `--keys` | array | Yes | — | Ordered key tokens / literal strings to send (min 1), variadic: `--keys "ls -la" Enter`. |
| `--literal` | boolean | No | `false` | Send every token verbatim (no key-name translation). Switch only — no `--no-literal`. |

Returns `paneId`, `sent` (number of key tokens sent).

## interaction send-text

Send literal text to a pane verbatim — no key-name translation. Use for large pastes or arbitrary content that may collide with key names. Does NOT submit on its own; send `Enter` via `interaction send-keys` (or include a trailing `\r`) to submit — Enter is carriage return (`\r`), which works on all platforms (Windows needs CR; on Unix the PTY maps it to newline).

```bash
ironbee-terminal-devtools-cli interaction send-text --pane-id <id> --text "SELECT * FROM users WHERE id = 1;"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--pane-id` | string | Yes | — | Target pane. |
| `--text` | string | Yes | — | Literal text to type into the pane. |

Returns `paneId`, `bytes` (number of characters written).
