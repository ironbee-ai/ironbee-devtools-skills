# Scenario Tools

Reusable, named test flows stored on disk and runnable by name. A scenario is either an ordered list of **steps** (`body.steps`) or a legacy single JS **script**; script steps share the same VM sandbox as the [`execute`](./execute.md) tool — `callTool(...)` is available (no `page` binding — that is browser-only), plus the scenario-only `ctx` and `assert` bindings. Scenarios are **platform-agnostic**: the **full scenario surface (all seven tools) is registered on all seven platforms** (browser, node, python, backend, android, ios, terminal) and available from any MCP client.

- **CRUD** (`scenario-add`, `scenario-update`, `scenario-delete`, `scenario-list`, `scenario-search`, `scenario-recorded-actions`): each platform's `tools/index.ts` spreads the shared `tools/scenario`.
- **`scenario-run`**: appended to every platform's CLI tools separately via `withSharedCliTools` (it carries a `ToolRegistry` so scripts can compose other scenarios).
- **`flush`** (also in the `default` group): waits for the session's background work (collector events, artifact uploads, step events) to be sent — see [flush](#flush).

## Storage

Each scenario is stored as its own `<name>.json` file (carrying its `script` and/or step `body`, `setup` / `teardown` sections, `requiredPlatforms`, optional declared `params`, opaque `metadata`, and store-owned `createdAt` / `updatedAt` timestamps), under a per-scope directory:

- **Project scope** (default): `${WORKING_DIR}/.ironbee-devtools/scenarios/`
- **Global scope**: `~/.ironbee-devtools/scenarios/`
- `WORKING_DIR` defaults to `process.cwd()` and is configurable via env var.
- **`SCENARIOS_DIR`** overrides the directory: per-scenario files then live directly under it instead of the default `.ironbee-devtools/scenarios/`. A relative value resolves against the scope base (`WORKING_DIR` for project, the home dir for global); an absolute value is used as-is for either scope. Keep it relative (e.g. `SCENARIOS_DIR=.ironbee/scenarios`) so committed values work for teammates.
- **`<name>.cache.json`** is a sibling file holding every `llm-action` step's resolved realization, keyed by step name (`byStepName`). It is written by `scenario-run` (unless `persistCache` is `false`) and is meant to be committed alongside the scenario.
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

The six **CRUD** subcommands (`scenario-add`, `scenario-update`, `scenario-delete`, `scenario-list`, `scenario-search`, `scenario-recorded-actions`) are registered on **every platform's CLI** (browser, node, python, backend, android, ios, terminal), so the examples below work the same regardless of which `ironbee-*-devtools-cli` binary you call. Note that scenario *scripts* still run in each platform's own sandbox — the `page` binding is browser-only; on node/python/backend/android/ios/terminal only `callTool` is available inside the script.

From an MCP client, all seven tools are available directly under the flat names: `scenario-add`, `scenario-update`, `scenario-delete`, `scenario-list`, `scenario-search`, `scenario-recorded-actions`, `scenario-run`.

---

## Scenario shape: steps vs legacy script

A scenario must define **either** a legacy `script` string **or** a non-empty `body.steps` array (supplying neither is rejected at write time). When `body.steps` is present it is **authoritative** and the stored `script` is ignored at run time.

### Step kinds

