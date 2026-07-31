# CLI / Ref / Skill Check Plan (MCP Tool Flags)

CLI flags are derived from MCP `inputSchema` keys via **camelCase → kebab-case** (e.g. `delayMs` → `--delay-ms`). Object/record params become a single JSON-valued flag (`--metadata '{...}'`). Array params render as a **variadic** flag (`--flag <value...>`, repeated/space-separated tokens, no per-element JSON parsing) — so arrays of scalars work as repeated tokens, but arrays-of-objects (e.g. scenario-add `--params`) effectively cannot be set from the CLI and are declared via MCP. (Most ref tables below were written treating array flags as single JSON; that is a known simplification — the authoritative behavior is variadic. The scenario rows in §1 are documented correctly.)

---

## 1. Browser tools: Tool → Allowed CLI flags

| Category | Tool (CLI subcommand) | Allowed flags (--kebab-case) |
|----------|------------------------|------------------------------|
| **content** | take-screenshot | `output-path`, `name`, `selector`, `full-page`, `type`, `quality`, `include-base64`, `annotate`, `annotate-content`, `annotate-cursor-interactive` |
| **content** | save-as-pdf | `output-path`, `name`, `format`, `print-background`, `margin` (object) |
| **content** | get-as-text | `selector`, `max-length` |
| **content** | get-as-html | `selector`, `remove-scripts`, `remove-comments`, `remove-styles`, `remove-meta`, `clean-html`, `minify`, `max-length` |
| **content** | start-recording | `output-dir`, `name` |
| **content** | stop-recording | (none) |
| **navigation** | go-to | `url`, `timeout`, `wait-until`, `wait-for-navigation`, `wait-for-timeout-ms`, `include-snapshot`, `snapshot-options` (object), `include-screenshot`, `screenshot-options` (object) |
| **navigation** | go-back-or-forward | `direction`, `timeout`, `wait-until`, `wait-for-navigation`, `wait-for-timeout-ms`, `include-snapshot`, `snapshot-options` (object), `include-screenshot`, `screenshot-options` (object) |
| **navigation** | reload | `timeout`, `wait-until`, `wait-for-navigation`, `wait-for-timeout-ms`, `include-snapshot`, `snapshot-options` (object), `include-screenshot`, `screenshot-options` (object) |
| **interaction** | click | `selector`, `timeout-ms`, `wait-for-navigation`, `wait-for-timeout-ms` |
| **interaction** | hover | `selector`, `timeout-ms` |
| **interaction** | select | `selector`, `value`, `timeout-ms` |
| **interaction** | fill | `selector`, `value`, `timeout-ms` |
| **interaction** | scroll | `mode`, `selector`, `dx`, `dy`, `x`, `y`, `behavior` |
| **interaction** | resize-viewport | `width`, `height` |
| **interaction** | resize-window | `width`, `height`, `state` |
| **interaction** | press-key | `key`, `selector`, `hold-ms`, `repeat`, `repeat-interval-ms`, `timeout-ms` |
| **interaction** | drag | `source-selector`, `target-selector`, `timeout-ms` |
| **sync** | wait-for-network-idle | `timeout-ms`, `idle-time-ms`, `max-connections`, `poll-interval-ms` |
| **stub** | intercept-http-request | `pattern`, `modifications`, `delay-ms`, `times` |
| **stub** | mock-http-response | `pattern`, `response`, `delay-ms`, `times`, `chance` (+ shortcuts: `status`, `headers`, `body`) |
| **stub** | list | (none) |
| **stub** | clear | `stub-id` |
| **o11y** | get-web-vitals | `wait-ms`, `include-debug` |
| **o11y** | get-console-messages | `type`, `search`, `timestamp`, `sequence-number`, `limit` (object) |
| **o11y** | get-http-requests | `resource-type`, `status` (object), `ok`, `timestamp`, `sequence-number`, `limit` (object), `include-request-headers`, `include-response-headers`, `include-response-body` |
| **o11y** | set-trace-context | `trace-id`, `trace-state` |
| **o11y** | get-trace-context | (none) |
| **o11y** | new-trace-id | (none) |
| **o11y** | get-trace | `trace-id`, `detail`, `service-name`, `status`, `min-duration-ms`, `limit` (number), `offset`, `wait-ms` |
| **o11y** | get-session-traces | `session-id`, `activity-id`, `verification-id`, `detail`, `service-name`, `status`, `min-duration-ms`, `limit` (number), `offset`, `wait-ms` |
| **a11y** | take-aria-snapshot | `selector`, `interactive-only`, `max-depth`, `compact`, `cursor-interactive` |
| **a11y** | take-ax-tree-snapshot | `roles`, `include-styles`, `include-runtime-visual`, `check-occlusion`, `only-visible`, `only-in-viewport`, `text-preview-max-length`, `style-properties` |
| **debug** | put-tracepoint | `url-pattern`, `line-number`, `column-number`, `condition`, `hit-condition` |
| **debug** | put-logpoint | `url-pattern`, `line-number`, `log-expression`, `column-number`, `condition`, `hit-condition` |
| **debug** | put-exceptionpoint | `state` |
| **debug** | get-probe-snapshots | `types`, `probe-id`, `from-sequence`, `limit` (number), `max-call-stack-depth`, `include-scopes`, `max-variables-per-scope` |
| **debug** | clear-probe-snapshots | `types`, `probe-id` |
| **debug** | list-probes | `types` |
| **debug** | remove-probe | `type`, `id` |
| **debug** | clear-probes | `types` |
| **debug** | add-watch | `expression` |
| **debug** | status | (none) |
| **debug** | resolve-source-location | `url`, `line`, `column` |
| **react** | get-component-for-element | `selector`, `x`, `y`, `max-stack-depth`, `include-props-preview`, `max-props-preview-chars` |
| **react** | get-element-for-component | `anchor-selector`, `anchor-x`, `anchor-y`, `component-name`, `match-strategy`, `file-name-hint`, `line-number`, `max-elements`, `only-visible`, `only-in-viewport`, `text-preview-max-length`, `max-matches` |
| **figma** | compare-page-with-design | `figma-file-key`, `figma-node-id`, `selector`, `full-page`, `figma-scale`, `figma-format`, `weights` (object), `mssim-mode`, `max-dim`, `jpeg-quality` |
| **run** | execute | `code`, `file`, `timeout-ms` |
| **default** | scenario-add | `name`, `description`, `script`, `body` (object), `setup` (object), `teardown` (object), `required-platforms` (array — variadic), `format-version` (number), `params` (array — declare via MCP, see note), `metadata` (object), `scope` |
| **default** | scenario-update | `name`, `description`, `script`, `body` (object), `setup` (object), `teardown` (object), `required-platforms` (array — variadic), `format-version` (number), `params` (array — declare via MCP, see note), `metadata` (object), `scope` |
| **default** | scenario-delete | `name`, `scope` |
| **default** | scenario-list | `scope`, `metadata-match` (object) |
| **default** | scenario-search | `query`, `limit` (number), `metadata-match` (object) |
| **default** | scenario-recorded-actions | `name` |
| **default** | scenario-run | `name`, `args` (object), `param` (repeatable `--param key=value`, see note), `timeout-ms`, `resume`, `resume-output` (any — JSON-parsed, else raw string), `cache` (object), `step-by-step`, `refresh` (boolean-or-array — JSON-parsed, else raw string), `persist-cache` |
| **jira** | get-issue | `key`, `fields` (array — variadic field ids/names) |
| **jira** | search-issues | `jql`, `max-results` |
| **jira** | list-transitions | `key` |
| **jira** | download-attachment | `key`, `attachment-id`, `filename`, `output-path` |
| **jira** | add-comment | `key`, `body` |
| **jira** | attach-file | `key`, `path`, `filename` |
| **jira** | create-issue | `project`, `issue-type`, `summary`, `description`, `fields` (object) |
| **jira** | update-issue | `key`, `summary`, `labels` (array — variadic), `assignee`, `fields` (object) |
| **jira** | transition-issue | `key`, `transition`, `comment`, `fields` (object) |
| **jira** | link-issue | `inward-key`, `outward-key`, `link-type` |
| **jira** | report-verification | `key`, `result`, `report`, `artifacts` (array — variadic paths), `transition`, `create-bug`, `bug-project`, `bug-issue-type`, `link-type` |
| **linear** | get-issue | `key` |
| **linear** | search-issues | `filter` (object), `max-results`, `after` |
| **linear** | list-states | `team`, `key` |
| **linear** | download-attachment | `key`, `attachment-id`, `filename`, `output-path` |
| **linear** | add-comment | `key`, `body` |
| **linear** | attach-file | `key`, `path`, `filename` |
| **linear** | create-issue | `team`, `summary`, `description`, `labels` (array — variadic), `assignee`, `priority` |
| **linear** | update-issue | `key`, `summary`, `description`, `labels` (array — variadic), `assignee`, `priority` |
| **linear** | set-state | `key`, `state`, `comment` |
| **linear** | link-issue | `inward-key`, `outward-key`, `link-type` |
| **linear** | report-verification | `key`, `result`, `report`, `artifacts` (array — variadic paths), `state`, `create-bug`, `bug-team`, `bug-label`, `link-type` |

