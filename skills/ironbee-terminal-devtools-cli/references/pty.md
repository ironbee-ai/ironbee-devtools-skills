# PTY Domain

Pane lifecycle: spawn a process attached to a pseudo-terminal, signal it, resize it, list panes, and run one-shots. A **pane** is one PTY-backed process identified by a `paneId`. `--env` is a single JSON object flag — do NOT split it into per-key flags. `--args` is a variadic array: list the arguments one after another (`--args -U app appdb`). The first one may start with `-`; give each later one that does its own `--args` (`--args -l --args -i`).

## pty start

Spawn a process attached to a PTY and return its `paneId`. With no `--command`, spawns the default interactive shell (`$SHELL`, or `%COMSPEC%` / PowerShell on Windows) so you can run many commands in the pane via `interaction send-keys`. Pass `--command` (+ optional `--args`) to launch a specific program directly (a REPL, vim, psql, an SSH session). Read output with `content capture`, block with `sync wait-for`, terminate with `pty stop`.

```bash
ironbee-terminal-devtools-cli --json pty start
ironbee-terminal-devtools-cli --json pty start --command python --cols 100 --rows 30
ironbee-terminal-devtools-cli --json pty start --command bash --cwd /repo --env '{"CI":"1"}'
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--command` | string | No | default shell | Program to spawn. Defaults to the interactive shell. |
| `--args` | array | No | — | Arguments passed to the command, variadic: `--args -l`. |
| `--cwd` | string | No | daemon cwd | Working directory for the process. |
| `--env` | object | No | — | JSON map of extra environment variables, merged over the daemon env, e.g. `'{"CI":"1"}'`. |
| `--cols` | number | No | `80` | Terminal width in columns. |
| `--rows` | number | No | `24` | Terminal height in rows. |
| `--name` | string | No | — | Optional human-readable label for the pane. |

Returns `paneId`, `pid`, resolved `command`, `cols`, `rows`.

## pty stop

Terminate a pane and forget it: kills the PTY process (if still running) and drops it from the session. Use `pty signal` instead when you want to send a specific signal but keep the pane.

```bash
ironbee-terminal-devtools-cli pty stop --pane-id <id>
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--pane-id` | string | Yes | — | Pane to stop (from `pty start`). |

Returns `stopped` (true if the pane existed and was stopped).

## pty run

Convenience one-shot: spawn a command in a PTY, wait for it to exit, and return its full output plus exit code. Best for non-interactive (or self-terminating) commands. With no `--args`, the command string runs through a shell (so pipes / `&&` / redirection work and the shell's exit code propagates); with `--args`, the command is exec'd directly (no shell wrapping). The pane is removed once the command settles. For a long-lived interactive session, use `pty start` + `interaction send-keys` + `sync wait-for` instead.

```bash
ironbee-terminal-devtools-cli --json pty run --command "npm test"
ironbee-terminal-devtools-cli --json pty run --command "grep -r TODO src | wc -l"
ironbee-terminal-devtools-cli --json pty run --command node --args -e "console.log(1+1)"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--command` | string | Yes | — | Command to run. |
| `--args` | array | No | — | Arguments, variadic (`--args -e "console.log(1+1)"`). If given, exec the command directly (no shell wrapping). |
| `--cwd` | string | No | daemon cwd | Working directory. |
| `--env` | object | No | — | JSON map of extra environment variables. |
| `--cols` | number | No | `80` | Columns. |
| `--rows` | number | No | `24` | Rows. |
| `--timeout-ms` | number | No | `TERMINAL_RUN_TIMEOUT_MS` (30000) | Max time to wait for exit before killing the process. |
| `--strip-ansi` | boolean | No | `true` | Strip ANSI escape sequences from the returned output. Has a `--no-strip-ansi` form (the field defaults to `true`). |

Returns `output` (combined stdout+stderr), `exitCode` (null if killed on timeout), `signal`, `timedOut`, `durationMs`.

## pty signal

Send a signal to a pane's process (default `SIGTERM`). This is the process-level signal — distinct from sending the Ctrl-C keystroke via `interaction send-keys` (`C-c`), which the foreground program may trap. The pane is kept (use `pty stop` to also forget it).

On Windows there are no POSIX signals, so they are emulated: `SIGKILL` / `SIGTERM` force-terminate the process, `SIGINT` is delivered as a Ctrl-C interrupt, and other signals report `delivered: false`.

```bash
ironbee-terminal-devtools-cli pty signal --pane-id <id> --signal SIGINT
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--pane-id` | string | Yes | — | Pane whose process to signal. |
| `--signal` | enum | No | `SIGTERM` | One of `SIGINT`, `SIGTERM`, `SIGKILL`, `SIGHUP`, `SIGQUIT`. |

Returns `paneId`, `signal`, `delivered` (false if the pane had already exited).

## pty resize

Resize a pane's terminal (columns × rows). Useful for testing TUI layout at a specific size; the running program receives `SIGWINCH` and re-renders.

```bash
ironbee-terminal-devtools-cli pty resize --pane-id <id> --cols 120 --rows 40
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--pane-id` | string | Yes | — | Pane to resize. |
| `--cols` | number | Yes | — | New width in columns. |
| `--rows` | number | Yes | — | New height in rows. |

## pty list

List the open panes in this session with their state (running / exited, exit code). Exited panes are retained — with their final output still readable via `content capture` — until `pty stop`.

```bash
ironbee-terminal-devtools-cli --json pty list
```

No arguments. Returns `panes[]` with `paneId`, `name`, `command`, `pid`, `cols`, `rows`, `running`, `exitCode`, `signal`, `startedAt`.