| `type` | Required fields | What it does |
|--------|-----------------|--------------|
| `script` | `code` | Runs JS in the same sandbox as `execute`, with `callTool` / `console` / `sleep` / `args` / `ctx` / `assert` (no `page` binding — that is browser-only). |
| `tool-call` | `tool` | One tool call as data — `tool` + optional `input`, the light alternative to a script wrapping a single call. |
| `command` | `command` | Runs a host shell command **outside** the sandbox (build / migrate / seed). Gated by `SCENARIO_COMMAND_STEPS_ENABLE` (default `true`); with it off, a scenario containing a command step is refused before any step runs. |
| `llm-action` | `name`, `intent` | A natural-language intent the agent resolves; the run **pauses** and the realization is cached (see [Pause / resume](#pause--resume)). |
| `include` | `ref` | Expands another scenario's steps inline into this run (`args` for the ref's params, `as` for a ctx namespace). |
| `group` | `name`, `steps` | Reporting-only container (any kind, nestable). Flatten expands it away and stamps each leaf with its `groupPath` — no runtime semantics. |

Common optional fields on every kind: `name` (stable, unique within the scenario — **required** for `llm-action`, whose cache is keyed by it, and for `group`; absent elsewhere → the flatten index is used in reporting) and `description`.

Kind-specific extras:

- `tool-call`: `input` (values may carry `{{args.<path>}}` / `{{ctx.<path>}}` references resolved at run time — a whole-value reference preserves type, an embedded one stringifies, an unresolved one fails the step; the `tool` name itself is never templated), `assignTo` (store the output at `ctx[assignTo]` — without it the output is **not** kept, since tool outputs are routinely tens of KB).
- `command`: `assignTo` (stores `{stdout, stderr, exitCode, truncated?}`), `allowNonZeroExit` (default `false`). The command runs on the host shell (`/bin/sh -c`, `cmd /c` on Windows) from `WORKING_DIR`, with a **minimal env allow-list** (`PATH`, `HOME`, `LANG`, `LC_ALL`, `LC_CTYPE`, `TERM`, `TMPDIR`, `TZ`) so platform credentials never reach it, a per-stream cap of `MAX_COMMAND_OUTPUT_BYTES` (default 262144, sets `truncated`), and a best-effort secret scrubber over the captured output (bearer tokens, AWS keys, `*_TOKEN=`/`*_SECRET=`-shaped assignments, URL credentials). A spawn error or timeout returns a non-zero exit code rather than throwing.
- `include`: `args` (literal values or `{{args.x}}` from the parent), `as` (the included part's ctx reads/writes are rooted at `ctx[as]`).

### Lifecycle sections

`setup` and `teardown` are `{ steps: [...], whenReused?: "skip" | "run" }` sections bracketing the body:

- Only `script` and `command` steps are allowed (an `llm-action` would pause and could strand the cleanup; an `include` would ask the reuse question inside lifecycle). The `steps` array must be non-empty.
- `setup` runs before the body. Background a long-running process with its output **redirected** (`npm start > app.log 2>&1 &`) — an inherited stdout pipe keeps the step open until it times out.
- `teardown` runs after the body **however it ended**, does not fail fast (every step runs even if an earlier one failed), and a failure there is reported in `teardownErrors` without changing the run verdict.
- `whenReused` decides whether the section runs when the scenario is **reused** (spliced by `include`, or invoked by a nested `scenario-run`). Default `skip` — two scenarios that both want the app up would otherwise start it twice. Ignored on the entry scenario.

### Guards and limits

| Guard | Value | Meaning |
|-------|-------|---------|
| `requiredPlatforms` | (declared) | Platforms the scenario needs (`browser` / `backend` / `node` / `python` / `android` / `ios` / `terminal`). Checked **before any step, including setup**, so a scenario that cannot work on this server says so up front instead of failing mid-run with "tool not found". An included scenario's requirements are unioned in automatically. |
| `formatVersion` | (declared) | Step-schema version, a forward-compat guard. A value beyond what the build supports is rejected on write; a too-new file on disk is read raw and never rewritten. |
| `MAX_SCENARIO_STEPS` | 100 | Total flattened steps after include expansion. |
| `MAX_INCLUDE_DEPTH` | 10 | Include-expansion depth (cycle / fan-out guard). |
| `MAX_STEP_PATH_DEPTH` | 8 | One budget shared by `group` levels and `include` levels in a step's reporting path. |
| recursion depth | 5 | Nested `callTool('scenario-run', …)` depth. |
| `SCENARIO_PAUSE_TTL_MS` | 1800000 | How long a paused run is retained in memory. |
| `MAX_PAUSED_RUNS_PER_CONTEXT` | 20 | Paused runs kept per session (LRU beyond it). |

### Secrets in scenarios

A scenario's steps, script and `args` may carry `{{secret:NAME.FIELD}}` references (see [secrets](./secrets.md)): `scenario-add` / `scenario-update` / `scenario-run` store and pass them as text, and each is resolved per nested tool call, against that call's real destination. A `command` step is the exception: a shell is not a sink, so `scenario-run` fails before step 1 (`status: "failed"`, nothing run) when any `command` step of the run, setup and teardown included, carries a reference, and the teardown run at session end for a paused run skips such a step. A credential written into a script or into `args` as a literal stays in that `scenario-run`'s own record (and in the saved scenario file) — save the reference instead.

### The `assert` binding (script and cached llm-action steps)

Mechanical checks, available in scenario script steps only (**not** in `execute`). A hard failure throws (the step fails and the remaining steps skip); a soft failure is recorded and execution continues. Every call — pass or fail — is tallied into the response's `assertionSummary`.

`assert.equals(a, b, msg?)` (deep, order-insensitive on object keys), `assert.notEquals`, `assert.contains(haystack, needle, msg?)` (string `includes` / array deep-membership), `assert.matches(str, regex, msg?)`, `assert.exists(value, msg?)` (not null/undefined), `assert.truthy`, `assert.gte(a, b, msg?)`, `assert.lte`, `assert.fail(msg?)`. Every method is mirrored under `assert.soft.*` for record-and-continue behavior.

---

## scenario-add

Add a new scenario at the chosen scope.

```bash
ironbee-backend-devtools-cli default scenario-add \
  --name <name> \
  --description <description> \
  [--script <javascript>] \
  [--body <json>] \
  [--setup <json>] [--teardown <json>] \
  [--required-platforms <platform...>] \
  [--metadata <json>] \
  [--scope project|global]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--name` | string | Yes | - | Unique scenario name (used as the lookup key). |
| `--description` | string | Yes | - | What the scenario does. Used by `scenario-search` ranking. |
| `--script` | string | Conditional¹ | - | Legacy single-script form. Same sandbox as `execute`: `await callTool(name, input, returnOutput?)` (no `page` binding — that is browser-only). |
| `--body` | object | Conditional¹ | - | JSON: the scenario itself — `{"steps":[...]}` with at least one step. Authoritative when present (the legacy `script` is then ignored at run time). |
| `--setup` | object | No | - | JSON: `{"steps":[...],"whenReused":"skip"}` — steps run BEFORE the body (`script` / `command` only, non-empty). |
| `--teardown` | object | No | - | JSON: same shape as `--setup` — steps run AFTER the body however it ended. |
| `--required-platforms` | array | No | - | **Variadic** platform names (`--required-platforms browser backend`), checked before any step runs. |
| `--format-version` | number | No | - | Step-schema version (forward-compat guard). A value beyond what this build supports is rejected on write. |
| `--params` | array | No | - | Optional declared parameter contract (see [Declared params](#declared-params)). **Declare via MCP** — the auto-derived `--params` CLI flag is a variadic string and cannot carry the object-array shape. |
| `--metadata` | object | No | - | JSON: opaque free-form metadata, persisted and returned verbatim (devtools never interprets it), e.g. `'{"team":"checkout","tags":["smoke"]}'`. |
| `--scope` | enum | No | `project` | `project` (per-repo) or `global` (per-user). |

¹ At least one of `--script` or a non-empty `--body` must be supplied; supplying neither is rejected. `--body` / `--setup` / `--teardown` are `z.object(...)` fields, so — unlike `--params` — a single JSON flag carries their nested step arrays fine.

Declaring `params` is **opt-in**: a scenario with no `params` keeps fully-opaque `args` passthrough (unchanged behavior). An invalid declaration (empty or duplicate `name`) is rejected at write time, as is an invalid step (duplicate step name, unnamed `llm-action`, a lifecycle section holding a disallowed kind).

**Step-based example** (`--body` as one JSON flag):

```bash
ironbee-backend-devtools-cli default scenario-add \
  --name "order-pipeline" \
  --description "Place an order over HTTP, then verify the row and the downstream webhook" \
  --required-platforms backend \
  --setup '{"steps":[{"type":"command","name":"migrate","command":"npm run db:migrate"}]}' \
  --teardown '{"steps":[{"type":"command","name":"cleanup","command":"npm run db:reset"}]}' \
  --body '{"steps":[
    {"type":"tool-call","name":"place","tool":"request_http","input":{"method":"POST","url":"{{args.baseUrl}}/orders","body":{"kind":"json","value":{"sku":"ABC","qty":2}}},"assignTo":"order"},
    {"type":"llm-action","name":"resolve-payment-webhook","intent":"Trigger the payment webhook for the order just created and wait until it is acknowledged"},
    {"type":"script","name":"verify","code":"const r = await callTool(\"db_query\", { connection: \"main\", sql: \"SELECT status FROM orders WHERE sku = $1\", params: [\"ABC\"] }, true); assert.equals(r.rows[0].status, \"paid\");"}
  ]}'
```

---

## scenario-update

Update an existing scenario's description, script, body, lifecycle sections, required platforms, format version, params, and/or metadata. At least one updatable field must be supplied (a metadata-only update is valid).

```bash
ironbee-backend-devtools-cli default scenario-update \
  --name <name> \
  [--description <description>] \
  [--script <javascript>] \
  [--body <json>] [--setup <json>] [--teardown <json>] \
  [--required-platforms <platform...>] \
  [--metadata <json>] \
  [--scope project|global]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--name` | string | Yes | - | Name of the scenario to update. |
| `--description` | string | No | (unchanged) | New description. |
| `--script` | string | No | (unchanged) | New legacy script body. |
| `--body` | object | No | (unchanged) | JSON `{"steps":[...]}`. **Replaces** the stored body wholesale; omit to keep it. |
| `--setup` | object | No | (unchanged) | JSON lifecycle section. Replaces the stored one wholesale; omit to keep. |
| `--teardown` | object | No | (unchanged) | JSON lifecycle section. Replaces the stored one wholesale; omit to keep. |
| `--required-platforms` | array | No | (unchanged) | Variadic platform names. Replaces the stored list. |
| `--format-version` | number | No | (unchanged) | Step-schema version. |
| `--params` | array | No | (unchanged) | Declared parameter contract. **Wholesale replace**: a provided array replaces the stored one (that is how you reorder or drop an entry); omit to keep. **Declare via MCP** (the CLI `--params` flag is a variadic string, not JSON). |
| `--metadata` | object | No | (unchanged) | JSON **Merge Patch (RFC 7386)** — send only the keys that change: objects merge recursively, a `null` value DELETES that key, an array/scalar replaces it, omitted keys survive. Metadata is shared space (IronBee's `ironbee.*` keys beside your own), so patching is what keeps one writer from silently dropping another's. |

Updating the body **prunes** cache entries for `llm-action` steps that no longer exist (deleted or renamed), so a committed `<name>.cache.json` does not accumulate dead blobs.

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

List available scenarios. When `--scope` is omitted, both scopes are returned (project entries override global entries with the same name). Each result includes the scenario's `body` / `setup` / `teardown` / `requiredPlatforms` (when set), declared `params`, opaque `metadata`, and `createdAt` / `updatedAt` timestamps.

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

Search scenarios by name/description using the configured search strategy (`SEARCH_STRATEGY` env var, or `SCENARIO_SEARCH_STRATEGY` override — `SIMPLE` default, `FTS5` optional and native-module-free since it runs on Node's built-in `node:sqlite`; on an older runtime the engine falls back to `SIMPLE`). Results are ranked by relevance.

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

## scenario-recorded-actions

Return the platform tool calls made since the current `scenario-run` **llm-action pause** began — `[{seq, toolName, input}]` with `_metadata` stripped. Use it while resolving an `llm-action` to reconstruct a clean, deterministic cache script (drop exploration and failed attempts, keep order) instead of relying on memory.

```bash
ironbee-backend-devtools-cli default scenario-recorded-actions [--name <scenario>]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--name` | string | No | - | Advisory scenario name; the buffer itself is session-context-scoped, not per scenario. |

The buffer is filled at the MCP/daemon tool-callback layer, only while an `llm-action` pause is active, and only for **platform** calls — `scenario-*`, `execute` and this tool are never recorded. It resets at each pause and clears on resume or a new run. Cap: `MAX_RECORDED_ACTIONS` (default 200). Returns an empty list when no pause is active.

---

## scenario-run

Run a saved scenario by name. Steps run in order; script steps run inside the same VM as `execute` and share a mutable `ctx` object. Scenarios can compose other scenarios via `await callTool('scenario-run', { name: '...' })` (no pausing when nested — an unresolved `llm-action` there is a hard error). Max recursion depth: `5`. `scenario-run` is a **direct CLI subcommand on every platform** (under the `default` group); resolution order is project first, then global.

```bash
# CLI (direct subcommand)
ironbee-backend-devtools-cli default scenario-run --name order-verify

# Custom timeout (raise the CLI's --timeout above it)
ironbee-backend-devtools-cli --timeout 70000 default scenario-run --name order-verify --timeout-ms 60000

# Parameterize with an `args` object the scenario reads via the `args` binding
ironbee-backend-devtools-cli default scenario-run --name order-verify --args '{"baseUrl":"https://staging.example.com"}'

# Parameterize with repeatable --param key=value (coerced to declared param types, merged over --args)
ironbee-backend-devtools-cli default scenario-run --name search-flights --param origin=JFK --param count=3

# Pause after every step (inspect ctx between steps)
ironbee-backend-devtools-cli default scenario-run --name order-pipeline --step-by-step

# Re-resolve every llm-action instead of replaying its cache
ironbee-backend-devtools-cli default scenario-run --name order-pipeline --refresh true

# Re-resolve one named llm-action only
ironbee-backend-devtools-cli default scenario-run --name order-pipeline --refresh '["resolve-payment-webhook"]'
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--name` | string | Yes | - | Scenario to run. Resolved project-first, then global. |
| `--args` | object | No | `{}` | JSON parameterization exposed to script steps as the `args` binding. When the scenario declares `params`, it is validated against them (defaults applied, required enforced, declared types shallow-checked); otherwise passed through opaquely. **Latched at fresh-run start — ignored on resume.** |
| `--param` | array | No | - | CLI ergonomics: **repeatable** `key=value` pairs. Each value is coerced to the matching declared param's `type` and merged over `args` (`param` overrides `args` per key). `--param origin=JFK --param count=3`. A malformed pair (no `=`) or a coercion failure rejects the run before any step. |
| `--timeout-ms` | number | No | `30000` | Wall-clock timeout for the whole run, in ms. The CLI stops waiting after its global `--timeout` (default `30000`, `0` = no limit), whose clock starts first: keep it above the `--timeout-ms` in force, the default included (e.g. `--timeout 40000` for a 30000 wait). |
| `--resume` | boolean | No | `false` | Continue this scenario's paused run **in this session**, from the pending step. Switch only — pass the flag to send `true`. |
| `--resume-output` | any | No | - | The completed `llm-action`'s output. JSON-parsed with a raw-string fallback: a plain object (or a JSON-object string) is shallow-merged into `ctx`; anything else lands at `ctx._resume`. |
| `--cache` | object | No | - | JSON: freeze the just-resolved `llm-action`'s realization — `{"script":"…","resolvedCommit":"…","coveredPaths":["src/x.ts"],"resolvedAt":"…"}`. Only `script` is required. |
| `--step-by-step` | boolean | No | `false` | Pause after **every** step, not just `llm-action` steps. Switch only. |
| `--refresh` | boolean\|array | No | `false` | Ignore cache: `--refresh true` for every `llm-action`, `--refresh '["name","other"]'` for matching source names. Single JSON-parsed value, **not** a variadic list. |
| `--persist-cache` | boolean | No | `true` | Write the authored cache to `<name>.cache.json`. Switch only — passing it sends `true`; **there is no `--no-persist-cache`**, so to skip the write call via MCP / `run execute` with `persistCache: false`. |

There is **no `--scope` flag** on `scenario-run` — resolution is always project-first then global.

### Run response

The response mirrors `execute` plus scenario fields: `scenarioName` (always), `params` (the resolved scenario's declared params, when any), `metadata` (the resolved scenario's opaque metadata, verbatim), `toolCalls` (the ordered nested `callTool` invocations of **this** response — `output` present only where `callTool(..., true)` was used; composite `scenario-run` calls expose the inner run under `children`; `failed: true` marks a call that threw), `logs`, an optional `result`, and on failure `error` / `failedTool`. An args/param validation failure returns the `params` + `metadata` shape with an `error` and no `toolCalls`, without running a step.

Step-based runs add:

| Field | Meaning |
|-------|---------|
| `status` | `completed` \| `paused` \| `failed`. |
| `steps` | The full **roster**: every step in order with `index`, `name`, `qualifiedId`, `type`, `phase` (`setup`/`body`/`teardown`), `groupPath`, and `status` (`ok`/`failed`/`skipped`/`pending`/`not-started`). |
| `completedSteps` | Per-step outcomes: `status`, `source` (`cache` \| `live`), `result`, `toolCalls`, `logs`, `assertions`, `error`. |
| `ctxSnapshot` | The shared `ctx` object as of this response (trimmed for size). |
| `assertionSummary` / `verdict` | Cumulative `{passed, failed, softFailed}` and `pass` \| `fail` \| `soft-fail`. |
| `progress` | `{total, completedCount, currentIndex}` over the flattened step list. |
| `pendingStep` | Present when `status: "paused"` — the step being waited on (see below). |
| `groups` | Group labels (`phase`, `groupPath`, `description`) carried once instead of per descendant. |
| `teardownErrors` | Why teardown steps failed, if any did — deliberately separate from `error`, since failed cleanup does not fail the scenario. |
| `stepEvents` / `activeSteps` / `runId` | Step-timeline delta (`start`/`end` transitions since the last response), the absolute open-step stack, and the per-execution run id (stable across pauses/resumes). Each lifecycle phase's steps hang under a synthetic phase root step named `<setup>` / `<main>` / `<teardown>` — the only parentless steps of a run. Top-level step runs only. |
| `recordings` | Screen-recording file paths, on the terminal response of a recorded run. Recording is switched on by the orchestrator via `_metadata.recordScenarioRun`, not by a CLI flag; it starts lazily on the first call into a recording-capable platform and spans the agent's `llm-action` work in between. |

A step's `qualifiedId` is its reporting path — group and include levels joined, with lifecycle steps prefixed by their phase (`setup/boot/db-up`).

### Pause / resume

An `llm-action` step (or any step when `--step-by-step` is set) makes the run **pause** instead of finishing:

1. The response comes back with `status: "paused"`, a `pendingStep` (`index`, `name`, `qualifiedId`, `type`, `intent`, `reason: "llm-action" | "step-by-step"`, optional `ctxPath`) and a `ctxSnapshot`.
2. The agent performs the intent with its own tools. `scenario-recorded-actions` returns exactly what it called, in order.
3. The agent calls `scenario-run` again with `--resume` (plus `--resume-output` for anything the next steps need in `ctx`, and `--cache` to freeze the realization) to continue from that step.

The paused run lives in the **session**, keyed by scenario name and scope; `--args` is latched at the fresh-run start and ignored on resume. From the CLI that means the resume call must hit the same session as the run that paused — pass the same `--session-id` on both (omitting it on both also works: the daemon then uses its `#default` session). Paused runs expire after `SCENARIO_PAUSE_TTL_MS` (default 30 min) and are capped at `MAX_PAUSED_RUNS_PER_CONTEXT` (default 20, LRU). Nested runs never pause — an unresolved `llm-action` inside a composed scenario is a hard error.

### Cache, warm replay and self-heal

Once an `llm-action` is resolved, its realization script is stored in the sibling `<name>.cache.json` under `byStepName[<step name>]`. Later runs replay it **warm** (deterministically, no pause) and mark `source: "cache"` on the step result.

- A warm replay that **fails** rolls `ctx` back, marks the entry `broken`, and pauses again for re-authoring — `pendingStep` then carries `healReason` (assertion failure / failing tool / raw error) and `priorCacheScript` so the agent can repair rather than start over.
- `--refresh` skips the cache on purpose (`true` for all, or a list of step names).
- `--persist-cache` controls whether the authored script is written to disk; the run still uses it in memory either way.
- Cache entries also round-trip opaque staleness fields (`resolvedCommit`, `coveredPaths`, `stale`) that devtools never interprets — they belong to the calling CLI.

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
2. For each declared param: apply its `default` when the key is absent; a `required` param with no value and no default **rejects the run** (`error`, nothing runs); a present value with a declared `type` is **shallow kind-checked** (mismatch rejects).
3. The resolved bag is exposed to script steps as `args`, and is what `{{args.<path>}}` references in `tool-call` inputs resolve against.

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

## flush

Wait until this session's async background work — collector events, artifact uploads (screenshots, recordings), scenario step events — has settled. Call it before ending a run or handing off, so everything reported has actually been sent. An instant no-op when nothing is pending. Like the scenario tools it lives in the `default` group (MCP name `flush`) and is registered on every platform CLI.

```bash
ironbee-backend-devtools-cli default flush [--timeout-ms <ms>]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--timeout-ms` | number | No | `30000` | Max total time to wait before giving up (0-600000). The CLI stops waiting after its global `--timeout` (default `30000`, `0` = no limit), whose clock starts first: keep it above the `--timeout-ms` in force, the default included (e.g. `--timeout 40000` for a 30000 wait). |

Returns `{ waited, durationMs, timedOut }`: how many background tasks were in flight, the time actually spent waiting, and whether the timeout hit while work was still pending.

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

# Resolve a paused llm-action: inspect what was called, then resume and freeze the realization
ironbee-backend-devtools-cli default scenario-recorded-actions --name order-pipeline
ironbee-backend-devtools-cli default scenario-run --name order-pipeline --resume \
  --resume-output '{"webhookId":"wh_1001"}' \
  --cache '{"script":"await callTool(\"request_http\", { method: \"POST\", url: \"https://api.example.com/webhooks/payment\", body: { kind: \"json\", value: { orderSku: \"ABC\" } } });"}'

# Compose: call one scenario from inside another (inside a script step or the --script body)
# await callTool('scenario-run', { name: 'order-verify' });
```