Scenarios are platform-agnostic shared tools — flat names like `scenario-add` (no `domain_` prefix), so the CLI exposes them under the auto-generated `default` group. **The full scenario surface (the 6-tool CRUD set + `scenario-run`) is registered on ALL six platforms** (browser, node, python, backend, android, terminal). The **CRUD set** (`scenario-add`, `scenario-update`, `scenario-delete`, `scenario-list`, `scenario-search`, `scenario-recorded-actions`) is added to every platform's `tools` array (each platform's `tools/index.ts` spreads `tools/scenario`). **`scenario-run`** is appended separately via `withSharedCliTools` (`src/cli/utils.ts`) because it is constructed with a `ToolRegistry` (so scripts can compose other scenarios) and thus is not in the platform `tools` arrays. Invoke any of them as `<binary> default <scenario-tool> [...]`.

- **`params` (scenario-add / scenario-update) is declare-via-MCP in practice.** The field is an array of param objects (`name` + optional `description`/`type`/`default`/`example`/`required`); each declared param documents an `args` key, supplies a default, and is shallow-validated by `scenario-run`. Its auto-derived CLI flag `--params` is a **variadic string** flag (arrays render as `--params <value...>` with no per-element JSON parsing), so it cannot carry the object-array shape — declare `params` over MCP, or via `run execute` calling `scenario-add`. On update a provided `params` array replaces the stored one **wholesale** (that is how you reorder or drop an entry); omit to keep. This deliberately differs from `metadata`, which is merge-patched.
- **`metadata` (scenario-update) is a JSON Merge Patch (RFC 7386), not a wholesale replace.** Send only the keys that change: objects merge recursively, a `null` value DELETES that key, an array/scalar replaces it, and omitted keys survive. (On `scenario-add` it is simply stored verbatim.)
- **`body` / `setup` / `teardown` are single JSON-object flags** — `--body '{"steps":[...]}'`, `--setup '{"steps":[...],"whenReused":"skip"}'`. They are `z.object(...)`, so unlike `params` they DO carry their nested arrays through one JSON flag and are settable from the CLI. `--required-platforms` is a **variadic scalar array** (`--required-platforms browser backend`), `--format-version` a number.
- **`script` is no longer required on `scenario-add`.** A scenario must define EITHER `script` (legacy single-script form) OR a non-empty `body.steps`; supplying neither is rejected. When `body.steps` is present it is authoritative and `script` is ignored at run time.
- **`param` (scenario-run) is the one explicitly-variadic `key=value` flag.** Repeatable `--param key=value`; each value is coerced to the matching declared param's `type` and merged over `args` (`param` overrides `args` per key). This is NOT a JSON-array flag — `--param origin=JFK --param count=3`, not `--param '[...]'`. Use it from the CLI to avoid hand-writing `--args` JSON.
- **`scenario-run` pause/resume flags.** `--resume`, `--step-by-step`, `--persist-cache` are `z.boolean().optional()` switches (pass the flag alone to send `true`; **no `--no-` variants** — `persistCache` defaults to `true` server-side, so to send `false` call via MCP / `run execute`). `--resume-output` is `z.any()` and `--refresh` a `boolean | string[]` union: both render as `--flag <value>` whose argument is JSON-parsed with a raw-string fallback (`--refresh true`, `--refresh '["fill-form"]'`). `--cache` is a single JSON object (`{"script":"…","resolvedCommit":"…","coveredPaths":[…],"resolvedAt":"…"}`).
- **`scenario-recorded-actions`** takes only `--name` (advisory; the buffer is session-context-scoped). It returns the platform tool calls made since the current `llm-action` pause began — `scenario-*` / `execute` calls are never recorded. Buffer cap: `MAX_RECORDED_ACTIONS` (default 200).

**The two `o11y` trace-READ tools (`get-trace`, `get-session-traces`) are shared tools that are NOT gated on `isTraceSupported`.** They read spans back from the IronBee platform API over HTTP (`GET /v1/traces/:traceId`, `GET /v1/traces/sessions/:sessionId[/activities/:id[/verifications/:id]]`) and touch no platform machinery, so `traceToolsFor()` appends them on **all six platforms — terminal included** (§6), subject only to the `o11y` domain filter. Flags are identical everywhere. Notes:

- Both share the paging/shaping flags: `--detail` (`summary` default | `attributes` | `full`), `--service-name` (case-insensitive contains), `--status` (`all` default | `error`), `--min-duration-ms`, `--limit` (1–1000, server default 1000), `--offset`, `--wait-ms` (0–120000, default 0 — polls once a second while nothing is found, because spans are ingested asynchronously).
- `get-trace --trace-id` defaults to the correlated trace (`_metadata.traceId`), then the session pin; a 32-hex id is required when neither exists. `get-session-traces` defaults its ids to `_metadata.sessionId` / `activityId` / `verificationId`; `--verification-id` requires `--activity-id`.
- **`get-session-traces --session-id` shares its name with the CLI global `--session-id`.** Commander resolves a flag against the nearest ancestor that defines it, so `registerToolCommands` copies a user-typed global back into the tool input when the tool declares that field and did not receive it — `<binary> o11y get-session-traces --session-id <uuid>` therefore sets BOTH the daemon session and the tool's argument. Only values the user actually typed are copied (`getOptionValueSource`), so a global's default (e.g. `--port`) never leaks into a same-named tool field. The same recovery applies to any tool field colliding with a global (`--timeout`, `--port`, `--json`, `--quiet`, `--verbose`).
- These tools need an IronBee platform credential (`SERVICE_OAUTH_TOKEN` personal access token, or `SERVICE_API_KEY` shared account key; deprecated spellings `COLLECTOR_OAUTH_TOKEN` / `COLLECTOR_API_KEY` still work as fallbacks). They are **registered regardless** — a missing credential is a call-time error, not a missing subcommand. Endpoint: `API_URL`, else derived from an explicitly configured `COLLECTOR_URL` (`collector.X` → `api.X`), else `https://api.service.<SERVICE_DOMAIN>` (`SERVICE_DOMAIN` default `ironbee.ai`).
- Output (both): `count`, `hasMore`, `nextOffset` (only when `hasMore`), `services[]` (`name`/`spanCount`/`errorCount`), `errorCount`, `spans[]` (flat, ordered by start time — rebuild the tree via `parentSpanId`), plus the echoed scope (`traceId`, or `sessionId` + optional `activityId`/`verificationId`).

**`args` is MCP-only for `execute`.** The `execute` tool accepts an `args` object (exposed as the `args` binding), but the CLI `run execute` command registers only `--code`, `--file`, `--timeout-ms` — there is **no `--args` flag**. `scenario-run` forwards `args` when called via `callTool`. Do NOT document `--args` as a CLI flag on any platform's `run execute`.

**The three `o11y` trace-PIN tools (`new-trace-id`, `get-trace-context`, `set-trace-context`) are platform-agnostic shared tools** — like `execute` / `scenario`, they live in upstream `src/tools/o11y/` and are registered centrally (mcp-server / daemon-server / the CLI via `withSharedCliTools`), gated by `PlatformInfo.isTraceSupported` (browser / backend / android / node / python = true; **terminal = false**) **plus** the `o11y` domain filter. So they ARE CLI subcommands on the five trace-supporting platforms (§1 / §2 / §3 / §4 / §5) and absent on terminal (§6); their CLI flags (`--trace-id`, `--trace-state`; none for get/new) are **identical** across the five platforms (the trace *effect* is platform-specific: browser = OTEL page injection, backend = `traceparent` header on issued requests, android = Frida OkHttp hook, node / python = the in-process outbound-HTTP capture agent injects `traceparent` on egress). Output schemas are unified: `new-trace-id` → `{ traceId }`; `get-trace-context` / `set-trace-context` → `{ traceId?, traceState? }` (each present only when pinned — **no `pinned` flag, no `cleared` map**; `set` returns the post-set pin read back). Compose (MCP-only meta-platform, no CLI binary) gates on the OR of its sub-platforms — out of scope for these CLI skills. Only the PIN trio is `isTraceSupported`-gated; the READ pair above is not.

