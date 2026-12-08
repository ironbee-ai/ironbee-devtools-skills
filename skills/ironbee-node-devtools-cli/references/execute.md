# Execute Tool

Batch-execute multiple tool calls in a single request via custom JavaScript. Available in both **CLI** and **MCP**. Reduces round-trips and token usage. On the node platform the VM exposes only `callTool(name, input, returnOutput?)` to invoke other tools (no `page` binding — that is browser-only).

## execute

Run JavaScript in the session VM. Code is the body only (no async wrapper). Use `await callTool(name, input, returnOutput?)` to call other tools (no `page` binding — that is browser-only).

```bash
ironbee-node-devtools-cli run execute (--code "<javascript>" | --file <path>) [options]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--code` | string | Yes* | - | JavaScript code (body only; do not wrap in async function). Use `await callTool(name, input, returnOutput?)`. |
| `--file` | string | Yes* | - | Read script body from a UTF-8 file. Mutually exclusive with `--code`; provide exactly one. |
| `--timeout-ms` | number | No | `30000` | Wall-clock timeout for the entire execution in ms, including awaited tool calls and `sleep`. Max: 900000. The CLI stops waiting after its global `--timeout` (default `30000`, `0` = no limit), whose clock starts first: keep it above the `--timeout-ms` in force, the default included (e.g. `--timeout 40000` for a 30000 wait). |

\*Exactly one of `--code` or `--file` is required.

> **`args` is MCP-only.** The `execute` MCP tool also accepts an `args` object, exposed inside the code as the `args` binding (default `{}`, opaque/not validated — read via plain JS, e.g. `const { baseUrl } = args;`). The CLI `run execute` command does **not** register an `--args` flag — from the CLI either inline the values into `--code`, or run a saved scenario with `await callTool('scenario-run', { name, args })`, which does forward `args`.

> **Scenario steps reuse this same sandbox — with two extra bindings.** A `script` step inside a scenario (and a cached `llm-action` realization) also gets `ctx` (the mutable object shared across the run's steps) and `assert` (mechanical checks tallied into the run's `assertionSummary`). Neither exists in `execute` itself. See the [scenario reference](./scenario.md).

**Description:**

- Code runs in an async context; use `await` and `return` directly.
- Max 50 tool calls per execution; fail-fast on first error with `failedTool` in the response.
- **Secrets:** `{{secret:NAME.FIELD}}` references may be written in the code (e.g. as a `callTool` input value); each is resolved per nested call, against that call's real destination, and refused there if the tool is no sink (see [secrets](./secrets.md)). A credential written into the code as a literal stays in this `execute` call's own record — use a reference.

**Bindings (available inside your code):**

| Binding | Description |
|--------|-------------|
| **`callTool(name, input, returnOutput?)`** | Invoke any registered MCP tool from inside execute. **Always use `await`** — it returns a Promise. See below. |
| **`args`** | Plain object from the MCP `args` input (default `{}`); opaque, not validated. Read via plain JS, e.g. `const { baseUrl } = args;`. Empty when invoked via the CLI `run execute` (no `--args` flag) — inline values into `--code` there instead. |

There is **no `page` binding** on the node platform — that is browser-only. Drive the process through node's `debug_*` tools via `callTool`.

**`callTool(name, input, returnOutput?)` — arguments:**

| Argument | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | Tool name with underscore (e.g. `'debug_connect'`, `'debug_put-tracepoint'`, `'debug_get-probe-snapshots'`). |
| `input` | object | Yes | Tool input: key-value map matching the tool’s parameters (camelCase, e.g. `{ pid: 12345 }`, `{ urlPattern: 'server.js', lineNumber: 42 }`). |
| `returnOutput` | boolean | No | Default `false`. When `true`, the tool’s output is attached to that call’s entry in the response `toolCalls` array (as `output`) — and still returned from `callTool` for in-code use. |

- **Usage:** `await callTool('debug_connect', { pid: 12345 });` or `const out = await callTool('debug_get-probe-snapshots', {}, true);` — on failure `callTool` throws; response includes `failedTool` with the tool name and error.
- **Connect first:** node tools require an active connection — call `debug_connect` before setting probes or reading snapshots.

**Examples:**

```bash
# Return connection status
ironbee-node-devtools-cli run execute --code "return await callTool('debug_status', {}, true);"

# Batch: connect, set a tracepoint, then read snapshots (returnOutput=true to get results in response)
ironbee-node-devtools-cli run execute --code "await callTool('debug_connect', { processName: 'server.js' }); await callTool('debug_put-tracepoint', { urlPattern: 'routes/api.ts', lineNumber: 25 }, true); await callTool('debug_get-probe-snapshots', {}, true);"

# Custom timeout
ironbee-node-devtools-cli run execute --code "return await callTool('debug_get-logs', { type: 'error' }, true);" --timeout-ms 10000

# Run script body from a file
ironbee-node-devtools-cli run execute --file ./scripts/trace-login.js

# JSON output
ironbee-node-devtools-cli --json run execute --code "return await callTool('debug_status', {}, true);"
```

**Output (JSON):**

Response includes:

- `toolCalls` — the complete, ordered list of every nested `callTool` invocation. Each entry always has `name` plus per-call timing (`startTime`, `endTime`, `duration` in ms); `output` is present only when the call used `returnOutput: true`; `failed: true` marks the call that threw (absent on success); composite calls (`scenario-run`) expose the inner run's `toolCalls` under `children` (recursively).
- `logs` — captured `console.log` / `warn` / `error`.
- `result` — the code's return value (JSON-safe; undefined on error or when nothing is returned).
- `error` and optionally `failedTool` (`{ name, error }`) on failure — partial `toolCalls` / `logs` are still returned.
