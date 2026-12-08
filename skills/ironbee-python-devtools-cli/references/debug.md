# Python Debug Commands

Non-blocking debugging for running Python processes via debugpy (DAP). Connect first, then set probes. Every probe sets a real breakpoint; on hit the controller captures state and immediately resumes — the momentary pause is negligible.

**Unified API:** Use `debug list-probes`, `debug remove-probe`, `debug clear-probes`, `debug get-probe-snapshots`, and `debug clear-probe-snapshots` for tracepoints, logpoints, and (where applicable) watches/snapshots.

**Probe locations are `--file` / `--line` / `--column`** (source file path with suffix match, 1-based line/column) — not the node/browser `--url-pattern` / `--line-number`. Python runs source directly, so there is no source-map resolution (no `resolve-source-location` tool).

## Connection

### Connect

MCP parameters: `host`, `debugpyPort`, `pid`, `processName`, `containerId`, `containerName`, `pythonPath`, `justMyCode`, `timeoutMs`. The target's Python environment must have `debugpy` installed (`pip install debugpy`).

```bash
# Already-listening debugpy (target started with: python -m debugpy --listen 127.0.0.1:5678 app.py)
ironbee-python-devtools-cli debug connect --host 127.0.0.1 --debugpy-port 5678

# By PID (injects debugpy into the running process; POSIX, same-user/ptrace permission)
ironbee-python-devtools-cli debug connect --pid 12345

# By process name (discovers the PID, then injects)
ironbee-python-devtools-cli debug connect --process-name "app.py"

# By Docker container (injects via docker exec; connect to the published host port)
ironbee-python-devtools-cli debug connect --container-name my-api
ironbee-python-devtools-cli debug connect --container-id <id> --debugpy-port 5678

# Override the interpreter used for injection (default python3)
ironbee-python-devtools-cli debug connect --pid 12345 --python-path python3.12

# Slow-starting target: wait up to 60s for debugpy to accept (raise the CLI's --timeout above it)
ironbee-python-devtools-cli --timeout 70000 debug connect --host 127.0.0.1 --debugpy-port 5678 --timeout-ms 60000
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--host` | string | Conditional¹ | `PYTHON_DEBUGPY_HOST` (127.0.0.1) | debugpy host (already-listening mode). |
| `--debugpy-port` | number | Conditional¹ | `PYTHON_DEBUGPY_PORT` (5678) | debugpy port. |
| `--pid` | number | Conditional¹ | — | Process ID to inject debugpy into. |
| `--process-name` | string | Conditional¹ | — | Process name pattern to match, then inject (ambiguous matches error with candidates). |
| `--container-id` | string | Conditional¹ | — | Docker container ID. |
| `--container-name` | string | Conditional¹ | — | Docker container name pattern. |
| `--python-path` | string | No | `PYTHON_INTERPRETER` (python3) | Interpreter used for debugpy injection. |
| `--just-my-code` | boolean | No | `true` (server-side) | Scope probes/exceptions to user code. Switch only — to force `false`, call via MCP / `run execute`. |
| `--timeout-ms` | number | No | `PYTHON_DEBUGPY_CONNECT_TIMEOUT_MS` (15000) | Max wait (1000-600000 ms) for the debugpy endpoint to accept the connection and complete the attach handshake. Raise it for apps slow to start listening (GUI apps, heavy imports). |

¹ Pick one connection mode: already-listening (`--host`/`--debugpy-port`), `--pid`, `--process-name`, or a container option. One process per session: calling `debug connect` again never errors. It reuses the connection, probes and snapshots included, only when it names the **same** target by id (`--container-id`, `--pid`, or `--host` + `--debugpy-port`). A `--process-name` or `--container-name` connect always reconnects, which drops the probes and snapshots, and a **different** target replaces the connection.

### Disconnect

Does NOT terminate the target process.

```bash
ironbee-python-devtools-cli debug disconnect
```

### Status

```bash
ironbee-python-devtools-cli --json debug status
```

Returns connection state plus probe/snapshot counters (exceptionpoint state, tracepoint/logpoint/watch counts, snapshot stats).

## Tracepoints

```bash
# Put tracepoint
ironbee-python-devtools-cli debug put-tracepoint \
  --file "app.py" \
  --line 42

# With condition
ironbee-python-devtools-cli debug put-tracepoint \
  --file "routes/users.py" \
  --line 15 \
  --condition "user_id == 1"

# List / Remove / Clear (unified)
ironbee-python-devtools-cli debug list-probes --types tracepoint
ironbee-python-devtools-cli debug remove-probe --type tracepoint --id "tp_abc123"
ironbee-python-devtools-cli debug clear-probes --types tracepoint
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--file` | string | Yes | — | Source file path (e.g. `app.py`). Suffix match ok. |
| `--line` | number | Yes | — | Line number (1-based). |
| `--column` | number | No | — | Column number (1-based). |
| `--condition` | string | No | — | Python expression — only triggers when it evaluates to true. |
| `--hit-condition` | string | No | — | Hit count condition, e.g. `== 5`, `>= 10`, `% 10 == 0` (evaluated client-side at capture time). |