**Compose namespaces the shared tools under `ibdt_`.** In `PLATFORM=compose` (MCP-only, still no CLI binary) every tool is prefixed: platform tools keep their per-platform prefix (`bdt_`, `bedt_`, `ndt_`, `pdt_`, `adt_`, `tdt_`) and the shared, platform-agnostic ones (`execute`, `scenario-*`, `jira_*`, `linear_*`, `o11y_*`) now take the common prefix `ibdt_` (`ibdt_execute`, `ibdt_scenario-run`, `ibdt_jira_get-issue`) — they used to be exposed unprefixed. This affects MCP call names only; single-platform CLIs and MCP servers are unchanged, so no CLI skill documents `ibdt_`.

**The `jira` and `linear` issue-tracker domains are platform-agnostic shared tools** — like `execute` / `scenario` / the trace tools, they live in upstream `src/tools/{jira,linear}/` and are registered centrally (mcp-server / daemon-server / the CLI via `withSharedCliTools`), so they are CLI subcommands (`<binary> jira <tool>` / `<binary> linear <tool>`) on **all six platforms** with **identical flags everywhere** — the tables above are authoritative for §2–§6 too. Unlike the trace tools they are NOT trace-gated (terminal gets them as well); instead each domain is **credential-gated**:

- `jira` registers only when `JIRA_BASE_URL` plus either Cloud creds (`JIRA_EMAIL` + `JIRA_API_TOKEN`) or a Server/DC `JIRA_PAT` are set. `JIRA_DEPLOYMENT` (`cloud`|`server`) is inferred from the host (`*.atlassian.net` / `*.jira.com` → cloud) unless explicit. `JIRA_DEFAULT_PROJECT` backs `create-issue --project`.
- `linear` registers only when `LINEAR_API_KEY` is set (`LINEAR_OAUTH=true` sends it as `Bearer`; `LINEAR_BASE_URL` defaults to the public GraphQL endpoint). `LINEAR_DEFAULT_TEAM` backs `create-issue --team`.
- Writes are a **second opt-in**: with `JIRA_WRITE_ENABLED` / `LINEAR_WRITE_ENABLED` unset (default `false`) only the four read-only **intake** tools (`get-issue`, `search-issues`, `list-transitions`/`list-states`, `download-attachment`) register; the **evidence** (`add-comment`, `attach-file`), **outcome** (`create-issue`, `update-issue`, `transition-issue`/`set-state`, `link-issue`) and **report** (`report-verification`) tools appear only when it is `true`. No creds ⇒ the `jira` / `linear` CLI subcommand group does not exist at all.

Jira/Linear flag-shape notes (both domains, all six platforms):
- `--fields` on `create-issue` / `update-issue` / `transition-issue` is a **single JSON object** flag (raw Jira field payload). `jira get-issue --fields` is a DIFFERENT param: a **variadic string array** of field ids/names (`--fields customfield_10010 duedate`) — never JSON.
- `--artifacts` (report-verification) and `--labels` (linear create/update, jira update) are **variadic** arrays of scalars — repeated/space-separated tokens, not JSON arrays.
- `--create-bug` is a `z.boolean().optional()` switch — pass the flag alone to send `true`; no `--no-create-bug`.
- `--result` is enum `pass` | `fail`. Defaults: jira `--bug-issue-type` `Bug`, jira report `--link-type` `Relates`; linear `--bug-label` `bug`, linear `--link-type` enum `blocks`|`related`|`duplicate` default `related` (jira `link-issue --link-type` is a **required free-string** Jira link-type name, e.g. `Blocks`, `Relates`).
- Model divergences: linear has **no JQL** (`search-issues --filter` is a JSON object with shorthands `team`/`state`/`assignee`/`query` or a raw `IssueFilter`), **no issue types** (`create-issue` takes `--team` + `--labels`, not `--project` + `--issue-type`), **no transitions** (`set-state` reaches any team state; `list-states` takes `--team` or `--key`), **no `--priority` on jira** (0–4 int is linear-only).

**Browser HTTP capture redaction (output-shaping, not flags):** `o11y get-http-requests` redacts sensitive headers (`BROWSER_HTTP_HEADERS_REDACT`, default `authorization,cookie,x-api-key`) from included request/response headers and well-known secret keys (`BROWSER_HTTP_BODY_REDACT_KEYS`) recursively from included JSON bodies; bodies are truncated to `BROWSER_HTTP_CAPTURE_BODY_MAX_BYTES` (default 262144). Buffer cap: `BROWSER_HTTP_CAPTURE_BUFFER_SIZE` (legacy fallback `BROWSER_HTTP_REQUESTS_BUFFER_SIZE`).

---

## 2. Node tools: Tool → Allowed CLI flags

| Category | Tool (CLI subcommand) | Allowed flags |
|----------|------------------------|---------------|
| **debug** | connect | `pid`, `process-name`, `container-id`, `container-name`, `host`, `inspector-port`, `ws-url` |
| **debug** | disconnect | (none) |
| **debug** | status | (none) |
| **debug** | put-tracepoint | `url-pattern`, `line-number`, `column-number`, `condition`, `hit-condition` |
| **debug** | put-logpoint | `url-pattern`, `line-number`, `column-number`, `log-expression`, `condition`, `hit-condition` |
| **debug** | put-exceptionpoint | `state` |
| **debug** | get-probe-snapshots | `types`, `probe-id`, `from-sequence`, `limit` (number), `max-call-stack-depth`, `include-scopes`, `max-variables-per-scope` |
| **debug** | clear-probe-snapshots | `types`, `probe-id` |
| **debug** | list-probes | `types` |
| **debug** | remove-probe | `type`, `id` |
| **debug** | clear-probes | `types` |
| **debug** | add-watch | `expression` |
| **debug** | get-logs | `type`, `search`, `timestamp`, `sequence-number`, `limit` (object) |
| **debug** | resolve-source-location | `url`, `line`, `column` |
| **o11y** | get-http-requests | `url-pattern`, `method`, `status`, `limit`, `include-headers`, `include-bodies`, `drain` |
| **o11y** | clear-http-requests | (none) |
| **o11y** | new-trace-id | (none) |
| **o11y** | set-trace-context | `trace-id`, `trace-state` |
| **o11y** | get-trace-context | (none) |
| **o11y** | get-trace | (see §1 — identical on all six platforms) |
| **o11y** | get-session-traces | (see §1 — identical on all six platforms) |
| **run** | execute | `code`, `file`, `timeout-ms` |
| **default** | scenario-{add,update,delete,list,search,recorded-actions} | (see §1) |
| **default** | scenario-run | (see §1 — `name`, `args`, `param`, `timeout-ms`, `resume`, `resume-output`, `cache`, `step-by-step`, `refresh`, `persist-cache`) |
| **jira** | (11 shared tracker tools) | (see §1 — identical on all six platforms; creds-gated) |
| **linear** | (11 shared tracker tools) | (see §1 — identical on all six platforms; creds-gated) |

Note: the node CLI registers the **full scenario surface** (CRUD + `scenario-run`) — the CRUD tools via its `tools/index.ts` spreading `tools/scenario`, and `scenario-run` via `withSharedCliTools`. See §1 for the shared scenario flag tables.

**Node-specific notes:**
- The `o11y` capture tools require an active `debug connect` first (they share the one inspector attachment); the trace tools work without it (the pin is stored session-side and applied when the agent installs).
- `o11y get-http-requests` uses `--url-pattern` (glob) and a scalar `--status` (single status code) — NOT the browser o11y `--status` object (`{min,max}`). Same shape as android §5.
- `--drain`, `--include-headers`, `--include-bodies` are `.default(false)` switches — no `--no-` variants; they send `true` when passed.
- Capture is **forward-looking**: the agent installs on the first `o11y get-http-requests` call (or on `set-trace-context` while connected); traffic before install is not captured.

---

## 3. Python tools: Tool → Allowed CLI flags

