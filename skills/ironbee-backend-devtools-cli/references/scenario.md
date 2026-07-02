# Scenario Tools

Reusable JavaScript scripts stored on disk and runnable by name. They share the same VM sandbox as the [`execute`](./execute.md) tool — only `callTool(...)` is available inside a scenario's script (no `page` binding — that is browser-only). Scenarios are **platform-agnostic**: the **full scenario surface (all six tools) is registered on all six platforms** (browser, node, python, backend, android, terminal) and available from any MCP client.

- **CRUD** (`scenario-add`, `scenario-update`, `scenario-delete`, `scenario-list`, `scenario-search`): each platform's `tools/index.ts` spreads the shared `tools/scenario`.
- **`scenario-run`**: appended to every platform's CLI tools separately via `withSharedCliTools` (it carries a `ToolRegistry` so scripts can compose other scenarios).

## Storage

Each scenario is stored as its own `<name>.json` file (carrying its `script`, optional declared `params`, opaque `metadata`, and store-owned `createdAt` / `updatedAt` timestamps), under a per-scope directory:

- **Project scope** (default): `${WORKING_DIR}/.ironbee-devtools/scenarios/`
- **Global scope**: `~/.ironbee-devtools/scenarios/`
- `WORKING_DIR` defaults to `process.cwd()` and is configurable via env var.
- **`SCENARIOS_DIR`** overrides the directory: per-scenario files then live directly under it instead of the default `.ironbee-devtools/scenarios/`. A relative value resolves against the scope base (`WORKING_DIR` for project, the home dir for global); an absolute value is used as-is for either scope. Keep it relative (e.g. `SCENARIOS_DIR=.ironbee/scenarios`) so committed values work for teammates.
- Resolution order for `scenario-run`: project first, then global.

## CLI form

All scenario tools have flat names (no `domain_` prefix), so the CLI exposes them under the auto-generated `default` group:

```bash
ironbee-backend-devtools-cli default <scenario-tool> [options]
```

**`scenario-run` is a direct CLI subcommand on every platform's CLI.** It is not in the platform `tools` array (it is constructed with a `ToolRegistry` so scripts can compose other scenarios), so the CLI appends it explicitly via `withSharedCliTools` (`src/cli/utils.ts`); its `handle` never runs CLI-side (the CLI POSTs to the daemon), so the throwaway registry is unused. Run a scenario directly:

```bash
ironbee-backend-devtools-cli default scenario-run --name login-flow
```

The five **CRUD** subcommands (`scenario-add`, `scenario-update`, `scenario-delete`, `scenario-list`, `scenario-search`) are registered on **every platform's CLI** (browser, node, python, backend, android, terminal), so the examples below work the same regardless of which `ironbee-*-devtools-cli` binary you call. Note that scenario *scripts* still run in each platform's own sandbox — the `page` binding is browser-only; on node/python/backend/android/terminal only `callTool` is available inside the script.

From an MCP client, all six tools are available directly under the flat names: `scenario-add`, `scenario-update`, `scenario-delete`, `scenario-list`, `scenario-search`, `scenario-run`.

---

## scenario-add

Add a new scenario at the chosen scope.

```bash
ironbee-backend-devtools-cli default scenario-add \
  --name <name> \
  --description <description> \
  --script <javascript> \
  [--metadata <json>] \
  [--scope project|global]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--name` | string | Yes | - | Unique scenario name (used as the lookup key). |