## Logpoints

Evaluates one expression on the top frame at each hit — no call stack captured (lighter than a tracepoint).

```bash
ironbee-python-devtools-cli debug put-logpoint \
  --file "utils.py" \
  --line 10 \
  --log-expression "f'Processing: {item}'"

# With condition / hit condition
ironbee-python-devtools-cli debug put-logpoint \
  --file "utils.py" --line 10 --log-expression "item" \
  --condition "item.active" --hit-condition "> 5"

# List / Remove / Clear (unified)
ironbee-python-devtools-cli debug list-probes --types logpoint
ironbee-python-devtools-cli debug remove-probe --type logpoint --id "lp_xyz"
ironbee-python-devtools-cli debug clear-probes --types logpoint
```

Flags: `--file` (required), `--line` (required), `--log-expression` (required Python expression), plus optional `--column`, `--condition`, `--hit-condition` (same semantics as tracepoint).

## Exceptionpoints

`uncaught` and `all` are scoped to user code when the connection's `justMyCode` is true (the default) — without it, `all` floods with interpreter-internal exceptions.

```bash
ironbee-python-devtools-cli debug put-exceptionpoint --state uncaught
ironbee-python-devtools-cli debug put-exceptionpoint --state all
ironbee-python-devtools-cli debug put-exceptionpoint --state none
```

## Snapshots (unified)

`--include-scopes` accepts `local` / `global` (the scope types Python emits); default `[local]` to keep payload small.

```bash
# Get all or by type
ironbee-python-devtools-cli --json debug get-probe-snapshots
ironbee-python-devtools-cli --json debug get-probe-snapshots --types tracepoint,logpoint,exceptionpoint
ironbee-python-devtools-cli --json debug get-probe-snapshots --probe-id "tp_123"
ironbee-python-devtools-cli --json debug get-probe-snapshots --from-sequence 50 --limit 20

# Clear snapshots
ironbee-python-devtools-cli debug clear-probe-snapshots
ironbee-python-devtools-cli debug clear-probe-snapshots --types tracepoint --probe-id "tp_123"
```

Optional shaping: `--max-call-stack-depth` (default 5), `--max-variables-per-scope` (default 20), `--include-scopes local global`.

## Watch Expressions

Python expressions evaluated on the top frame at every tracepoint hit; results land in the snapshot's `watchResults`.

```bash
ironbee-python-devtools-cli debug add-watch --expression "request.body"
ironbee-python-devtools-cli debug add-watch --expression "len(queue)"

# List / Remove / Clear (unified)
ironbee-python-devtools-cli debug list-probes --types watch
ironbee-python-devtools-cli debug remove-probe --type watch --id "w_abc"
ironbee-python-devtools-cli debug clear-probes --types watches
```

## Thread Dump (dump-threads)

**Python-specific** (no node analog): snapshots EVERY thread's call stack at once — the py-spy-style diagnosis for deadlocks, GIL contention, and hung threads. Momentarily pauses (debugpy stops all threads), captures each thread's stack, then resumes; the target keeps running afterward.

```bash
ironbee-python-devtools-cli --json debug dump-threads
ironbee-python-devtools-cli --json debug dump-threads --include-locals --timeout-ms 10000
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--include-locals` | boolean | No | `false` | Also capture each thread's top-frame local variables. Switch only. |
| `--timeout-ms` | number | No | — | Max time to wait for the pause round-trip (ms). |

## Process Logs (get-logs)

Captured stdout/stderr from the target (debugpy `redirectOutput`), coalesced into lines; stderr maps to `error` level. Same filtering as node `debug get-logs`: single `type` (level or higher), `search`, optional `timestamp`, `sequenceNumber`, `limit` (count + from). Buffer bounded by `PYTHON_CONSOLE_MESSAGES_BUFFER_SIZE` (default 1000).

```bash
ironbee-python-devtools-cli --json debug get-logs
ironbee-python-devtools-cli --json debug get-logs --search "error"
ironbee-python-devtools-cli --json debug get-logs --type error
ironbee-python-devtools-cli --json debug get-logs --type warning
```

**Optional:** `--timestamp`, `--sequence-number`, `--limit` (JSON object: `{"count":100,"from":"end"}`; count 0 = no limit). `--type` values: `all`, `debug`, `info`, `warning`, `error` (filter by this level or higher).