Python platform — binary `ironbee-python-devtools-cli` (`PLATFORM=python`). Attaches to a running Python process via **debugpy** over the Debug Adapter Protocol (DAP); the target's Python environment must have `debugpy` installed. Domains: `debug`, `o11y`. The python CLI registers the shared `run execute` and the **full scenario surface** under the `default` group: the CRUD set `scenario-{add,update,delete,list,search,recorded-actions}` (see §1) plus a direct `default scenario-run` subcommand (see §1 for its full flag set). It also registers the creds-gated shared `jira` / `linear` tracker domains (see §1).

| Category | Tool (CLI subcommand) | Allowed flags |
|----------|------------------------|---------------|
| **debug** | connect | `host`, `debugpy-port`, `pid`, `process-name`, `container-id`, `container-name`, `python-path`, `just-my-code` |
| **debug** | disconnect | (none) |
| **debug** | status | (none) |
| **debug** | put-tracepoint | `file`, `line`, `column`, `condition`, `hit-condition` |
| **debug** | put-logpoint | `file`, `line`, `column`, `log-expression`, `condition`, `hit-condition` |
| **debug** | put-exceptionpoint | `state` |
| **debug** | get-probe-snapshots | `types`, `probe-id`, `from-sequence`, `limit` (number), `max-call-stack-depth`, `include-scopes`, `max-variables-per-scope` |
| **debug** | clear-probe-snapshots | `types`, `probe-id` |
| **debug** | list-probes | `types` |
| **debug** | remove-probe | `type`, `id` |
| **debug** | clear-probes | `types` |
| **debug** | add-watch | `expression` |
| **debug** | get-logs | `type`, `search`, `timestamp`, `sequence-number`, `limit` (object) |
| **debug** | dump-threads | `include-locals`, `timeout-ms` |
| **o11y** | get-http-requests | `url-pattern`, `method`, `status`, `limit`, `include-headers`, `include-bodies`, `drain` |
| **o11y** | clear-http-requests | (none) |
| **o11y** | new-trace-id | (none) |
| **o11y** | set-trace-context | `trace-id`, `trace-state` |
| **o11y** | get-trace-context | (none) |
| **o11y** | get-trace | (see §1 — identical on all six platforms) |
| **o11y** | get-session-traces | (see §1 — identical on all six platforms) |
| **run** | execute | `code`, `file`, `timeout-ms` |
| **default** | scenario-{add,update,delete,list,search,recorded-actions} | (see §1) |
| **default** | scenario-run | (see §1 — `name`, `args`, `param`, `timeout-ms`, `resume`, `resume-output`, `cache`, `step-by-step`, `refresh`, `persist-cache`) |
| **jira** | (11 shared tracker tools) | (see §1 — identical on all six platforms; creds-gated) |
| **linear** | (11 shared tracker tools) | (see §1 — identical on all six platforms; creds-gated) |

**Python-specific notes:**
- Probe location flags are `--file` / `--line` / `--column` (source file path with suffix match, 1-based line/column) — **NOT** node's `--url-pattern` / `--line-number` / `--column-number`. Python runs source directly (no source maps), so there is **no `resolve-source-location`** tool.
- `debug connect` modes: already-listening (`--host` + `--debugpy-port`, target started with `python -m debugpy --listen ...`), PID injection (`--pid`), process-name discovery (`--process-name`), or Docker (`--container-id` / `--container-name`). `--python-path` overrides the interpreter used for injection (`PYTHON_INTERPRETER`, default `python3`).
- `--just-my-code` is a `z.boolean().optional()` switch (server-side default `true`): passing it sends `true`; there is **no `--no-just-my-code`** — to force `false`, call via MCP / `run execute`.
- `debug dump-threads` is **python-only** (no node analog): snapshots every thread's stack at once (momentary pause + resume); `--include-locals` is a `.default(false)` switch.
- `get-probe-snapshots --include-scopes` accepts `local` / `global` only (the scope types Python emits); default `[local]`.
- `o11y` notes are identical to node §2: capture tools need `debug connect` first, `--url-pattern` glob + scalar `--status`, `--drain`/`--include-headers`/`--include-bodies` switches, forward-looking capture.

---

## 4. Backend tools: Tool → Allowed CLI flags

Base request fields shared by `request_http`, `request_grpc`, `request_graphql`, `request_replay`, `request_websocket-open`: `timeout-ms`, `retries` (object), `auth` (object), `trace-id`, `tls` (object).

| Category | Tool (CLI subcommand) | Allowed flags |
|----------|------------------------|---------------|
| **request** | http | `url`, `method`, `headers` (object), `query` (object), `body` (object), `follow-redirects`, `max-redirects`, `response-body-max-bytes`, `expect-stream`, `use-cookie-jar`, `use-default-headers`, + base |
| **request** | grpc | `target`, `service`, `method`, `proto-source` (object), `streaming-mode`, `request` (object), `client-messages` (array), `metadata` (object), `use-default-metadata`, `max-receive-bytes`, `max-send-bytes`, `compression`, + base |
| **request** | graphql | `url`, `query`, `variables` (object), `operation-name`, `method`, `persisted-query` (object), `headers` (object), `response-body-max-bytes`, `use-cookie-jar`, `use-default-headers`, + base |
| **request** | replay | `source` (object), `overrides` (object), `new-trace-id`, `use-cookie-jar`, `use-default-headers`, + base |
| **request** | websocket-open | `url`, `subprotocols` (array), `headers` (object), `use-cookie-jar`, `use-default-headers`, `receive-buffer-size`, `buffer-overflow`, `max-frame-bytes`, `include-control-frames`, `idle-timeout-ms`, `max-lifetime-ms`, + base |
| **request** | websocket-send | `connection-id`, `data` (object) |
| **request** | websocket-receive | `connection-id`, `max-count`, `timeout-ms` |
| **request** | websocket-close | `connection-id`, `code`, `reason`, `drain-timeout-ms` |
| **request** | websocket-list | (none) |
| **request** | set-default-headers | `host`, `headers` (object), `replace` |
| **request** | clear-default-headers | `host`, `header-names` (array) |
| **request** | list-default-headers | (none) |
| **request** | set-default-metadata | `target`, `metadata` (object), `replace` |
| **request** | clear-default-metadata | `target`, `metadata-names` (array) |
| **request** | list-default-metadata | (none) |
| **request** | set-cookies | `cookies` (array) |
| **request** | list-cookies | `url`, `include-expired` |
| **request** | clear-cookies | `domain`, `names` (array) |
| **log** | register-source | `name`, `type`, `path`, `container`, `pod`, `kubernetes-container`, `namespace` |
| **log** | unregister-source | `name` |
| **log** | list-sources | (none) |
| **log** | check-source | `name` |
| **log** | read | `source`, `tail`, `since`, `until`, `pattern`, `level`, `limit`, `parse-json`, `json-filter` (object), `coalesce` (object/boolean), `context-before`, `context-after`, `select` (array) |
| **log** | read-multi | `sources` (array), `tail`, `since`, `until`, `pattern`, `level`, `limit`, `parse-json`, `json-filter` (object), `coalesce` (object/boolean), `context-before`, `context-after`, `select` (array), `sort-by-timestamp` |
| **log** | follow | `source`, `max-buffer-lines` |
| **log** | get-followed | `follow-id`, `drain`, `pattern`, `level`, `limit`, `since`, `until`, `parse-json`, `json-filter` (object), `coalesce` (object/boolean), `context-before`, `context-after`, `select` (array) |
| **log** | stop-follow | `follow-id` |
| **db** | connect | `name`, `type`, `connection-string`, `connection-string-env`, `allow-writes` |
| **db** | disconnect | `connection` |
| **db** | list-connections | (none) |
| **db** | list-tables | `connection` |
| **db** | describe-table | `connection`, `table`, `schema` |
| **db** | query | `connection`, `sql`, `params` (array), `row-limit`, `timeout-ms` |
| **db** | snapshot | `connection`, `table`, `schema`, `where`, `params` (array), `order-by`, `row-limit`, `timeout-ms` |
| **db** | diff | `from`, `to` |
| **db** | watch-changes | `connection`, `table`, `schema`, `where`, `params` (array), `poll-interval-ms`, `max-buffer-events`, `row-limit`, `timeout-ms` |
| **db** | get-changes | `watch-id`, `drain` |
| **db** | transaction-begin | `connection`, `writable` |
| **db** | transaction-commit | `connection` |
| **db** | transaction-rollback | `connection` |
| **db** | seed | `connection`, `table`, `schema`, `rows` (array), `allow-auto-commit`, `timeout-ms` |
| **db** | run-script | `connection`, `sql`, `timeout-ms` |
| **o11y** | new-trace-id | (none) |
| **o11y** | set-trace-context | `trace-id`, `trace-state` |
| **o11y** | get-trace-context | (none) |
| **o11y** | get-trace | (see §1 — identical on all six platforms) |
| **o11y** | get-session-traces | (see §1 — identical on all six platforms) |
| **run** | execute | `code`, `file`, `timeout-ms` |
| **default** | scenario-{add,update,delete,list,search,recorded-actions} | (see §1) |
| **default** | scenario-run | (see §1 — `name`, `args`, `param`, `timeout-ms`, `resume`, `resume-output`, `cache`, `step-by-step`, `refresh`, `persist-cache`) |
| **jira** | (11 shared tracker tools) | (see §1 — identical on all six platforms; creds-gated) |
| **linear** | (11 shared tracker tools) | (see §1 — identical on all six platforms; creds-gated) |