| `--description` | string | Yes | - | What the scenario does. Used by `scenario-search` ranking. |
| `--script` | string | Yes | - | JavaScript body. Same sandbox as `execute`: `await callTool(name, input, returnOutput?)` (no `page` binding — that is browser-only). |
| `--params` | array | No | - | Optional declared parameter contract (see [Declared params](#declared-params)). **Declare via MCP** — the auto-derived `--params` CLI flag is a variadic string and cannot carry the object-array shape. |
| `--metadata` | object | No | - | JSON: opaque free-form metadata, persisted and returned verbatim (devtools never interprets it), e.g. `'{"team":"checkout","tags":["smoke"]}'`. |
| `--scope` | enum | No | `project` | `project` (per-repo) or `global` (per-user). |

Declaring `params` is **opt-in**: a scenario with no `params` keeps fully-opaque `args` passthrough (unchanged behavior). An invalid declaration (empty or duplicate `name`) is rejected at write time.

---

## scenario-update

Update an existing scenario's description, script, params, and/or metadata. At least one of `--description`, `--script`, `--params`, or `--metadata` must be supplied (a metadata-only update is valid).

```bash
ironbee-backend-devtools-cli default scenario-update \
  --name <name> \
  [--description <description>] \
  [--script <javascript>] \
  [--metadata <json>] \
  [--scope project|global]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--name` | string | Yes | - | Name of the scenario to update. |
| `--description` | string | No | (unchanged) | New description. |
| `--script` | string | No | (unchanged) | New script body. |
| `--params` | array | No | (unchanged) | Declared parameter contract. **Shallow replace** (like `metadata`): a provided array replaces the stored one wholesale; omit to keep. **Declare via MCP** (the CLI `--params` flag is a variadic string, not JSON). |
| `--metadata` | object | No | (unchanged) | JSON: replaces the stored metadata wholesale when provided; omit to keep the existing value. |
| `--scope` | enum | No | `project` | Which scope to update. |

---

## scenario-delete

Delete a scenario by name from the chosen scope.

```bash
ironbee-backend-devtools-cli default scenario-delete --name <name> [--scope project|global]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--name` | string | Yes | - | Scenario to delete. |
| `--scope` | enum | No | `project` | Scope to delete from. |

---

## scenario-list

List available scenarios. When `--scope` is omitted, both scopes are returned (project entries override global entries with the same name). Each result includes the scenario's declared `params` (when any), opaque `metadata`, and `createdAt` / `updatedAt` timestamps.

```bash
ironbee-backend-devtools-cli default scenario-list [--scope project|global]
ironbee-backend-devtools-cli default scenario-list --metadata-match '{"team":"checkout"}'
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--scope` | enum | No | (both) | Filter by `project` or `global`. Omit to list all. |
| `--metadata-match` | object | No | (no filter) | JSON: subset/containment filter over each scenario's opaque metadata — a partial template the stored metadata must contain (objects match recursively, arrays require all listed elements, scalars by equality/membership; all top-level keys AND). |

---

## scenario-search

Search scenarios by name/description using the configured search strategy (`SEARCH_STRATEGY` env var, or `SCENARIO_SEARCH_STRATEGY` override — `SIMPLE` default, `FTS5` optional with `better-sqlite3`). Results are ranked by relevance.

```bash
ironbee-backend-devtools-cli default scenario-search --query <text> [--limit <number>]
ironbee-backend-devtools-cli default scenario-search --query "login" --metadata-match '{"tags":["smoke"]}'
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--query` | string | Yes | - | Search text matched against scenario name and description. |
| `--limit` | number | No | `10` | Max number of ranked results. |
| `--metadata-match` | object | No | (no filter) | JSON: subset/containment filter over opaque metadata, applied on top of the query (same matching semantics as `scenario-list`). |

---

## scenario-run

Run a saved scenario by name. The scenario's JS body runs inside the same VM as `execute`. Scenarios can compose other scenarios via `await callTool('scenario-run', { name: '...' })`. Max recursion depth: `5`. `scenario-run` is a **direct CLI subcommand on every platform** (under the `default` group); resolution order is project first, then global.

```bash
# CLI (direct subcommand)
ironbee-backend-devtools-cli default scenario-run --name login-flow

# Custom timeout
ironbee-backend-devtools-cli default scenario-run --name login-flow --timeout-ms 60000

# Parameterize with an `args` object the scenario reads via the `args` binding
ironbee-backend-devtools-cli default scenario-run --name login-flow --args '{"email":"user@example.com"}'

# Parameterize with repeatable --param key=value (coerced to declared param types, merged over --args)
ironbee-backend-devtools-cli default scenario-run --name search-flights --param origin=JFK --param count=3
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--name` | string | Yes | - | Scenario to run. Resolved project-first, then global. |
| `--args` | object | No | `{}` | JSON parameterization exposed to the scenario script as the `args` binding. When the scenario declares `params`, it is validated against them (defaults applied, required enforced, declared types shallow-checked); otherwise passed through opaquely. Read via plain JS, e.g. `const { email } = args;`. |
| `--param` | array | No | - | CLI ergonomics: **repeatable** `key=value` pairs. Each value is coerced to the matching declared param's `type` and merged over `args` (`param` overrides `args` per key). `--param origin=JFK --param count=3`. A malformed pair (no `=`) or a coercion failure rejects the run before `execute`. |
| `--timeout-ms` | number | No | `30000` | Wall-clock timeout for the whole run, in ms. |

There is **no `--scope` flag** on `scenario-run` — resolution is always project-first then global.

The response mirrors `execute` plus scenario fields: `scenarioName` (always), `params` (the resolved scenario's declared params, when any), and `metadata` (the resolved scenario's opaque metadata, surfaced verbatim), alongside `toolCalls` (the complete ordered list of nested `callTool` invocations — `output` present only where `callTool(..., true)` was used; composite `scenario-run` calls expose the inner run under `children`), `logs`, an optional `result` return value, and on failure `error` / `failedTool`. An args/param validation failure returns the `params` + `metadata` shape with an `error` (and no `toolCalls`), without invoking `execute`.

---

## Declared params

A scenario can **opt in** to a declared parameter contract via `params` on `scenario-add` / `scenario-update`. Unlike the opaque `args` bag, declared params are interpreted by devtools: defaults fill omitted args, required params are enforced, and declared types are shallow-validated by `scenario-run`. A scenario with no `params` keeps fully-opaque `args` passthrough — unchanged.

Each param entry (the JSON shape passed to MCP):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | The `args` key the script reads (e.g. `baseUrl`). Any string; names must be unique. |
| `description` | string | No | Human/agent-facing docs. |
| `type` | enum | No | `string` \| `number` \| `boolean` \| `object` \| `array`. Absent → no type check. `object` / `array` are **shallow-validated** (top-level kind only; inner shape is documented, not validated). |
| `default` | any | No | Applied when the caller omits the arg; for `object` / `array` it doubles as the concrete shape example. |
| `example` | any | No | Documentation-only concrete example — never validated, never injected. |
| `required` | boolean | No | Reject the run when there is no value **and** no `default`. Default `false`. |

`scenario-run` resolution (only when the scenario declares `params`):

1. Start from the supplied `args` (undeclared extra keys pass through untouched).
2. For each declared param: apply its `default` when the key is absent; a `required` param with no value and no default **rejects the run** (`error`, no `execute` call); a present value with a declared `type` is **shallow kind-checked** (mismatch rejects).
3. The resolved bag is handed to the `execute` sandbox as `args`.

Notes:

- **Defaults make a scenario re-runnable "as captured"** — `scenario-run --name X` with no args reproduces the original values.
- **`args` carries already-typed JSON (no coercion)** — a numeric *string* fails a `number` param. Coercion happens only for `--param key=value` pairs (string-sourced): each is coerced to the matching declared param's type and merged over `args` (`param` overrides `args` per key); unknown keys or untyped params stay raw strings.
- **"Present" = key exists**, not `value !== undefined` — an explicit `{ x: undefined }` counts as supplied (default not applied, type checked).
- **Declaring params is MCP-only in practice** — see the `scenario-add` note; the CLI `--params` flag is a variadic string, not JSON.

Example declaration (over MCP) and runs:

```jsonc
scenario-add {
  "name": "search-flights",
  "description": "search flights on the demo site",
  "script": "return await searchFlights(args.origin, args.dest, args.count);",
  "params": [
    { "name": "origin", "type": "string", "default": "JFK" },
    { "name": "dest",   "type": "string", "default": "LAX" },
    { "name": "count",  "type": "number", "default": 1, "description": "passengers" }
  ]
}
scenario-run { "name": "search-flights" }                              // → JFK/LAX/1 (defaults)
scenario-run { "name": "search-flights", "args": { "dest": "SFO" } }   // → JFK/SFO/1
```

```bash
# Same run from the CLI with --param (count coerced to number 3):
ironbee-backend-devtools-cli default scenario-run --name search-flights --param dest=SFO --param count=3
```

---

## Examples

```bash
# Register a trace-correlated verification scenario at the project scope
ironbee-backend-devtools-cli default scenario-add \
  --name "order-verify" \
  --description "Pin a trace id, place an order over HTTP, then verify the row in the DB" \
  --script "await callTool('o11y_new-trace-id', {}, true); await callTool('request_http', { method: 'POST', url: 'https://api.example.com/orders', body: { kind: 'json', value: { sku: 'ABC', qty: 2 } } }); return await callTool('db_query', { connection: 'main', sql: 'SELECT id, status FROM orders WHERE sku = $1', params: ['ABC'] }, true);"

# Discover and search
ironbee-backend-devtools-cli default scenario-list
ironbee-backend-devtools-cli default scenario-search --query "order"

# Run directly (scenario-run is a CLI subcommand on every platform)
ironbee-backend-devtools-cli default scenario-run --name order-verify

# Compose: call one scenario from inside another (inside the --script body)
# await callTool('scenario-run', { name: 'order-verify' });
```
