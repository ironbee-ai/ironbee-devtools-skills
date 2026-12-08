# Execute Tool

Batch-execute multiple tool calls in a single request via custom JavaScript. Available in both **CLI** and **MCP**. Reduces round-trips and token usage. The backend VM exposes `await callTool(name, input, returnOutput?)` to invoke other tools (no `page` binding — that is browser-only).

## execute

Run JavaScript in the session VM. Code is the body only (no async wrapper). Use `await callTool(name, input, returnOutput?)` to call other tools (no `page` binding — that is browser-only).

```bash
ironbee-backend-devtools-cli run execute (--code "<javascript>" | --file <path>) [options]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--code` | string | Yes* | - | JavaScript code (body only; do not wrap in async function). Use `await callTool(name, input, returnOutput?)` (no `page` binding — that is browser-only). |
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

(No `page` binding — that is browser-only.)

**`callTool(name, input, returnOutput?)` — arguments:**

| Argument | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | Tool name with underscore (e.g. `'request_http'`, `'request_graphql'`, `'db_query'`, `'log_read'`, `'o11y_new-trace-id'`). |
| `input` | object | Yes | Tool input: key-value map matching the tool’s parameters (camelCase, e.g. `{ method: 'GET', url: 'https://api.example.com/health' }`, `{ connection: 'main', sql: 'SELECT 1' }`). |
| `returnOutput` | boolean | No | Default `false`. When `true`, the tool’s output is attached to that call’s entry in the response `toolCalls` array (as `output`) — and still returned from `callTool` for in-code use. |

- **Usage:** `await callTool('request_http', { method: 'GET', url: 'https://api.example.com/health' });` or `const out = await callTool('db_query', { connection: 'main', sql: 'SELECT 1' }, true);` — on failure `callTool` throws; response includes `failedTool` with the tool name and error.

**Examples:**

```bash
# Pin a trace id, then call an endpoint in one round-trip
ironbee-backend-devtools-cli run execute --code "await callTool('o11y_new-trace-id', {}, true); return await callTool('request_http', { method: 'GET', url: 'https://api.example.com/health' }, true);"

# Batch: place an order then verify the DB row (returnOutput=true to get results in response)
ironbee-backend-devtools-cli run execute --code "await callTool('request_http', { method: 'POST', url: 'https://api.example.com/orders', body: { kind: 'json', value: { sku: 'ABC' } } }, true); await callTool('db_query', { connection: 'main', sql: 'SELECT id, status FROM orders WHERE sku = $1', params: ['ABC'] }, true);"

# Custom timeout
ironbee-backend-devtools-cli run execute --code "return await callTool('db_query', { connection: 'main', sql: 'SELECT 1' }, true);" --timeout-ms 10000

# Run script body from a file
ironbee-backend-devtools-cli run execute --file ./scripts/order-verify.js

# JSON output
ironbee-backend-devtools-cli --json run execute --code "return await callTool('request_http', { method: 'GET', url: 'https://api.example.com/health' }, true);"
```

**Output (JSON):**

Response includes:

- `toolCalls` — the complete, ordered list of every nested `callTool` invocation. Each entry always has `name` plus per-call timing (`startTime`, `endTime`, `duration` in ms); `output` is present only when the call used `returnOutput: true`; `failed: true` marks the call that threw (absent on success); composite calls (`scenario-run`) expose the inner run's `toolCalls` under `children` (recursively).
- `logs` — captured `console.log` / `warn` / `error`.
- `result` — the code's return value (JSON-safe; undefined on error or when nothing is returned).
- `error` and optionally `failedTool` (`{ name, error }`) on failure — partial `toolCalls` / `logs` are still returned.