**Backend egress allowlist (`BACKEND_ALLOWED_DOMAINS`) — output-shaping, not a flag.** When set (comma list), every outbound target is checked against it: an entry matches the host itself and any subdomain (`example.com` → `api.example.com`), case-insensitively, and a port on the checked host is ignored (so a `host:port` gRPC target matches a plain entry). **Loopback is NOT implicitly allowed** — list `localhost` / `127.0.0.1` explicitly. Per tool: `request http` / `graphql` / `replay` are checked **per hop** (a redirect into a disallowed host is refused too) and report `error.code: "BLOCKED"` — a permanent decision that consumes **no retries**; `request grpc` checks the `host:port` target before proto load and also reports `BLOCKED`; `request websocket-open` and `db connect` **throw** a tool error instead (sqlite is a local file — exempt). `log_*` sources are not covered (docker/kubectl endpoints are local tool configuration).

**Backend `db` SQLite needs no driver.** `db connect --type sqlite` runs on Node's built-in `node:sqlite` (`better-sqlite3` is gone, along with the whole optional-dependency block); Postgres (`pg`) and MySQL (`mysql2`) are still optional peer deps loaded on first use. This is why the package now declares `engines.node >= 22.16.0` — older builds ship a `node:sqlite` whose `StatementSync` lacks `columns()` / `setReturnArrays()`, so the connection refuses to open rather than return empty SELECT results.

Backend redaction env vars use the unified `BACKEND_HTTP_*` naming (`BACKEND_HTTP_HEADERS_REDACT`, `BACKEND_HTTP_BODY_REDACT_KEYS`, `BACKEND_HTTP_CAPTURE_BODY_MAX_BYTES`); the legacy `BACKEND_REQUEST_HEADERS_REDACT` / `BACKEND_REQUEST_BODY_REDACT_KEYS` env vars still work as fallbacks. These are collector-side only — agent-facing tool output is returned in full.

---

## 5. Android tools: Tool → Allowed CLI flags

Android (emulator) platform — binary `ironbee-android-devtools-cli`. Domains: `device`, `content`, `a11y`, `interaction`, `o11y`, `stub`, `sync`, `figma`. The Android CLI registers the shared `run execute` and the **full scenario surface** under the `default` group: the CRUD set `scenario-{add,update,delete,list,search,recorded-actions}` (see §1) plus a direct `default scenario-run` subcommand (see §1 for its full flag set). It also registers the creds-gated shared `jira` / `linear` tracker domains (see §1).

| Category | Tool (CLI subcommand) | Allowed flags |
|----------|------------------------|---------------|
| **device** | connect | `launch-mode`, `headless`, `serial`, `avd-name`, `timeout-ms` |
| **device** | disconnect | (none) |
| **device** | status | (none) |
| **device** | list-targets | (none) |
| **device** | launch-app | `package-name` |
| **device** | terminate-app | `package-name` |
| **device** | set-orientation | `orientation` |
| **content** | take-screenshot | `output-path`, `name`, `include-base64`, `format`, `quality` |
| **content** | start-recording | `bit-rate-mbps`, `size`, `time-limit-sec` |
| **content** | stop-recording | `output-path`, `name` |
| **a11y** | take-ui-snapshot | (none) |
| **a11y** | find-element | `ref`, `resource-id`, `text`, `content-desc` |
| **interaction** | tap | `ref`, `resource-id`, `text`, `content-desc`, `x`, `y` |
| **interaction** | double-tap | `ref`, `resource-id`, `text`, `content-desc`, `x`, `y` |
| **interaction** | long-press | `ref`, `resource-id`, `text`, `content-desc`, `x`, `y`, `duration-ms` |
| **interaction** | swipe | `x1`, `y1`, `x2`, `y2`, `duration-ms` |
| **interaction** | scroll | `direction`, `distance`, `duration-ms` |
| **interaction** | input-text | `text`, `append`, `ref`, `resource-id`, `content-desc`, `x`, `y` |
| **interaction** | press-key | `key` |
| **interaction** | deep-link | `uri`, `package-name` |
| **o11y** | log-read | `tail`, `since`, `until`, `pattern`, `level`, `parse-json`, `json-filter` (object), `coalesce` (object/boolean), `context-before`, `context-after`, `select` (array), `limit` |
| **o11y** | log-follow | `max-buffer-lines` |
| **o11y** | log-get-followed | `follow-id`, `drain`, `pattern`, `level`, `since`, `until`, `parse-json`, `json-filter` (object), `coalesce` (object/boolean), `context-before`, `context-after`, `select` (array), `limit` |
| **o11y** | log-stop-follow | `follow-id` |
| **o11y** | get-http-requests | `url-pattern`, `method`, `status`, `limit`, `include-headers`, `include-bodies` |
| **o11y** | get-perf-metrics | `package-name`, `activity` |
| **o11y** | new-trace-id | (none) |
| **o11y** | set-trace-context | `trace-id`, `trace-state` |
| **o11y** | get-trace-context | (none) |
| **o11y** | get-trace | (see §1 — identical on all six platforms) |
| **o11y** | get-session-traces | (see §1 — identical on all six platforms) |
| **stub** | mock-http-response | `url-glob`, `method`, `status`, `headers` (object), `body` |
| **stub** | intercept-http-request | `url-glob`, `method`, `set-headers` (object), `set-body` |
| **stub** | list | (none) |
| **stub** | clear | `id` |
| **sync** | wait-for-network-idle | `timeout-ms`, `idle-time-ms`, `idle-threshold-bytes`, `poll-interval-ms` |
| **figma** | compare-screen-with-design | `figma-file-key`, `figma-node-id`, `ref`, `figma-scale`, `mssim-mode`, `threshold`, `refresh` |
| **default** | scenario-{add,update,delete,list,search,recorded-actions} | (see §1) |
| **default** | scenario-run | (see §1 — `name`, `args`, `param`, `timeout-ms`, `resume`, `resume-output`, `cache`, `step-by-step`, `refresh`, `persist-cache`) |
| **jira** | (11 shared tracker tools) | (see §1 — identical on all six platforms; creds-gated) |
| **linear** | (11 shared tracker tools) | (see §1 — identical on all six platforms; creds-gated) |

**Android-specific notes:**
- `interaction scroll` on Android legitimately takes `--direction` (enum `up`/`down`/`left`/`right`) — this is the opposite of the **browser** `interaction scroll` (§7 forbids `--direction` there). The browser-scoped scroll rule does NOT apply to Android.
- `o11y log-read` / `log-get-followed` filters mirror backend `log`: `--json-filter`, `--coalesce`, `--select` are single object/array params — do NOT split.
- `--no-drain` is NOT registered (`drain` is `z.boolean().optional()`, not `.default(true)`); only `--drain` (switch) exists. To send `drain: false`, call via `run execute` / MCP.
- Boolean switches with no `--no-` variant: `headless`, `include-base64` (`.default(false)`), `append`, `parse-json`, `refresh` (`.default(false)`), `drain`, `include-headers` (`.default(false)`), `include-bodies` (`.default(false)`).
- `stub mock-http-response` / `stub intercept-http-request` use `--url-glob` (not `--pattern`); response/request mutation headers are single object flags (`--headers`, `--set-headers`) — do NOT split. These differ from the **browser** stub tools (which use `--pattern` / `--response` / `--modifications`).
- `o11y get-http-requests` uses `--url-pattern` (glob) and a scalar `--status` (single status code) — NOT the browser o11y `--status` object (`{min,max}`). Unlike node/python (§2/§3), android's `get-http-requests` has **no `--drain` flag**.
- Android HTTP-capture env vars use the unified `ANDROID_HTTP_CAPTURE_*` naming: `ANDROID_HTTP_CAPTURE_BUFFER_SIZE` (legacy fallback `ANDROID_HTTP_REQUESTS_BUFFER_SIZE`) and `ANDROID_HTTP_CAPTURE_BODY_MAX_BYTES` (legacy fallback `ANDROID_HTTP_BODY_MAX_BYTES`); the redact vars (`ANDROID_HTTP_HEADERS_REDACT`, `ANDROID_HTTP_BODY_REDACT_KEYS`) are unchanged.

---

## 6. Terminal tools: Tool → Allowed CLI flags

Terminal platform — binary `ironbee-terminal-devtools-cli`. Domains: `pty`, `interaction`, `content`, `sync`, plus the trace-READ half of `o11y`. Drives PTY-backed panes (interactive CLIs/REPLs/TUIs). The terminal CLI registers the shared `run execute` and the **full scenario surface** under the `default` group: the CRUD set `scenario-{add,update,delete,list,search,recorded-actions}` (see §1) plus a direct `default scenario-run` subcommand (see §1 for its full flag set). It also registers the creds-gated shared `jira` / `linear` tracker domains (see §1).

| Category | Tool (CLI subcommand) | Allowed flags |
|----------|------------------------|---------------|
| **pty** | start | `command`, `args` (array), `cwd`, `env` (object), `cols`, `rows`, `name` |
| **pty** | stop | `pane-id` |
| **pty** | run | `command`, `args` (array), `cwd`, `env` (object), `cols`, `rows`, `timeout-ms`, `strip-ansi` |
| **pty** | signal | `pane-id`, `signal` |
| **pty** | resize | `pane-id`, `cols`, `rows` |
| **pty** | list | (none) |
| **interaction** | send-keys | `pane-id`, `keys` (array), `literal` |
| **interaction** | send-text | `pane-id`, `text` |
| **content** | capture | `pane-id`, `mode`, `since`, `lines`, `grep`, `strip-ansi` |
| **content** | get-cursor | `pane-id` |
| **sync** | wait-for | `pane-id`, `pattern`, `target`, `since`, `timeout-ms` |
| **sync** | wait-for-idle | `pane-id`, `idle-ms`, `timeout-ms` |
| **o11y** | get-trace | (see §1 — identical on all six platforms) |
| **o11y** | get-session-traces | (see §1 — identical on all six platforms) |
| **run** | execute | `code`, `file`, `timeout-ms` |
| **default** | scenario-{add,update,delete,list,search,recorded-actions} | (see §1) |
| **default** | scenario-run | (see §1 — `name`, `args`, `param`, `timeout-ms`, `resume`, `resume-output`, `cache`, `step-by-step`, `refresh`, `persist-cache`) |
| **jira** | (11 shared tracker tools) | (see §1 — identical on all six platforms; creds-gated) |
| **linear** | (11 shared tracker tools) | (see §1 — identical on all six platforms; creds-gated) |

**Terminal-specific notes:**
- `pty start` / `pty run` take `--args` (array) and `--env` (object) as **single JSON-valued flags** — do NOT split (`--args '["-l"]'`, `--env '{"CI":"1"}'`).
- `pty run --strip-ansi` is `z.boolean().default(true)`, so BOTH `--strip-ansi` and `--no-strip-ansi` are registered. This is the only terminal boolean with a `--no-` form.
- `interaction send-keys --literal` and `content capture --strip-ansi` are `z.boolean().default(false)` — switches only (no `--no-` variant); pass the flag to send `true`.
- `keys` (`interaction send-keys`) is a single array param — `--keys '["ls -la","Enter"]'`, NOT per-token flags.
- Terminal is the only platform with **no trace-PIN tools** (`isTraceSupported: false`), so `o11y new-trace-id` / `get-trace-context` / `set-trace-context` do NOT exist here. The trace-**read** tools (`o11y get-trace`, `o11y get-session-traces`) DO — they query the IronBee platform API rather than the platform session, so they are ungated (see §1).

---

## 7. Forbidden patterns (refs + skills must NOT use)

- `--figma-url` (use `--figma-file-key` + `--figma-node-id`)
- `--mssim-weight`, `--image-weight`, `--text-weight` (use `--weights` JSON)
- `--limit-count`, `--limit-from` (use `--limit` JSON with `count`/`from`)
- `--full-page true` or `--full-page false` (boolean = flag only: `--full-page`)
- **browser** scroll: `--direction`, `--amount` (use `--mode`, `--dx`, `--dy`) — NOTE: this is browser-only; the **android** `interaction scroll` legitimately uses `--direction` (see §5)
- navigation: `--snapshot-interactive-only`, `--snapshot-cursor-interactive` (use `--snapshot-options` JSON, e.g. `'{"interactiveOnly":true,"cursorInteractive":true}'`)
- **browser** get-http-requests: `--status-min`, `--status-max` (use `--status` JSON, e.g. `'{"min":400,"max":599}'`). Conversely, the **node / python / android** `o11y get-http-requests` take a scalar `--status` (single code) and `--url-pattern` — do NOT use the browser `--status '{...}'` object form or `--resource-type` on those platforms.
- **python** probes: do NOT use `--url-pattern` / `--line-number` / `--column-number` on the python CLI — its probe flags are `--file` / `--line` / `--column`. Conversely do NOT use `--file` / `--line` for **node / browser** probe locations (theirs are `--url-pattern` / `--line-number` / `--column-number`). Python has NO `resolve-source-location`.
- node / python o11y: `--drain`, `--include-headers`, `--include-bodies` are `.default(false)` switches — no `--no-` variants; python `debug connect --just-my-code` is switch-only (server default `true`; to force `false`, call via MCP / `run execute`).
- backend `log` filters: do NOT split `--json-filter` / `--coalesce` / `--select` into multiple flags (each is a single object/array param)
- backend `db` writes: do NOT use `--writable` without an `--allow-writes` connection, and do NOT use `db seed` without either an active writable transaction or `--allow-auto-commit`
- backend cookies / default headers / metadata: do NOT pass `--cookies` / `--headers` / `--metadata` as repeated KV flags — they are single JSON params
- legacy CLI binary names: do NOT use `browser-devtools-cli`, `node-devtools-cli`, `python-devtools-cli`, `backend-devtools-cli`, `android-devtools-cli`, `terminal-devtools-cli`, or `browser-devtools-mcp` — the binaries are `ironbee-browser-devtools-cli` (alias `ironbee-devtools-cli`), `ironbee-node-devtools-cli`, `ironbee-python-devtools-cli`, `ironbee-backend-devtools-cli`, `ironbee-android-devtools-cli`, `ironbee-terminal-devtools-cli`
- terminal: do NOT split `--args` / `--env` (pty start/run) or `--keys` (interaction send-keys) into multiple flags — each is a single JSON array/object param. Do NOT use `--no-literal` or `--no-strip-ansi` on `interaction send-keys` / `content capture` (those fields are `.default(false)`, switch-only); `pty run --no-strip-ansi` IS valid (that field is `.default(true)`).
- scenario-run `--param`: do NOT pass it as a JSON array (`--param '[...]'`) or with comma-joined pairs. It is a **repeatable** `key=value` flag — `--param origin=JFK --param count=3`. A malformed pair (no `=`) or a value that fails coercion to the declared param's type rejects the run.
- scenario-add / scenario-update `--params`: do NOT document a JSON `--params '[...]'` CLI invocation — the auto-derived flag is a variadic string and cannot carry the object-array shape. Declare `params` over MCP (or via `run execute` calling `scenario-add`).
- scenario-run has **no `--scope` flag** (it resolves project-first, then global automatically); do NOT add one. The CRUD scenario tools take `--scope`, but `scenario-run` does not (`scenario-recorded-actions` takes only `--name`).
- scenario-run pause/resume: do NOT document `--no-persist-cache`, `--no-resume`, or `--no-step-by-step` (all three fields are `z.boolean().optional()`, switch-only). Do NOT split `--cache` into `--cache-script` / `--cache-covered-paths` — it is a single JSON object. Do NOT write `--refresh '["a","b"]'` as `--refresh a b` (it is a JSON-parsed single value, not a variadic array).
- scenario-add / scenario-update: do NOT split `--body` / `--setup` / `--teardown` into per-step flags — each is a single JSON object (`--body '{"steps":[…]}'`). `--required-platforms` IS variadic (`--required-platforms browser backend`), NOT JSON.
- scenario-update `--metadata`: do NOT describe it as a wholesale replace — it is a JSON Merge Patch (RFC 7386; `null` deletes a key, omitted keys survive). `--params` IS a wholesale replace — do not mix the two up.
- do NOT claim the trace-**read** tools (`o11y get-trace`, `o11y get-session-traces`) are missing on terminal, or that they are gated by `isTraceSupported` / by credentials at registration — they exist on all six platforms and fail at call time when no `SERVICE_OAUTH_TOKEN` / `SERVICE_API_KEY` is configured.
- backend `db`: do NOT tell users to `npm install better-sqlite3` — SQLite runs on Node's built-in `node:sqlite` (Node >= 22.16.0). `pg` / `mysql2` are still optional peer deps. Same for the `FTS5` search strategy, which no longer needs a native module.
- compose prefixes: do NOT document `ibdt_`-prefixed tool names in a CLI skill — compose is MCP-only and ships no CLI binary.
- `--no-<flag>` for backend boolean fields whose Zod schema is `z.boolean().optional()` without `.default(true)` (e.g. `follow-redirects`, `use-cookie-jar`, `use-default-headers`, `use-default-metadata`, `include-control-frames`, `drain`, `allow-writes`, `allow-auto-commit`, `expect-stream`, `new-trace-id`, `replace`, `include-expired`, `sort-by-timestamp`, `writable`, `parse-json`): only `--<flag>` is registered as a switch. To send `false`, call via MCP / `run execute` instead.
- `--no-<flag>` for android boolean fields (none use `.default(true)`): `headless`, `include-base64`, `append`, `parse-json`, `refresh`, `drain`, `include-headers`, `include-bodies` are switches only — to send `false`, call via MCP / `run execute`. Do NOT split android `o11y log` filters (`--json-filter` / `--coalesce` / `--select` are single object/array params), and do NOT split android `stub` object flags (`--headers` / `--set-headers`).
- jira / linear `--fields` on `create-issue` / `update-issue` / `transition-issue`: a **single JSON object** flag (`--fields '{"customfield_10010":"..."}'`) — do NOT split into per-field flags. Do NOT confuse it with `jira get-issue --fields`, which is a **variadic string array** of field ids/names (`--fields customfield_10010 duedate`) — do NOT document THAT one as JSON.
- jira / linear `report-verification --artifacts` and `--labels` (jira update-issue, linear create/update-issue): **variadic** scalar arrays (`--artifacts shot.png trace.har`, `--labels regression ui`) — NOT JSON arrays.
- jira / linear `--create-bug`: switch only (`z.boolean().optional()`) — no `--no-create-bug`, no `--create-bug true`.
- cross-tracker idioms: linear has NO `--jql` (use `--filter` JSON), NO `--project` / `--issue-type` (use `--team` / `--labels`), NO `transition-issue` / `list-transitions` (use `set-state` / `list-states`), and `report-verification` takes `--state` / `--bug-team` / `--bug-label`; jira has NO `--priority`, NO `set-state` / `list-states`, and `report-verification` takes `--transition` / `--bug-project` / `--bug-issue-type`. Do NOT mix.
- do NOT document the `jira` / `linear` subcommand groups as unconditionally available: each is creds-gated (`JIRA_BASE_URL` + creds / `LINEAR_API_KEY`) and its write tools additionally require `JIRA_WRITE_ENABLED` / `LINEAR_WRITE_ENABLED` (default off ⇒ intake tools only).
- legacy env-var names in new content: prefer `BROWSER_HTTP_CAPTURE_BUFFER_SIZE`, `ANDROID_HTTP_CAPTURE_BUFFER_SIZE`, `ANDROID_HTTP_CAPTURE_BODY_MAX_BYTES`, `BACKEND_HTTP_HEADERS_REDACT`, `BACKEND_HTTP_BODY_REDACT_KEYS` over their legacy fallbacks (`BROWSER_HTTP_REQUESTS_BUFFER_SIZE`, `ANDROID_HTTP_REQUESTS_BUFFER_SIZE`, `ANDROID_HTTP_BODY_MAX_BYTES`, `BACKEND_REQUEST_HEADERS_REDACT`, `BACKEND_REQUEST_BODY_REDACT_KEYS`) — mention a legacy name only as an explicitly-labelled fallback.

---

## 8. Ref files → tools they document

| Ref file | Tools |
|----------|--------|
| ironbee-browser-devtools-cli/references/content.md | take-screenshot, get-as-html, get-as-text, save-as-pdf, start-recording, stop-recording |
| ironbee-browser-devtools-cli/references/navigation.md | go-to, go-back-or-forward, reload |
| ironbee-browser-devtools-cli/references/interaction.md | click, fill, hover, select, press-key, scroll, drag, resize-viewport, resize-window |
| ironbee-browser-devtools-cli/references/sync.md | wait-for-network-idle |
| ironbee-browser-devtools-cli/references/stub.md | intercept-http-request, mock-http-response, list, clear |
| ironbee-browser-devtools-cli/references/o11y.md | get-web-vitals, get-console-messages, get-http-requests, set-trace-context, get-trace-context, new-trace-id, get-trace, get-session-traces |
| ironbee-browser-devtools-cli/references/a11y.md | take-aria-snapshot, take-ax-tree-snapshot |
| ironbee-browser-devtools-cli/references/debug.md | put-tracepoint, put-logpoint, put-exceptionpoint, list-probes, remove-probe, clear-probes, get-probe-snapshots, clear-probe-snapshots, add-watch, status, resolve-source-location |
| ironbee-browser-devtools-cli/references/react.md | get-component-for-element, get-element-for-component |
| ironbee-browser-devtools-cli/references/figma.md | compare-page-with-design |
| ironbee-browser-devtools-cli/references/execute.md | execute |
| ironbee-browser-devtools-cli/references/jira.md | get-issue, search-issues, list-transitions, download-attachment, add-comment, attach-file, create-issue, update-issue, transition-issue, link-issue, report-verification |
| ironbee-browser-devtools-cli/references/linear.md | get-issue, search-issues, list-states, download-attachment, add-comment, attach-file, create-issue, update-issue, set-state, link-issue, report-verification |
| ironbee-browser-devtools-cli/references/scenario.md | scenario-add, scenario-update, scenario-delete, scenario-list, scenario-search, scenario-recorded-actions, scenario-run |
| ironbee-node-devtools-cli/references/debug.md | connect, disconnect, status, put-tracepoint, put-logpoint, put-exceptionpoint, get-probe-snapshots, clear-probe-snapshots, list-probes, remove-probe, clear-probes, add-watch, get-logs, resolve-source-location |
| ironbee-node-devtools-cli/references/o11y.md | get-http-requests, clear-http-requests, new-trace-id, set-trace-context, get-trace-context, get-trace, get-session-traces |
| ironbee-node-devtools-cli/references/scenario.md | scenario-add, scenario-update, scenario-delete, scenario-list, scenario-search, scenario-recorded-actions, scenario-run |
| ironbee-node-devtools-cli/references/execute.md | execute |
| ironbee-node-devtools-cli/references/jira.md | get-issue, search-issues, list-transitions, download-attachment, add-comment, attach-file, create-issue, update-issue, transition-issue, link-issue, report-verification |
| ironbee-node-devtools-cli/references/linear.md | get-issue, search-issues, list-states, download-attachment, add-comment, attach-file, create-issue, update-issue, set-state, link-issue, report-verification |
| ironbee-python-devtools-cli/references/debug.md | connect, disconnect, status, put-tracepoint, put-logpoint, put-exceptionpoint, get-probe-snapshots, clear-probe-snapshots, list-probes, remove-probe, clear-probes, add-watch, get-logs, dump-threads |
| ironbee-python-devtools-cli/references/o11y.md | get-http-requests, clear-http-requests, new-trace-id, set-trace-context, get-trace-context, get-trace, get-session-traces |
| ironbee-python-devtools-cli/references/scenario.md | scenario-add, scenario-update, scenario-delete, scenario-list, scenario-search, scenario-recorded-actions, scenario-run |
| ironbee-python-devtools-cli/references/execute.md | execute |
| ironbee-python-devtools-cli/references/jira.md | get-issue, search-issues, list-transitions, download-attachment, add-comment, attach-file, create-issue, update-issue, transition-issue, link-issue, report-verification |
| ironbee-python-devtools-cli/references/linear.md | get-issue, search-issues, list-states, download-attachment, add-comment, attach-file, create-issue, update-issue, set-state, link-issue, report-verification |
| ironbee-backend-devtools-cli/references/request.md | http, grpc, graphql, replay, websocket-open, websocket-send, websocket-receive, websocket-close, websocket-list, set-default-headers, clear-default-headers, list-default-headers, set-default-metadata, clear-default-metadata, list-default-metadata, set-cookies, list-cookies, clear-cookies |
| ironbee-backend-devtools-cli/references/log.md | register-source, unregister-source, list-sources, check-source, read, read-multi, follow, get-followed, stop-follow |
| ironbee-backend-devtools-cli/references/db.md | connect, disconnect, list-connections, list-tables, describe-table, query, snapshot, diff, watch-changes, get-changes, transaction-begin, transaction-commit, transaction-rollback, seed, run-script |
| ironbee-backend-devtools-cli/references/o11y.md | new-trace-id, set-trace-context, get-trace-context, get-trace, get-session-traces |
| ironbee-backend-devtools-cli/references/scenario.md | scenario-add, scenario-update, scenario-delete, scenario-list, scenario-search, scenario-recorded-actions, scenario-run |
| ironbee-backend-devtools-cli/references/execute.md | execute |
| ironbee-backend-devtools-cli/references/jira.md | get-issue, search-issues, list-transitions, download-attachment, add-comment, attach-file, create-issue, update-issue, transition-issue, link-issue, report-verification |
| ironbee-backend-devtools-cli/references/linear.md | get-issue, search-issues, list-states, download-attachment, add-comment, attach-file, create-issue, update-issue, set-state, link-issue, report-verification |
| ironbee-android-devtools-cli/references/device.md | connect, disconnect, status, list-targets, launch-app, terminate-app, set-orientation |
| ironbee-android-devtools-cli/references/content.md | take-screenshot, start-recording, stop-recording |
| ironbee-android-devtools-cli/references/a11y.md | take-ui-snapshot, find-element |
| ironbee-android-devtools-cli/references/interaction.md | tap, double-tap, long-press, swipe, scroll, input-text, press-key, deep-link |
| ironbee-android-devtools-cli/references/o11y.md | log-read, log-follow, log-get-followed, log-stop-follow, get-http-requests, get-perf-metrics, new-trace-id, set-trace-context, get-trace-context, get-trace, get-session-traces |
| ironbee-android-devtools-cli/references/stub.md | mock-http-response, intercept-http-request, list, clear |
| ironbee-android-devtools-cli/references/sync.md | wait-for-network-idle |
| ironbee-android-devtools-cli/references/figma.md | compare-screen-with-design |
| ironbee-android-devtools-cli/references/scenario.md | scenario-add, scenario-update, scenario-delete, scenario-list, scenario-search, scenario-recorded-actions, scenario-run |
| ironbee-android-devtools-cli/references/execute.md | execute |
| ironbee-android-devtools-cli/references/jira.md | get-issue, search-issues, list-transitions, download-attachment, add-comment, attach-file, create-issue, update-issue, transition-issue, link-issue, report-verification |
| ironbee-android-devtools-cli/references/linear.md | get-issue, search-issues, list-states, download-attachment, add-comment, attach-file, create-issue, update-issue, set-state, link-issue, report-verification |
| ironbee-terminal-devtools-cli/references/pty.md | start, stop, run, signal, resize, list |
| ironbee-terminal-devtools-cli/references/interaction.md | send-keys, send-text |
| ironbee-terminal-devtools-cli/references/content.md | capture, get-cursor |
| ironbee-terminal-devtools-cli/references/sync.md | wait-for, wait-for-idle |
| ironbee-terminal-devtools-cli/references/o11y.md | get-trace, get-session-traces |
| ironbee-terminal-devtools-cli/references/scenario.md | scenario-add, scenario-update, scenario-delete, scenario-list, scenario-search, scenario-recorded-actions, scenario-run |
| ironbee-terminal-devtools-cli/references/execute.md | execute |
| ironbee-terminal-devtools-cli/references/jira.md | get-issue, search-issues, list-transitions, download-attachment, add-comment, attach-file, create-issue, update-issue, transition-issue, link-issue, report-verification |
| ironbee-terminal-devtools-cli/references/linear.md | get-issue, search-issues, list-states, download-attachment, add-comment, attach-file, create-issue, update-issue, set-state, link-issue, report-verification |

---

## 9. Check steps (run repeatedly)

Scope: all files under `skills/` (refs + SKILL.md), **excluding** this file (CHECK_PLAN.md).

1. **Forbidden grep:** Search `skills/` for forbidden patterns; fix any match in refs or SKILL.md.
   - Patterns: `--figma-url`, `--mssim-weight`, `--image-weight`, `--text-weight`, `--limit-count`, `--limit-from`, `--full-page true`, `--full-page false`, `scroll.*--direction`, `scroll.*--amount`, `--snapshot-interactive-only`, `--snapshot-cursor-interactive`, `--status-min`, `--status-max`, `--create-bug true`, `--create-bug false`, `--no-create-bug`, jira/linear cross-tracker idioms (`linear .*--jql`, `linear .*--issue-type`, `jira .*--priority`, `jira set-state`, `linear transition-issue`), legacy binary names (`browser-devtools-cli`, `node-devtools-cli`, `python-devtools-cli`, `backend-devtools-cli`, `android-devtools-cli`, `terminal-devtools-cli`, `browser-devtools-mcp`) without `ironbee-` prefix, `--cache-script`, `better-sqlite3`, `ibdt_` in any CLI skill.
   - `--no-persist-cache` (and any other `--no-<flag>` for a switch-only field) is forbidden **as a usable flag**, not as an explicit denial: a table cell reading "there is no `--no-persist-cache`" is correct and follows the existing `--no-drain` convention in the backend `log` / `db` refs. Flag matches inside such a denial.
   - For scroll, only the **browser** `interaction scroll` tool is forbidden `--direction`/`--amount`; navigation `go-back-or-forward --direction` is allowed, and the **android** `interaction scroll` legitimately uses `--direction` (exclude `ironbee-android-devtools-cli/` from the scroll grep, or whitelist its `--direction up|down|left|right`).
2. **§8 vs refs:** Each ref path in §8 must exist under `skills/`. Each ref's content (sections/headings) must cover the tools listed in §8 for that ref (no tool in §8 missing from the ref, no ref file missing from §8).
3. **Ref argument tables:** In each ref under `ironbee-browser-devtools-cli/references/`, `ironbee-node-devtools-cli/references/`, `ironbee-python-devtools-cli/references/`, `ironbee-backend-devtools-cli/references/`, `ironbee-android-devtools-cli/references/`, and `ironbee-terminal-devtools-cli/references/`, every `| \`--...\` |` must be an allowed flag for the tool(s) that ref documents. Object/array params (limit, weights, margin, response, modifications, headers, set-headers, query, body, metadata, metadata-match, request, client-messages, proto-source, source, overrides, subprotocols, header-names, metadata-names, cookies, names, json-filter, coalesce, select, sources, params, rows, persisted-query, data, args, env, keys, filter, fields (jira/linear create/update/transition — object), body, setup, teardown, cache (scenario), and any other object/array in §1–§6) must be a single `--param`, not split (e.g. no --limit-count, no --limit-from). **Exception:** `scenario-run --param` is intentionally a repeatable `key=value` flag (`--param origin=JFK --param count=3`), and `scenario-add`/`scenario-update --params` is a variadic-string flag documented as declare-via-MCP — neither is the "single JSON" form, so do not flag their documented usage (see §1 scenario notes). Likewise the jira/linear **variadic scalar arrays** — `jira get-issue --fields`, `report-verification --artifacts`, `--labels` — and scenario's `--required-platforms` are correctly documented as repeated tokens, not JSON (see the §1 notes); `scenario-run --refresh` / `--resume-output` are single JSON-parsed values (`--refresh true`, `--refresh '["fill-form"]'`), not variadic.
4. **Skill examples:** Every `ironbee-browser-devtools-cli` / `ironbee-node-devtools-cli` / `ironbee-python-devtools-cli` / `ironbee-backend-devtools-cli` / `ironbee-android-devtools-cli` / `ironbee-terminal-devtools-cli` command in SKILL.md files must use only allowed flags; booleans as flag only (e.g. `--full-page` not `--full-page true`). Object params in examples must use single `--param` with JSON (e.g. `--limit '{"count":10,"from":"end"}'`, `--keys '["ls","Enter"]'`).
5. **Run 3 full passes;** if any pass finds an issue, fix and re-run from step 1.

**Maintenance:** When MCP adds or renames tools, update §1–§6 (allowed flags) and §8 (ref → tools) so the plan stays the source of truth for checks.
