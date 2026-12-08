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
| **content** | start-recording | `output-dir`, `name`, `show-actions` |
| **content** | stop-recording | (none) |
| **navigation** | go-to | `url`, `timeout`, `wait-until`, `wait-for-navigation`, `wait-for-timeout-ms`, `include-snapshot`, `snapshot-options` (object), `include-screenshot`, `screenshot-options` (object) |
| **navigation** | go-back-or-forward | `direction`, `timeout`, `wait-until`, `wait-for-navigation`, `wait-for-timeout-ms`, `include-snapshot`, `snapshot-options` (object), `include-screenshot`, `screenshot-options` (object) |
| **navigation** | reload | `timeout`, `wait-until`, `wait-for-navigation`, `wait-for-timeout-ms`, `include-snapshot`, `snapshot-options` (object), `include-screenshot`, `screenshot-options` (object) |
| **navigation** | list-tabs | (none) — env-gated: `BROWSER_FOLLOW_NEW_TABS=true` |
| **navigation** | switch-tab | `index` — env-gated: `BROWSER_FOLLOW_NEW_TABS=true` |
| **navigation** | close-tab | `index` — env-gated: `BROWSER_FOLLOW_NEW_TABS=true` |
| **interaction** | click | `selector`, `timeout-ms`, `wait-for-navigation`, `wait-for-timeout-ms`, `animate`, `include-snapshot` |
| **interaction** | hover | `selector`, `timeout-ms`, `animate` |
| **interaction** | select | `selector`, `value`, `timeout-ms`, `animate` |
| **interaction** | fill | `selector`, `value`, `timeout-ms`, `animate` |
| **interaction** | scroll | `mode`, `selector`, `dx`, `dy`, `x`, `y`, `behavior` |
| **interaction** | resize-viewport | `width`, `height` |
| **interaction** | resize-window | `width`, `height`, `state` |
| **interaction** | press-key | `key`, `selector`, `hold-ms`, `repeat`, `repeat-interval-ms`, `timeout-ms`, `animate` |
| **interaction** | drag | `source-selector`, `target-selector`, `timeout-ms`, `animate` |
| **interaction** | handle-dialog | `action`, `prompt-text` — env-gated: `BROWSER_DIALOG_MODE=hold` |
| **sync** | wait-for-network-idle | `timeout-ms`, `idle-time-ms`, `max-connections`, `poll-interval-ms` |
| **stub** | intercept-http-request | `pattern`, `modifications`, `delay-ms`, `times` |
| **stub** | mock-http-response | `pattern`, `response` (object, required — status, headers and body go inside it; there are no shortcut flags; `'{}'` fulfills), `delay-ms`, `times`, `chance` |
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
| **o11y** | get-trace-logs | `trace-id`, `detail`, `service-name`, `min-severity-number`, `body-contains`, `limit` (number), `offset`, `wait-ms` |
| **o11y** | get-session-logs | `session-id`, `activity-id`, `verification-id`, `detail`, `service-name`, `min-severity-number`, `body-contains`, `limit` (number), `offset`, `wait-ms` |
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
| **run** | execute | `code`, `file`, `timeout-ms` (max 900000) |
| **default** | scenario-add | `name`, `description`, `script`, `body` (object), `setup` (object), `teardown` (object), `required-platforms` (array — variadic), `format-version` (number), `params` (array — declare via MCP, see note), `metadata` (object), `scope` |
| **default** | scenario-update | `name`, `description`, `script`, `body` (object), `setup` (object), `teardown` (object), `required-platforms` (array — variadic), `format-version` (number), `params` (array — declare via MCP, see note), `metadata` (object), `scope` |
| **default** | scenario-delete | `name`, `scope` |
| **default** | scenario-list | `scope`, `metadata-match` (object) |
| **default** | scenario-search | `query`, `limit` (number), `metadata-match` (object) |
| **default** | scenario-recorded-actions | `name` |
| **default** | scenario-run | `name`, `args` (object), `param` (repeatable `--param key=value`, see note), `timeout-ms`, `resume`, `resume-output` (any — JSON-parsed, else raw string), `cache` (object), `step-by-step`, `refresh` (boolean-or-array — JSON-parsed, else raw string), `persist-cache` |
| **default** | flush | `timeout-ms` |
| **secrets** | list | (none) |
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

Scenarios are platform-agnostic shared tools — flat names like `scenario-add` (no `domain_` prefix), so the CLI exposes them under the auto-generated `default` group. **The full scenario surface (the 6-tool CRUD set + `scenario-run`) is registered on ALL seven platforms** (browser, node, python, backend, android, ios, terminal). The **CRUD set** (`scenario-add`, `scenario-update`, `scenario-delete`, `scenario-list`, `scenario-search`, `scenario-recorded-actions`) is added to every platform's `tools` array (each platform's `tools/index.ts` spreads `tools/scenario`). **`scenario-run`** is appended separately via `withSharedCliTools` (`src/cli/utils.ts`) because it is constructed with a `ToolRegistry` (so scripts can compose other scenarios) and thus is not in the platform `tools` arrays. Invoke any of them as `<binary> default <scenario-tool> [...]`.

- **`params` (scenario-add / scenario-update) is declare-via-MCP in practice.** The field is an array of param objects (`name` + optional `description`/`type`/`default`/`example`/`required`); each declared param documents an `args` key, supplies a default, and is shallow-validated by `scenario-run`. Its auto-derived CLI flag `--params` is a **variadic string** flag (arrays render as `--params <value...>` with no per-element JSON parsing), so it cannot carry the object-array shape — declare `params` over MCP, or via `run execute` calling `scenario-add`. On update a provided `params` array replaces the stored one **wholesale** (that is how you reorder or drop an entry); omit to keep. This deliberately differs from `metadata`, which is merge-patched.
- **`metadata` (scenario-update) is a JSON Merge Patch (RFC 7386), not a wholesale replace.** Send only the keys that change: objects merge recursively, a `null` value DELETES that key, an array/scalar replaces it, and omitted keys survive. (On `scenario-add` it is simply stored verbatim.)
- **`body` / `setup` / `teardown` are single JSON-object flags** — `--body '{"steps":[...]}'`, `--setup '{"steps":[...],"whenReused":"skip"}'`. They are `z.object(...)`, so unlike `params` they DO carry their nested arrays through one JSON flag and are settable from the CLI. `--required-platforms` is a **variadic scalar array** (`--required-platforms browser backend`), `--format-version` a number.
- **`script` is no longer required on `scenario-add`.** A scenario must define EITHER `script` (legacy single-script form) OR a non-empty `body.steps`; supplying neither is rejected. When `body.steps` is present it is authoritative and `script` is ignored at run time.
- **`param` (scenario-run) is the one explicitly-variadic `key=value` flag.** Repeatable `--param key=value`; each value is coerced to the matching declared param's `type` and merged over `args` (`param` overrides `args` per key). This is NOT a JSON-array flag — `--param origin=JFK --param count=3`, not `--param '[...]'`. Use it from the CLI to avoid hand-writing `--args` JSON.
- **`scenario-run` pause/resume flags.** `--resume`, `--step-by-step`, `--persist-cache` are `z.boolean().optional()` switches (pass the flag alone to send `true`; **no `--no-` variants** — `persistCache` defaults to `true` server-side, so to send `false` call via MCP / `run execute`). `--resume-output` is `z.any()` and `--refresh` a `boolean | string[]` union: both render as `--flag <value>` whose argument is JSON-parsed with a raw-string fallback (`--refresh true`, `--refresh '["fill-form"]'`). `--cache` is a single JSON object (`{"script":"…","resolvedCommit":"…","coveredPaths":[…],"resolvedAt":"…"}`).
- **`flush`** (shared, `default` group, appended via `withSharedCliTools` on every platform) takes only `--timeout-ms` (0–600000, default 30000) and returns `{ waited, durationMs, timedOut }`. It waits for the session's background work (collector events, artifact uploads, scenario step events). Documented in each platform's `scenario.md` (`## flush`).
- **`scenario-run` output:** nested `toolCalls[]` entries carry `failed: true` when the call threw (same in `execute`), and `stepEvents` hang each lifecycle phase's steps under a synthetic root step `<setup>` / `<main>` / `<teardown>`.
- **`scenario-recorded-actions`** takes only `--name` (advisory; the buffer is session-context-scoped). It returns the platform tool calls made since the current `llm-action` pause began — `scenario-*` / `execute` calls are never recorded. Buffer cap: `MAX_RECORDED_ACTIONS` (default 200).

**The four `o11y` READ tools (`get-trace`, `get-session-traces`, and since 0.38.0 the log pair `get-trace-logs`, `get-session-logs`) are shared tools that are NOT gated on `isTraceSupported`.** They read spans (and log records) back from the IronBee platform API over HTTP (`GET /v1/traces/:traceId`, `GET /v1/traces/sessions/:sessionId[/activities/:id[/verifications/:id]]`) and touch no platform machinery, so `traceToolsFor()` appends them on **all seven platforms — ios and terminal included** (§6, §7), subject only to the `o11y` domain filter. Flags are identical everywhere. Notes:

- Both share the paging/shaping flags: `--detail` (`summary` default | `attributes` | `full`), `--service-name` (case-insensitive contains), `--status` (`all` default | `error`), `--min-duration-ms`, `--limit` (1–1000, server default 1000), `--offset`, `--wait-ms` (0–120000, default 0 — polls once a second while nothing is found, because spans are ingested asynchronously).
- `get-trace --trace-id` defaults to the correlated trace (`_metadata.traceId`), then the session pin; a 32-hex id is required when neither exists. From the ios and terminal CLIs neither ever exists (the CLI never sends `_metadata`, and those platforms have no pin), so `--trace-id` is required there; the same holds for `get-trace-logs`. `get-session-traces` defaults its ids to `_metadata.sessionId` / `activityId` / `verificationId`; `--verification-id` requires `--activity-id`.
- **`get-session-traces --session-id` shares its name with the CLI global `--session-id`.** Commander resolves a flag against the nearest ancestor that defines it, so `registerToolCommands` copies a user-typed global back into the tool input when the tool declares that field and did not receive it — `<binary> o11y get-session-traces --session-id <uuid>` therefore sets BOTH the daemon session and the tool's argument. Only values the user actually typed are copied (`getOptionValueSource`), so a global's default (e.g. `--port`) never leaks into a same-named tool field. The same recovery applies to any tool field colliding with a global (`--timeout`, `--port`, `--json`, `--quiet`, `--verbose`), but only to a field with no default: a field with one (the browser navigation `timeout`, default `0`) already holds its default, so a typed `--timeout` goes to the global alone and bounds the CLI's wait, not the navigation.
- These tools need an IronBee platform credential (`SERVICE_OAUTH_TOKEN` personal access token, or `SERVICE_API_KEY` shared account key; deprecated spellings `COLLECTOR_OAUTH_TOKEN` / `COLLECTOR_API_KEY` still work as fallbacks). They are **registered regardless** — a missing credential is a call-time error, not a missing subcommand. Endpoint: `API_URL`, else derived from an explicitly configured `COLLECTOR_URL` (`collector.X` → `api.X`), else `https://api.service.<SERVICE_DOMAIN>` (`SERVICE_DOMAIN` default `ironbee.ai`).
- The log pair takes the same id flags (`get-trace-logs --trace-id`; `get-session-logs --session-id` / `--activity-id` / `--verification-id`, with the same defaults and the same `--session-id` global recovery) plus `--detail`, `--service-name`, `--limit`, `--offset`, `--wait-ms`, and instead of `--status` / `--min-duration-ms` it filters with `--min-severity-number` (1–24; 9 INFO, 13 WARN, 17 ERROR) and `--body-contains` (case-insensitive). Output: `count`, `hasMore`, `nextOffset`, `services[]` (`name`/`logCount`/`errorCount`), `errorCount` (severity >= 17), `logs[]` ordered by time.
- Output (span pair): `count`, `hasMore`, `nextOffset` (only when `hasMore`), `services[]` (`name`/`spanCount`/`errorCount`), `errorCount`, `spans[]` (flat, ordered by start time — rebuild the tree via `parentSpanId`), plus the echoed scope (`traceId`, or `sessionId` + optional `activityId`/`verificationId`).

**`args` is MCP-only for `execute`.** The `execute` tool accepts an `args` object (exposed as the `args` binding), but the CLI `run execute` command registers only `--code`, `--file`, `--timeout-ms` — there is **no `--args` flag**. `scenario-run` forwards `args` when called via `callTool`. Do NOT document `--args` as a CLI flag on any platform's `run execute`.

**The three `o11y` trace-PIN tools (`new-trace-id`, `get-trace-context`, `set-trace-context`) are platform-agnostic shared tools** — like `execute` / `scenario`, they live in upstream `src/tools/o11y/` and are registered centrally (mcp-server / daemon-server / the CLI via `withSharedCliTools`), gated by `PlatformInfo.isTraceSupported` (browser / backend / android / node / python = true; **ios = false, terminal = false**) **plus** the `o11y` domain filter. So they ARE CLI subcommands on the five trace-supporting platforms (§1 / §2 / §3 / §4 / §5) and absent on ios (§6) and terminal (§7); their CLI flags (`--trace-id`, `--trace-state`; none for get/new) are **identical** across the five platforms (the trace *effect* is platform-specific: browser = OTEL page injection, backend = `traceparent` header on issued requests, android = Frida OkHttp hook, node / python = the in-process outbound-HTTP capture agent injects `traceparent` on egress). Output schemas are unified: `new-trace-id` → `{ traceId }`; `get-trace-context` / `set-trace-context` → `{ traceId?, traceState? }` (each present only when pinned — **no `pinned` flag, no `cleared` map**; `set` returns the post-set pin read back). Compose (MCP-only meta-platform, no CLI binary) gates on the OR of its sub-platforms — out of scope for these CLI skills. Only the PIN trio is `isTraceSupported`-gated; the READ pair above is not.

**Compose namespaces the shared tools under `ibdt_`.** In `PLATFORM=compose` (MCP-only, still no CLI binary) every tool is prefixed: platform tools keep their per-platform prefix (`bdt_`, `bedt_`, `ndt_`, `pdt_`, `adt_`, `idt_`, `tdt_`) and the shared, platform-agnostic ones (`execute`, `scenario-*`, `flush`, `secrets_list`, `jira_*`, `linear_*`, `o11y_*`) now take the common prefix `ibdt_` (`ibdt_execute`, `ibdt_scenario-run`, `ibdt_jira_get-issue`) — they used to be exposed unprefixed. This affects MCP call names only; single-platform CLIs and MCP servers are unchanged, so no CLI skill documents `ibdt_`.

**The `jira` and `linear` issue-tracker domains are platform-agnostic shared tools** — like `execute` / `scenario` / the trace tools, they live in upstream `src/tools/{jira,linear}/` and are registered centrally (mcp-server / daemon-server / the CLI via `withSharedCliTools`), so they are CLI subcommands (`<binary> jira <tool>` / `<binary> linear <tool>`) on **all seven platforms** with **identical flags everywhere** — the tables above are authoritative for §2–§7 too. Unlike the trace tools they are NOT trace-gated (terminal gets them as well); instead each domain is **credential-gated**:

- `jira` registers only when `JIRA_BASE_URL` plus either Cloud creds (`JIRA_EMAIL` + `JIRA_API_TOKEN`) or a Server/DC `JIRA_PAT` are set. `JIRA_DEPLOYMENT` (`cloud`|`server`) is inferred from the host (`*.atlassian.net` / `*.jira.com` → cloud) unless explicit. `JIRA_DEFAULT_PROJECT` backs `create-issue --project`.
- `linear` registers only when `LINEAR_API_KEY` is set (`LINEAR_OAUTH=true` sends it as `Bearer`; `LINEAR_BASE_URL` defaults to the public GraphQL endpoint). `LINEAR_DEFAULT_TEAM` backs `create-issue --team`.
- Writes are a **second opt-in**: with `JIRA_WRITE_ENABLED` / `LINEAR_WRITE_ENABLED` unset (default `false`) only the four read-only **intake** tools (`get-issue`, `search-issues`, `list-transitions`/`list-states`, `download-attachment`) register; the **evidence** (`add-comment`, `attach-file`), **outcome** (`create-issue`, `update-issue`, `transition-issue`/`set-state`, `link-issue`) and **report** (`report-verification`) tools appear only when it is `true`. No creds ⇒ the `jira` / `linear` CLI subcommand group does not exist at all.

Jira/Linear flag-shape notes (both domains, all seven platforms):
- `--fields` on `create-issue` / `update-issue` / `transition-issue` is a **single JSON object** flag (raw Jira field payload). `jira get-issue --fields` is a DIFFERENT param: a **variadic string array** of field ids/names (`--fields customfield_10010 duedate`) — never JSON.
- `--artifacts` (report-verification) and `--labels` (linear create/update, jira update) are **variadic** arrays of scalars — repeated/space-separated tokens, not JSON arrays.
- `--create-bug` is a `z.boolean().optional()` switch — pass the flag alone to send `true`; no `--no-create-bug`.
- `--result` is enum `pass` | `fail`. Defaults: jira `--bug-issue-type` `Bug`, jira report `--link-type` `Relates`; linear `--bug-label` `bug`, linear `--link-type` enum `blocks`|`related`|`duplicate` default `related` (jira `link-issue --link-type` is a **required free-string** Jira link-type name, e.g. `Blocks`, `Relates`).
- Model divergences: linear has **no JQL** (`search-issues --filter` is a JSON object with shorthands `team`/`state`/`assignee`/`query` or a raw `IssueFilter`), **no issue types** (`create-issue` takes `--team` + `--labels`, not `--project` + `--issue-type`), **no transitions** (`set-state` reaches any team state; `list-states` takes `--team` or `--key`), **no `--priority` on jira** (0–4 int is linear-only).

**The `secrets` domain (`secrets list`, MCP `secrets_list`) is a shared tool on all seven platforms** (appended via `withSharedCliTools`, no credentials gate; subject to the domain filter). It takes no flags and returns `{ secrets: [{ name, description?, type, fields: [{ name, reference?, passwordInputOnly? }], boundOrigins, usableIn, note? }] }` — never a value. A run's secrets are seeded by whoever starts the server (the harness's internal surface, or the MCP server's `--secrets-file`); the CLI has no seeding flag. A `{{secret:NAME.FIELD}}` reference is substituted only in the closed sink list (`interaction_fill` `value` on the browser; `request_http`, `request_graphql`, `request_websocket-open`, `request_websocket-send`, `db_connect` on the backend), only for the secret's bound origins; anywhere else it is an error. `execute` / `scenario-add` / `scenario-update` / `scenario-run` carry references to inner calls. A scenario `command` step may not carry one (a shell is not a sink): `scenario-run` fails before step 1 when any `command` step of the run does (`src/tools/scenario/scenario-run.ts`), and the session-end teardown of a paused run skips such a step. Documented in each platform's `references/secrets.md` (browser canonical; per-platform delta: binary name, the example `usableIn`, and the closing example).

**Browser env-gated tools.** `navigation list-tabs` / `switch-tab` / `close-tab` register only with `BROWSER_FOLLOW_NEW_TABS=true`; `interaction handle-dialog` only with `BROWSER_DIALOG_MODE=hold`. The skill documents them with that gate (like jira/linear's credential gate). `--include-snapshot` on `interaction click` is a `z.boolean().optional()` switch (its default follows `--wait-for-navigation`); `--animate` on click / fill / hover / select / press-key / drag is switch-only too. `content start-recording --show-actions` is `.default(true)`, so `--no-show-actions` exists. A literal typed into a password field by `interaction fill` / `press-key` is masked (`[masked]`) in the call's record — output-shaping, not a flag.

**Browser HTTP capture redaction (output-shaping, not flags):** `o11y get-http-requests` redacts sensitive headers (`BROWSER_HTTP_HEADERS_REDACT`, default `authorization,cookie,x-api-key`) from included request/response headers and well-known secret keys (`BROWSER_HTTP_BODY_REDACT_KEYS`) recursively from included JSON bodies; bodies are truncated to `BROWSER_HTTP_CAPTURE_BODY_MAX_BYTES` (default 262144). Buffer cap: `BROWSER_HTTP_CAPTURE_BUFFER_SIZE` (legacy fallback `BROWSER_HTTP_REQUESTS_BUFFER_SIZE`).

---

## 2. Node tools: Tool → Allowed CLI flags

| Category | Tool (CLI subcommand) | Allowed flags |
|----------|------------------------|---------------|
| **debug** | connect | `pid`, `process-name`, `container-id`, `container-name`, `host`, `inspector-port`, `ws-url`, `timeout-ms` |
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
| **o11y** | get-trace | (see §1 — identical on all seven platforms) |
| **o11y** | get-session-traces | (see §1 — identical on all seven platforms) |
| **o11y** | get-trace-logs | (see §1 — identical on all seven platforms) |
| **o11y** | get-session-logs | (see §1 — identical on all seven platforms) |
| **run** | execute | `code`, `file`, `timeout-ms` |
| **default** | scenario-{add,update,delete,list,search,recorded-actions} | (see §1) |
| **default** | scenario-run | (see §1 — `name`, `args`, `param`, `timeout-ms`, `resume`, `resume-output`, `cache`, `step-by-step`, `refresh`, `persist-cache`) |
| **default** | flush | (see §1 — `timeout-ms`) |
| **secrets** | list | (see §1 — no flags) |
| **jira** | (11 shared tracker tools) | (see §1 — identical on all seven platforms; creds-gated) |
| **linear** | (11 shared tracker tools) | (see §1 — identical on all seven platforms; creds-gated) |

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
| **debug** | connect | `host`, `debugpy-port`, `pid`, `process-name`, `container-id`, `container-name`, `python-path`, `just-my-code`, `timeout-ms` |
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
| **o11y** | get-trace | (see §1 — identical on all seven platforms) |
| **o11y** | get-session-traces | (see §1 — identical on all seven platforms) |
| **o11y** | get-trace-logs | (see §1 — identical on all seven platforms) |
| **o11y** | get-session-logs | (see §1 — identical on all seven platforms) |
| **run** | execute | `code`, `file`, `timeout-ms` |
| **default** | scenario-{add,update,delete,list,search,recorded-actions} | (see §1) |
| **default** | scenario-run | (see §1 — `name`, `args`, `param`, `timeout-ms`, `resume`, `resume-output`, `cache`, `step-by-step`, `refresh`, `persist-cache`) |
| **default** | flush | (see §1 — `timeout-ms`) |
| **secrets** | list | (see §1 — no flags) |
| **jira** | (11 shared tracker tools) | (see §1 — identical on all seven platforms; creds-gated) |
| **linear** | (11 shared tracker tools) | (see §1 — identical on all seven platforms; creds-gated) |

**Python-specific notes:**
- Probe location flags are `--file` / `--line` / `--column` (source file path with suffix match, 1-based line/column) — **NOT** node's `--url-pattern` / `--line-number` / `--column-number`. Python runs source directly (no source maps), so there is **no `resolve-source-location`** tool.
- `debug connect` modes: already-listening (`--host` + `--debugpy-port`, target started with `python -m debugpy --listen ...`), PID injection (`--pid`), process-name discovery (`--process-name`), or Docker (`--container-id` / `--container-name`). `--python-path` overrides the interpreter used for injection (`PYTHON_INTERPRETER`, default `python3`). `--timeout-ms` (1000–600000, default `PYTHON_DEBUGPY_CONNECT_TIMEOUT_MS` / 15000) bounds the attach. Connecting again reuses the connection only when the connect names the same target by id (`--container-id`, `--pid`, or `--host` + `--debugpy-port`; on node also `--ws-url`); a `--process-name` / `--container-name` connect always reconnects, which drops the probes and snapshots, and a different target replaces the connection (same on node, where `--timeout-ms` defaults to 10000; `_isSameTarget` in each platform's `tools/context.ts`).
- `--just-my-code` is a `z.boolean().optional()` switch (server-side default `true`): passing it sends `true`; there is **no `--no-just-my-code`** — to force `false`, call via MCP / `run execute`.
- `debug dump-threads` is **python-only** (no node analog): snapshots every thread's stack at once (momentary pause + resume); `--include-locals` is a `.default(false)` switch.
- `get-probe-snapshots --include-scopes` accepts `local` / `global` only (the scope types Python emits); default `[local]`.
- `o11y` notes are identical to node §2: capture tools need `debug connect` first, `--url-pattern` glob + scalar `--status`, `--drain`/`--include-headers`/`--include-bodies` switches, forward-looking capture.

---

## 4. Backend tools: Tool → Allowed CLI flags

Base request fields shared by `request_http`, `request_grpc`, `request_grpc-describe`, `request_graphql`, `request_replay`, `request_websocket-open`: `timeout-ms`, `retries` (object), `auth` (object), `trace-id`, `tls` (object). All six take all five flags, but `retries` applies to http / graphql / replay only, `tls` has no effect on replay (`-k` in the curl command does it), and an `apiKey` auth with `placement:"query"` applies to the HTTP family only (websocket-open and gRPC drop it).

| Category | Tool (CLI subcommand) | Allowed flags |
|----------|------------------------|---------------|
| **request** | http | `url`, `method`, `headers` (object), `query` (object), `body` (object), `follow-redirects`, `max-redirects`, `response-body-max-bytes`, `expect-stream`, `use-cookie-jar`, `use-default-headers`, + base |
| **request** | grpc | `target`, `service`, `method`, `proto-source` (object), `streaming-mode`, `request` (object), `client-messages` (array — variadic raw strings; object messages via MCP / `run execute`), `metadata` (object), `use-default-metadata`, `max-receive-bytes`, `max-send-bytes`, `compression`, + base |
| **request** | grpc-describe | `target`, `proto-source` (object), `service`, `metadata` (object), `use-default-metadata`, + base |
| **request** | graphql | `url`, `query`, `variables` (object), `operation-name`, `method`, `persisted-query` (object), `headers` (object), `response-body-max-bytes`, `use-cookie-jar`, `use-default-headers`, + base |
| **request** | replay | `source` (object), `overrides` (object), `new-trace-id`, `use-cookie-jar`, `use-default-headers`, + base |
| **request** | openapi-list-operations | `source`, `refresh`, `timeout-ms`, `insecure-tls`, `tag`, `path-prefix`, `method`, `search`, `limit` (number), `offset` |
| **request** | openapi-get-operation | `source`, `refresh`, `timeout-ms`, `insecure-tls`, `operation-id`, `method`, `path`, `ref-depth` |
| **request** | websocket-open | `url`, `subprotocols` (array — variadic), `headers` (object), `use-cookie-jar`, `use-default-headers`, `receive-buffer-size`, `buffer-overflow`, `max-frame-bytes`, `include-control-frames`, `idle-timeout-ms`, `max-lifetime-ms`, + base |
| **request** | websocket-send | `connection-id`, `data` (object) |
| **request** | websocket-receive | `connection-id`, `max-count`, `timeout-ms` |
| **request** | websocket-close | `connection-id`, `code`, `reason`, `drain-timeout-ms` |
| **request** | websocket-list | (none) |
| **request** | set-default-headers | `host`, `headers` (object), `replace` |
| **request** | clear-default-headers | `host`, `header-names` (array — variadic) |
| **request** | list-default-headers | (none) |
| **request** | set-default-metadata | `target`, `metadata` (object), `replace` |
| **request** | clear-default-metadata | `target`, `metadata-names` (array — variadic) |
| **request** | list-default-metadata | (none) |
| **request** | set-cookies | `cookies` (array of objects — not settable from the CLI; MCP / `run execute`) |
| **request** | list-cookies | `url`, `include-expired` |
| **request** | clear-cookies | `domain`, `names` (array — variadic) |
| **log** | register-source | `name`, `type`, `path`, `container`, `pod`, `kubernetes-container`, `namespace` |
| **log** | unregister-source | `name` |
| **log** | list-sources | (none) |
| **log** | check-source | `name` |
| **log** | read | `source`, `tail`, `since`, `until`, `pattern`, `level`, `limit`, `parse-json`, `json-filter` (object), `coalesce` (object/boolean), `context-before`, `context-after`, `select` (array — variadic) |
| **log** | read-multi | `sources` (array — variadic), `tail`, `since`, `until`, `pattern`, `level`, `limit`, `parse-json`, `json-filter` (object), `coalesce` (object/boolean), `context-before`, `context-after`, `select` (array — variadic), `sort-by-timestamp` |
| **log** | follow | `source`, `max-buffer-lines` |
| **log** | get-followed | `follow-id`, `drain`, `pattern`, `level`, `limit`, `since`, `until`, `parse-json`, `json-filter` (object), `coalesce` (object/boolean), `context-before`, `context-after`, `select` (array — variadic) |
| **log** | stop-follow | `follow-id` |
| **db** | connect | `name`, `type`, `connection-string`, `connection-string-env`, `allow-writes` |
| **db** | disconnect | `connection` |
| **db** | list-connections | (none) |
| **db** | list-tables | `connection` |
| **db** | describe-table | `connection`, `table`, `schema` |
| **db** | query | `connection`, `sql`, `params` (array — variadic, each token bound as a string), `row-limit`, `timeout-ms` |
| **db** | snapshot | `connection`, `table`, `schema`, `where`, `params` (array — variadic), `order-by`, `row-limit`, `timeout-ms` |
| **db** | diff | `from`, `to` |
| **db** | watch-changes | `connection`, `table`, `schema`, `where`, `params` (array — variadic), `poll-interval-ms`, `max-buffer-events`, `row-limit`, `timeout-ms` |
| **db** | get-changes | `watch-id`, `drain` |
| **db** | transaction-begin | `connection`, `writable` |
| **db** | transaction-commit | `connection` |
| **db** | transaction-rollback | `connection` |
| **db** | seed | `connection`, `table`, `schema`, `rows` (array of objects — not settable from the CLI; MCP / `run execute`), `allow-auto-commit`, `timeout-ms` |
| **db** | run-script | `connection`, `sql`, `timeout-ms` |
| **o11y** | new-trace-id | (none) |
| **o11y** | set-trace-context | `trace-id`, `trace-state` |
| **o11y** | get-trace-context | (none) |
| **o11y** | get-trace | (see §1 — identical on all seven platforms) |
| **o11y** | get-session-traces | (see §1 — identical on all seven platforms) |
| **o11y** | get-trace-logs | (see §1 — identical on all seven platforms) |
| **o11y** | get-session-logs | (see §1 — identical on all seven platforms) |
| **run** | execute | `code`, `file`, `timeout-ms` |
| **default** | scenario-{add,update,delete,list,search,recorded-actions} | (see §1) |
| **default** | scenario-run | (see §1 — `name`, `args`, `param`, `timeout-ms`, `resume`, `resume-output`, `cache`, `step-by-step`, `refresh`, `persist-cache`) |
| **default** | flush | (see §1 — `timeout-ms`) |
| **secrets** | list | (see §1 — no flags) |
| **jira** | (11 shared tracker tools) | (see §1 — identical on all seven platforms; creds-gated) |
| **linear** | (11 shared tracker tools) | (see §1 — identical on all seven platforms; creds-gated) |

**Backend egress allowlist (`BACKEND_ALLOWED_DOMAINS`) — output-shaping, not a flag.** When set (comma list), every outbound target is checked against it: an entry matches the host itself and any subdomain (`example.com` → `api.example.com`), case-insensitively, and a port on the checked host is ignored. **Loopback is NOT implicitly allowed** — list `localhost` / `127.0.0.1` explicitly. Per tool: `request http` / `graphql` / `replay` and an OpenAPI document URL (`request openapi-*`) are checked **per hop** and report `error.code: "BLOCKED"` — a permanent decision that consumes **no retries**; `request grpc` / `grpc-describe` check the `host:port` target before proto load or reflection and also report `BLOCKED`; `request websocket-open` and `db connect` **throw** a tool error instead (sqlite is a local file — exempt). `log_*` sources are not covered.

**Backend egress proxy (`BACKEND_PROXY_SERVER`) — output-shaping, not a flag.** An `http://host[:port]` proxy that every backend HTTP, WebSocket and gRPC connection (and an OpenAPI document URL) goes through as a CONNECT tunnel, plain HTTP and loopback included, with no bypass list (gRPC still honours `no_grpc_proxy` / `no_proxy`). A refused CONNECT is `error.code: "NETWORK"` carrying the proxy's status on HTTP and WebSocket; on gRPC it is `status.code: 14` `UNAVAILABLE` like any unreachable target (with reflection, `error.code: "REFLECTION_UNAVAILABLE"`, `status.code: -1`). A gRPC transport failure never sets `error` with `files` / `descriptor` sources. `db connect` stays direct (`pg` / `mysql2` dial raw TCP).

**Backend target shapes.** No backend client opens a Unix socket by path, whatever the allowlist says (`src/target-shape.ts`): `request websocket-open` accepts only `ws:` / `wss:` (else throws); `request grpc` / `grpc-describe` accept `host[:port]`, `dns:host[:port]`, `dns:///host[:port]` (else `error.code: "INVALID_TARGET"`); `db connect` (Postgres / MySQL) needs an absolute URI with a host — socket directories, `socket:`, a path-valued `host=` parameter, a `socketPath` parameter, any MySQL `host` parameter and libpq `key=value` strings are refused (thrown). A Postgres `?host=` that is not a path replaces the authority's host and is what the allowlist checks and `pg` dials (`db/connection-host.ts`).

**Pre-seeded default headers.** The embedding environment can seed host-scoped default headers (`BACKEND_HTTP_HEADERS_SEED`). Layers on a request, lowest first: the run's bound `headers` secrets → the pre-seeded headers → the agent's `set-default-headers` → tool-injected (`auth`, `traceparent`/`tracestate`, body content type) → cookie jar → per-call `--headers`. `set-default-headers --replace` and `clear-default-headers` touch only the agent's own layer; `list-default-headers` shows the pre-seeded and agent layers merged (not the bound secrets); `appliedDefaultHeaders` lists only defaults that went on the wire with their default value.

**`request http --method` is required** (`z.enum` with no default; `makeOptionMandatory`). Every `request http` example must pass it.

**`BLOCKED` on `request replay`.** Its output `error.code` enum now includes `BLOCKED` (0.27.0 lacked it); `request http` / `graphql` already had it.

**gRPC reflection works.** `--proto-source '{"kind":"reflection"}'` (needs `--target`), `{"kind":"files","paths":[...],"importPaths":[...]}`, `{"kind":"descriptor","path":"..."}`. `--streaming-mode` values are `unary` / `client-stream` / `server-stream` / `bidi` (auto-detected when omitted). `tls.insecure` on gRPC means a plaintext channel; `localhost` / `127.0.0.1` targets are plaintext by default.

**`request replay --source`** is `{"kind":"curl","command":"..."}` or `{"kind":"har","filePath":"...","entryIndex":<n>}`; `--new-trace-id` is server-default `true` (switch-only, so passing it is a no-op; a `--trace-id` is honoured only with `newTraceId: false` via MCP / `run execute`).

**WebSocket `binaryFileBytes`** (receive `messages[]`, close `drainedMessages[]`): present when masking a seeded secret's value made a spilled binary frame's file size differ from `binarySizeBytes` (wire size). `request http` `body.sizeBytes` is likewise the spilled file's size.

**Run-secret sinks on backend:** `request http`, `request graphql`, `request websocket-open` (origin = `url`), `request websocket-send` (origin = the open connection's URL), `db connect` (origin = connection string, or the value of the `--connection-string-env` variable). `request grpc` and `request replay` are NOT sinks and refuse a reference.

**Backend `db` SQLite needs no driver.** `db connect --type sqlite` runs on Node's built-in `node:sqlite` (`better-sqlite3` is gone, along with the whole optional-dependency block); Postgres (`pg`) and MySQL (`mysql2`) are still optional peer deps loaded on first use. This is why the package now declares `engines.node >= 22.16.0` — older builds ship a `node:sqlite` whose `StatementSync` lacks `columns()` / `setReturnArrays()`, so the connection refuses to open rather than return empty SELECT results.

Backend redaction env vars use the unified `BACKEND_HTTP_*` naming (`BACKEND_HTTP_HEADERS_REDACT`, `BACKEND_HTTP_BODY_REDACT_KEYS`, `BACKEND_HTTP_CAPTURE_BODY_MAX_BYTES`); the legacy `BACKEND_REQUEST_HEADERS_REDACT` / `BACKEND_REQUEST_BODY_REDACT_KEYS` env vars still work as fallbacks. These are collector-side only — agent-facing tool output is returned in full.

---

## 5. Android tools: Tool → Allowed CLI flags

Android (emulator) platform — binary `ironbee-android-devtools-cli`. Domains: `device`, `content`, `a11y`, `interaction`, `o11y`, `stub`, `sync`, `figma`, `alert`, `settings`, `app`, `clipboard`, `keyboard`. `device connect` starts the IronBee on-device helper (`ANDROID_HELPER_ENABLE`), which the UI-reading and input tools use; `interaction pinch` / `multi-finger-tap` and `clipboard read` / `write` fail without it. The Android CLI registers the shared `run execute` and the **full scenario surface** under the `default` group: the CRUD set `scenario-{add,update,delete,list,search,recorded-actions}` (see §1) plus a direct `default scenario-run` subcommand (see §1 for its full flag set). It also registers the shared `default flush`, `secrets list` and IronBee-platform read tools, and the creds-gated shared `jira` / `linear` tracker domains (see §1).

| Category | Tool (CLI subcommand) | Allowed flags |
|----------|------------------------|---------------|
| **device** | connect | `launch-mode`, `headless`, `serial`, `avd-name`, `timeout-ms`, `take-over` |
| **device** | disconnect | (none) |
| **device** | status | (none) |
| **device** | list-targets | (none) |
| **device** | launch-app | `package-name` |
| **device** | terminate-app | `package-name` |
| **device** | set-orientation | `orientation` |
| **content** | take-screenshot | `output-path`, `name`, `include-base64`, `format`, `quality`, `scale`, `crop-to` (object), `normalize-status-bar` |
| **content** | start-recording | `bit-rate-mbps`, `size`, `time-limit-sec`, `show-touches` |
| **content** | stop-recording | `output-path`, `name` |
| **content** | compare-screenshots | `baseline`, `current`, `threshold`, `output-path`, `name` |
| **content** | make-contact-sheet | `video-path`, `max-frames`, `columns`, `output-path` |
| **a11y** | take-ui-snapshot | (none) |
| **a11y** | find-element | `ref`, `resource-id`, `text`, `content-desc` |
| **a11y** | audit | `types` (array — variadic), `max-issues`, `package-name` |
| **interaction** | tap | `ref`, `resource-id`, `text`, `content-desc`, `x`, `y`, `count`, `interval-ms`, `hold-ms`, `settle` |
| **interaction** | double-tap | `ref`, `resource-id`, `text`, `content-desc`, `x`, `y`, `settle` |
| **interaction** | long-press | `ref`, `resource-id`, `text`, `content-desc`, `x`, `y`, `duration-ms`, `settle` |
| **interaction** | input-text | `text`, `append`, `ref`, `resource-id`, `content-desc`, `x`, `y`, `settle` |
| **interaction** | swipe | `x1`, `y1`, `x2`, `y2`, `duration-ms`, `settle` |
| **interaction** | scroll | `direction`, `distance`, `duration-ms`, `until` (object), `max-scrolls`, `settle` |
| **interaction** | press-key | `key`, `settle` |
| **interaction** | deep-link | `uri`, `package-name`, `settle` |
| **interaction** | back | `settle` |
| **interaction** | drag | `from` (object), `to` (object), `hold-start-ms`, `move-ms`, `hold-end-ms`, `settle` |
| **interaction** | pinch | `scale`, `rotation-degrees`, `target` (object), `radius`, `duration-ms`, `settle` |
| **interaction** | multi-finger-tap | `fingers`, `target` (object), `spacing`, `hold-ms`, `settle` |
| **o11y** | log-read | `package-name`, `tail`, `since`, `until`, `pattern`, `level`, `parse-json`, `json-filter` (object), `coalesce` (object/boolean), `context-before`, `context-after`, `select` (array — variadic), `limit` |
| **o11y** | log-follow | `package-name`, `max-buffer-lines` |
| **o11y** | log-get-followed | `follow-id`, `drain`, `pattern`, `level`, `since`, `until`, `parse-json`, `json-filter` (object), `coalesce` (object/boolean), `context-before`, `context-after`, `select` (array — variadic), `limit` |
| **o11y** | log-stop-follow | `follow-id` |
| **o11y** | get-http-requests | `url-pattern`, `method`, `status`, `limit`, `include-headers`, `include-bodies` |
| **o11y** | get-perf-metrics | `package-name`, `activity` |
| **o11y** | new-trace-id | (none) |
| **o11y** | set-trace-context | `trace-id`, `trace-state` |
| **o11y** | get-trace-context | (none) |
| **o11y** | get-trace | (see §1 — identical on all seven platforms) |
| **o11y** | get-session-traces | (see §1 — identical on all seven platforms) |
| **o11y** | get-trace-logs | (see §1 — identical on all seven platforms) |
| **o11y** | get-session-logs | (see §1 — identical on all seven platforms) |
| **stub** | mock-http-response | `url-glob`, `method`, `status`, `headers` (object), `body` |
| **stub** | intercept-http-request | `url-glob`, `method`, `set-headers` (object), `set-body` |
| **stub** | list | (none) |
| **stub** | clear | `id` |
| **sync** | wait-for | `state`, `resource-id`, `text`, `content-desc`, `timeout-ms`, `quiet-ms` |
| **sync** | wait-for-network-idle | `timeout-ms`, `idle-time-ms`, `idle-threshold-bytes`, `poll-interval-ms` |
| **figma** | compare-screen-with-design | `figma-file-key`, `figma-node-id`, `ref`, `figma-scale`, `mssim-mode`, `threshold`, `refresh` |
| **alert** | get | (none) |
| **alert** | accept | `button` |
| **alert** | dismiss | `button` |
| **settings** | set-permission | `action`, `permission`, `package-name` |
| **settings** | set-appearance | `appearance` |
| **settings** | set-text-size | `size`, `scale` |
| **settings** | set-location | `latitude`, `longitude`, `clear` |
| **settings** | set-animations | `enabled` |
| **settings** | biometric | `action` |
| **settings** | set-network | `airplane`, `wifi`, `mobile-data` |
| **app** | install | `apk-path` |
| **app** | uninstall | `package-name` |
| **app** | clear-data | `package-name` |
| **app** | broadcast | `action`, `package-name`, `receiver`, `extras` (object) |
| **clipboard** | read | (none) |
| **clipboard** | write | `text` |
| **keyboard** | status | (none) |
| **keyboard** | dismiss | (none) |
| **run** | execute | `code`, `file`, `timeout-ms` |
| **default** | scenario-{add,update,delete,list,search,recorded-actions} | (see §1) |
| **default** | scenario-run | (see §1 — `name`, `args`, `param`, `timeout-ms`, `resume`, `resume-output`, `cache`, `step-by-step`, `refresh`, `persist-cache`) |
| **default** | flush | (see §1 — `timeout-ms`) |
| **secrets** | list | (see §1 — no flags) |
| **jira** | (11 shared tracker tools) | (see §1 — identical on all seven platforms; creds-gated) |
| **linear** | (11 shared tracker tools) | (see §1 — identical on all seven platforms; creds-gated) |

**Android-specific notes:**
- `interaction scroll` on Android legitimately takes `--direction` (enum `up`/`down`/`left`/`right`, now optional, default `down`) — this is the opposite of the **browser** `interaction scroll` (§8 forbids `--direction` there). The browser-scoped scroll rule does NOT apply to Android.
- Object params are single JSON-valued flags — do NOT split: `--crop-to` (take-screenshot), `--until` (scroll), `--from` / `--to` (drag), `--target` (pinch, multi-finger-tap), `--extras` (app broadcast), `--json-filter` (log-read / log-get-followed), `--headers` / `--set-headers` (stub). `--coalesce` is a boolean-or-object union rendered as `--coalesce <value>` (JSON-parsed, raw-string fallback): `--coalesce true` or `--coalesce '{"maxCoalesce":50}'`.
- Array params are **variadic**, not JSON: `a11y audit --types hitRegion duplicateDescription`, `o11y log-read / log-get-followed --select event userId`. (A JSON-array token such as `--select '["a","b"]'` arrives as ONE string element and selects nothing.)
- **Switch-only booleans** (none uses `.default(true)`, so NO `--no-` form exists for any of them): `headless`, `take-over`, `include-base64` (`.default(false)`), `normalize-status-bar`, `show-touches`, `append`, `settle`, `parse-json`, `drain`, `include-headers` (`.default(false)`), `include-bodies` (`.default(false)`), `refresh` (`.default(false)`), `clear`, `airplane`, `wifi`, `mobile-data`, `enabled`. Passing the flag sends `true`; to send `false`, call via `run execute` / MCP.
- `settings set-animations --enabled` is a **required** `z.boolean()` (no `.optional()`): Commander registers it as a mandatory switch, so the only valid CLI form is `--enabled` (animations ON); omitting it is a "required option not specified" error. Turning animations OFF is only possible via `run execute` / MCP (`callTool('settings_set-animations', { enabled: false })`). Likewise `settings set-network` can only turn airplane / Wi-Fi / mobile data ON from the CLI; with no flag it changes nothing and reads the state back.
- `--no-drain` is NOT registered (`drain` is `z.boolean().optional()`, server default `true`); only `--drain` (switch) exists. A drain clears the whole follow buffer, filtered-out lines included; to peek (`drain: false`), call via `run execute` / MCP.
- `sync wait-for --state` renders as `--state <value>` (a `nativeEnum`, not a Commander `<choice>`), validated server-side: `present` (default) | `absent` | `stable`. `present` / `absent` need one of `--resource-id` / `--text` / `--content-desc`.
- Optional since 0.54.0 (formerly required): `--package-name` on `device launch-app` / `device terminate-app` / `o11y get-perf-metrics` (defaults to the session app — the one `device launch-app` started — else the app in front), `--follow-id` on `o11y log-get-followed` / `log-stop-follow` (defaults to the one running follower), `--direction` on `interaction scroll`. New tools with an optional `--package-name`: `a11y audit`, `settings set-permission` (session app, else the app in front), `app uninstall`, `app clear-data` (session app only — never the app in front).
- `interaction pinch` needs at least one of `--scale` / `--rotation-degrees`. `settings set-text-size` needs `--size` or `--scale`. `settings set-location` needs both `--latitude` and `--longitude`, or `--clear`.
- `device connect --take-over` connects although another live IronBee session holds the emulator (one session per emulator; `device list-targets` marks held targets with `inUseBy`). Document it as the user's call, not a default.
- `stub mock-http-response` / `stub intercept-http-request` use `--url-glob` (not `--pattern`); response/request mutation headers are single object flags (`--headers`, `--set-headers`) — do NOT split. These differ from the **browser** stub tools (which use `--pattern` / `--response` / `--modifications`).
- `o11y get-http-requests` uses `--url-pattern` (glob) and a scalar `--status` (single status code) — NOT the browser o11y `--status` object (`{min,max}`). Unlike node/python (§2/§3), android's `get-http-requests` has **no `--drain` flag**.
- Android HTTP-capture env vars use the unified `ANDROID_HTTP_CAPTURE_*` naming: `ANDROID_HTTP_CAPTURE_BUFFER_SIZE` (legacy fallback `ANDROID_HTTP_REQUESTS_BUFFER_SIZE`) and `ANDROID_HTTP_CAPTURE_BODY_MAX_BYTES` (legacy fallback `ANDROID_HTTP_BODY_MAX_BYTES`); the redact vars (`ANDROID_HTTP_HEADERS_REDACT`, `ANDROID_HTTP_BODY_REDACT_KEYS`) are unchanged. New 0.54.0 env vars (no flags): `ANDROID_HELPER_ENABLE`, `ANDROID_KEEP_AWAKE_ENABLE`, `ANDROID_NETWORK_AUTOSTART`, `MOBILE_SELECTOR_WAIT_MS`, `MOBILE_DEVICE_CLAIMS_ENABLE`.

## 6. iOS tools: Tool → Allowed CLI flags

iOS (Simulator) platform — binary `ironbee-ios-devtools-cli` (`PLATFORM=ios`; the bin shim sets it). Drives an app in the iOS Simulator on macOS with Xcode: `xcrun simctl` on the host plus an XCUITest runner started on the simulator at `device connect`. Simulators only (no physical devices). Domains: `device`, `content`, `a11y`, `interaction`, `alert`, `o11y`, `settings`, `sync`, `keyboard`, `clipboard`, `app`, `notification`, `figma` (only with `FIGMA_ACCESS_TOKEN`). The iOS CLI registers the shared `run execute`, `default flush`, `secrets list` and the **full scenario surface** under the `default` group: the CRUD set `scenario-{add,update,delete,list,search,recorded-actions}` (see §1) plus a direct `default scenario-run` subcommand (see §1 for its full flag set). It also registers the shared IronBee-platform read tools under `o11y` and the creds-gated shared `jira` / `linear` tracker domains (see §1). iOS is **not** trace-supported (`isTraceSupported` unset): it has no trace-PIN tools.

| Category | Tool (CLI subcommand) | Allowed flags |
|----------|------------------------|---------------|
| **device** | connect | `launch-mode`, `udid`, `device-name`, `bundle-id`, `timeout-ms`, `headless`, `take-over` |
| **device** | disconnect | (none) |
| **device** | status | (none) |
| **device** | list-targets | (none) |
| **device** | launch-app | `bundle-id`, `args` (array — variadic) |
| **device** | terminate-app | `bundle-id` |
| **device** | set-orientation | `orientation` |
| **device** | set-posture | `posture`, `angle` |
| **content** | take-screenshot | `output-path`, `name`, `include-base64`, `format`, `quality`, `scale`, `crop-to` (object), `normalize-status-bar`, `bundle-id` |
| **content** | start-recording | `codec`, `show-touches` |
| **content** | stop-recording | `output-path`, `name` |
| **content** | compare-screenshots | `baseline`, `current`, `threshold`, `output-path`, `name` |
| **content** | make-contact-sheet | `video-path`, `max-frames`, `columns`, `output-path` |
| **a11y** | take-ui-snapshot | `bundle-id`, `interactive-only`, `compact`, `settle` (both `.default(true)`: `--no-compact` / `--no-settle` exist), `off-screen` |
| **a11y** | find-element | `ref`, `identifier`, `label`, `text`, `bundle-id` |
| **a11y** | audit | `types` (array — variadic), `max-issues`, `bundle-id` |
| **interaction** | tap | `ref`, `identifier`, `label`, `text`, `x`, `y`, `count`, `interval-ms`, `hold-ms`, `bundle-id`, `settle` |
| **interaction** | double-tap | `ref`, `identifier`, `label`, `text`, `x`, `y`, `bundle-id`, `settle` |
| **interaction** | long-press | `ref`, `identifier`, `label`, `text`, `x`, `y`, `duration-ms`, `bundle-id`, `settle` |
| **interaction** | input-text | `text`, `ref`, `identifier`, `label`, `x`, `y`, `append`, `bundle-id`, `settle` |
| **interaction** | swipe | `x1`, `y1`, `x2`, `y2`, `duration-ms`, `precise`, `bundle-id`, `settle` |
| **interaction** | scroll | `direction`, `distance`, `duration-ms`, `until` (object), `max-scrolls`, `settle`, `bundle-id` |
| **interaction** | press-key | `key`, `count`, `bundle-id`, `settle` |
| **interaction** | back | `bundle-id`, `settle` |
| **interaction** | deep-link | `uri`, `settle` |
| **interaction** | drag | `from` (object), `to` (object), `hold-start-ms`, `move-ms`, `hold-end-ms`, `bundle-id`, `settle` |
| **interaction** | pinch | `scale`, `rotation-degrees`, `target` (object), `radius`, `duration-ms`, `bundle-id`, `settle` |
| **interaction** | multi-finger-tap | `fingers`, `target` (object), `spacing`, `hold-ms`, `bundle-id`, `settle` |
| **alert** | get | `bundle-id` |
| **alert** | accept | `button`, `bundle-id` |
| **alert** | dismiss | `button`, `bundle-id` |
| **o11y** | log-read | `bundle-id`, `all-processes`, `predicate`, `include-system`, `last-seconds`, `tail`, `since`, `until`, `pattern`, `level`, `parse-json`, `json-filter` (object), `coalesce` (object/boolean), `context-before`, `context-after`, `select` (array — variadic), `limit` |
| **o11y** | log-follow | `bundle-id`, `all-processes`, `predicate`, `include-system`, `max-buffer-lines` |
| **o11y** | log-get-followed | `follow-id`, `drain`, `pattern`, `level`, `since`, `until`, `parse-json`, `json-filter` (object), `coalesce` (object/boolean), `context-before`, `context-after`, `select` (array — variadic), `limit` |
| **o11y** | log-stop-follow | `follow-id` |
| **o11y** | get-perf-metrics | `bundle-id` |
| **o11y** | get-trace | (see §1 — identical on all seven platforms) |
| **o11y** | get-session-traces | (see §1 — identical on all seven platforms) |
| **o11y** | get-trace-logs | (see §1 — identical on all seven platforms) |
| **o11y** | get-session-logs | (see §1 — identical on all seven platforms) |
| **settings** | set-appearance | `appearance` |
| **settings** | set-text-size | `size` |
| **settings** | set-permission | `action`, `permission`, `bundle-id` |
| **settings** | set-location | `latitude`, `longitude`, `clear` |
| **settings** | biometric | `kind`, `action` |
| **settings** | reset-keychain | (none) |
| **sync** | wait-for | `state`, `identifier`, `label`, `text`, `timeout-ms`, `quiet-ms`, `bundle-id` |
| **keyboard** | status | `bundle-id` |
| **keyboard** | dismiss | `bundle-id`, `submit` |
| **clipboard** | read | (none) |
| **clipboard** | write | `text` |
| **app** | install | `app-path` |
| **app** | uninstall | `bundle-id` |
| **app** | clear-data | `bundle-id` |
| **notification** | push | `payload` (object), `bundle-id` |
| **figma** | compare-screen-with-design | `figma-file-key`, `figma-node-id`, `ref`, `figma-scale`, `mssim-mode`, `threshold`, `refresh`, `bundle-id` |
| **run** | execute | `code`, `file`, `timeout-ms` |
| **default** | scenario-{add,update,delete,list,search,recorded-actions} | (see §1) |
| **default** | scenario-run | (see §1 — `name`, `args`, `param`, `timeout-ms`, `resume`, `resume-output`, `cache`, `step-by-step`, `refresh`, `persist-cache`) |
| **default** | flush | (see §1 — `timeout-ms`) |
| **secrets** | list | (see §1 — no flags) |
| **jira** | (11 shared tracker tools) | (see §1 — identical on all seven platforms; creds-gated) |
| **linear** | (11 shared tracker tools) | (see §1 — identical on all seven platforms; creds-gated) |

**iOS-specific notes:**
- **Coordinates are points**, not pixels: `--x`/`--y`, `--x1`..`--y2`, `--distance`, `--radius`, `--spacing` and the `x`/`y` keys of the JSON target objects are in points (snapshot bounds). A screenshot is in pixels; its `pointScale` converts. A point outside the screen is refused.
- **`--bundle-id` names the app** on most tools and is optional: it defaults to the app selected by `device launch-app` (or `device connect --bundle-id`). There is no `--package-name` anywhere on iOS.
- **Selectors are `--identifier` (exact) / `--label` (exact) / `--text` (substring of label, value or placeholder)** on `a11y find-element`, `sync wait-for` and the tap family (`tap`, `double-tap`, `long-press`). `interaction input-text` has NO selector `--text`: there `--text` is the text to type, and the field is targeted by `--ref` / `--identifier` / `--label` / `--x`+`--y`. No `--resource-id` / `--content-desc` on iOS.
- **Single JSON object flags** (do NOT split): `content take-screenshot --crop-to` (`{ref}` or `{identifier,label,text}`, no x/y), `interaction scroll --until` (`{identifier,label,text}`), `interaction drag --from` / `--to`, `interaction pinch --target`, `interaction multi-finger-tap --target` (each `{ref}`, `{identifier,label,text}` or `{x,y}`), `notification push --payload` (APNs object with `aps`), `o11y log-read` / `log-get-followed --json-filter` (string-valued record) and an object `--coalesce`. `--coalesce` is a mixed union rendered `<value>` (JSON-parsed, raw-string fallback): `--coalesce true` or `--coalesce '{"maxCoalesce":50}'`.
- **Variadic arrays** (repeated tokens, NOT JSON arrays): `device launch-app --args` (a token starting with `-` needs its own `--args`: `--args -AppleLanguages --args "(en)"`), `a11y audit --types` (`--types contrast hitRegion`), `o11y log-read` / `log-get-followed --select` (`--select event userId`).
- **Enums rendered `<value>` (`z.nativeEnum`: no CLI choices; validated server-side, values exactly as listed in the refs, e.g. `reverse-landscape`, `accessibility-large`, `hitRegion`)**: `device set-orientation --orientation`, `device set-posture --posture`, `content start-recording --codec`, `interaction scroll --direction`, `sync wait-for --state`, `settings set-appearance --appearance`, `settings set-text-size --size`, `settings set-permission --action` / `--permission`, `settings biometric --kind` / `--action`, and the `--types` elements. Enums rendered `<choice>`: `device connect --launch-mode`, `content take-screenshot --format`, `o11y --level`, `figma --mssim-mode`.
- **Boolean switches with no `--no-` variant** (`z.boolean().optional()` or `.default(false)`): `device connect --headless` / `--take-over`, `content take-screenshot --include-base64` / `--normalize-status-bar`, `content start-recording --show-touches`, `a11y take-ui-snapshot --interactive-only` / `--off-screen`, `--settle` on **every `interaction` tool**, `interaction input-text --append`, `interaction swipe --precise`, `o11y log-read` / `log-follow --all-processes` / `--include-system`, `o11y log-read` / `log-get-followed --parse-json`, `o11y log-get-followed --drain` (server default `true`; to peek with `drain: false` call via `run execute` / MCP), `settings set-location --clear`, `keyboard dismiss --submit`, `figma compare-screen-with-design --refresh`.
- **The only iOS booleans with a `--no-` form** are `a11y take-ui-snapshot --compact` / `--no-compact` and `--settle` / `--no-settle` (both `.default(true)`). The interaction tools' `--settle` is optional and has NO `--no-settle`.
- **Mutual requirements (server-side errors, not CLI flags):** `device set-posture` takes exactly one of `--posture` / `--angle`; `interaction pinch` needs `--scale` and/or `--rotation-degrees`; `settings set-location` needs `--latitude` + `--longitude` or `--clear`; `sync wait-for --state present|absent` and `interaction scroll --until` need a selector; `a11y find-element` needs `--ref` or a selector; `notification push --payload` must carry an `aps` key.
- **`device connect` and the global `--timeout`:** the CLI aborts a tool call after `--timeout` (default 30000 ms) while the daemon keeps working; a first connect (runner build + start, a boot) can take longer, so examples pass `--timeout 600000` on `device connect`. `device connect --timeout-ms` (5000–1800000) is the tool's own connect timeout, a different flag.
- **`--take-over`** is the user's decision, never the agent's: the default refuses a simulator another live IronBee session holds.
- **How iOS differs from Android (§5):** no `o11y get-http-requests`, no `stub` domain, no `sync wait-for-network-idle`, no `settings set-network` / `set-animations`, no `app broadcast`, no trace-PIN tools; iOS-only tools are `device set-posture`, `notification push`, `settings reset-keychain`. Flag renames on shared tools: `--package-name` → `--bundle-id`; `device connect --serial` / `--avd-name` → `--udid` / `--device-name` (plus `--bundle-id`); `--resource-id` / `--content-desc` → `--identifier` / `--label`; `app install --apk-path` → `--app-path`; `content start-recording --bit-rate-mbps` / `--size` / `--time-limit-sec` → `--codec`; `settings set-text-size --scale` → `--size` (named Dynamic Type sizes); `o11y get-perf-metrics` has no `--activity`; `interaction deep-link` has no app flag. iOS-only flags on shared tools: `device launch-app --args`, `interaction swipe --precise`, `interaction press-key --count`, `keyboard dismiss --submit`, `settings biometric --kind`, the `o11y` log scope flags (`--all-processes`, `--predicate`, `--include-system`, `log-read --last-seconds`), and the `a11y take-ui-snapshot` shaping flags. `interaction press-key` accepts only `HOME`, `ENTER`/`RETURN`, `DELETE`/`DEL`/`BACKSPACE`, `SPACE` (no `BACK`: use `interaction back`). `--headless` applies in both launch modes (iOS opens the Simulator window by default and `--headless` leaves it closed).

---

## 7. Terminal tools: Tool → Allowed CLI flags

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
| **o11y** | get-trace | (see §1 — identical on all seven platforms) |
| **o11y** | get-session-traces | (see §1 — identical on all seven platforms) |
| **o11y** | get-trace-logs | (see §1 — identical on all seven platforms) |
| **o11y** | get-session-logs | (see §1 — identical on all seven platforms) |
| **run** | execute | `code`, `file`, `timeout-ms` |
| **default** | scenario-{add,update,delete,list,search,recorded-actions} | (see §1) |
| **default** | scenario-run | (see §1 — `name`, `args`, `param`, `timeout-ms`, `resume`, `resume-output`, `cache`, `step-by-step`, `refresh`, `persist-cache`) |
| **default** | flush | (see §1 — `timeout-ms`) |
| **secrets** | list | (see §1 — no flags) |
| **jira** | (11 shared tracker tools) | (see §1 — identical on all seven platforms; creds-gated) |
| **linear** | (11 shared tracker tools) | (see §1 — identical on all seven platforms; creds-gated) |

**Terminal-specific notes:**
- `pty start` / `pty run` take `--args` as a **variadic** array (repeated tokens, no JSON parsing: `--args -l`, `--args -e "console.log(1)"`) and `--env` as a **single JSON object** flag (`--env '{"CI":"1"}'`, do NOT split it). The first token after `--args` may start with `-`; a later one may not, so give each further dash-led token its own `--args` (`--args -l --args -i`).
- `pty run --strip-ansi` is `z.boolean().default(true)`, so BOTH `--strip-ansi` and `--no-strip-ansi` are registered. This is the only terminal boolean with a `--no-` form.
- `interaction send-keys --literal` and `content capture --strip-ansi` are `z.boolean().default(false)` — switches only (no `--no-` variant); pass the flag to send `true`.
- `keys` (`interaction send-keys`) is a **variadic** array: repeated tokens, each a literal string or a named key (`--keys "ls -la" Enter`). A JSON array (`--keys '["ls -la","Enter"]'`) arrives as ONE literal token and is typed as is.
- Terminal has **no trace-PIN tools** (`isTraceSupported: false`; iOS has none either, §6), so `o11y new-trace-id` / `get-trace-context` / `set-trace-context` do NOT exist here. The four trace-**read** tools (`o11y get-trace`, `get-session-traces`, `get-trace-logs`, `get-session-logs`) DO — they query the IronBee platform API rather than the platform session, so they are ungated (see §1).

---

## 8. Forbidden patterns (refs + skills must NOT use)

- `--figma-url` (use `--figma-file-key` + `--figma-node-id`)
- `--mssim-weight`, `--image-weight`, `--text-weight` (use `--weights` JSON)
- `--limit-count`, `--limit-from` (use `--limit` JSON with `count`/`from`)
- `--full-page true` or `--full-page false` (boolean = flag only: `--full-page`)
- **browser** scroll: `--direction`, `--amount` (use `--mode`, `--dx`, `--dy`) — NOTE: this is browser-only; the **android** and **ios** `interaction scroll` legitimately use `--direction` (see §5, §6)
- navigation: `--snapshot-interactive-only`, `--snapshot-cursor-interactive` (use `--snapshot-options` JSON, e.g. `'{"interactiveOnly":true,"cursorInteractive":true}'`)
- **browser** get-http-requests: `--status-min`, `--status-max` (use `--status` JSON, e.g. `'{"min":400,"max":599}'`). Conversely, the **node / python / android** `o11y get-http-requests` take a scalar `--status` (single code) and `--url-pattern` — do NOT use the browser `--status '{...}'` object form or `--resource-type` on those platforms.
- **python** probes: do NOT use `--url-pattern` / `--line-number` / `--column-number` on the python CLI — its probe flags are `--file` / `--line` / `--column`. Conversely do NOT use `--file` / `--line` for **node / browser** probe locations (theirs are `--url-pattern` / `--line-number` / `--column-number`). Python has NO `resolve-source-location`.
- node / python o11y: `--drain`, `--include-headers`, `--include-bodies` are `.default(false)` switches — no `--no-` variants; python `debug connect --just-my-code` is switch-only (server default `true`; to force `false`, call via MCP / `run execute`).
- backend `log` filters: do NOT split `--json-filter` / `--coalesce` / `--select` into multiple flags (each is a single object/array param)
- backend `db` writes: do NOT use `--writable` without an `--allow-writes` connection, and do NOT use `db seed` without either an active writable transaction or `--allow-auto-commit`
- backend default headers / metadata: do NOT pass `--headers` / `--metadata` as repeated KV flags — they are single JSON params. `--cookies` (set-cookies) is an array of objects: MCP / `run execute` only.
- backend variadic arrays: do NOT pass `--params`, `--select`, `--sources`, `--subprotocols`, `--header-names`, `--metadata-names`, `--names` as a JSON array (`--params '["x"]'`) — each is variadic (`--params x y`), tokens sent as raw strings. Do NOT show `db seed --rows '[...]'`, `request set-cookies --cookies '[...]'` or object-valued `request grpc --client-messages` as CLI invocations — arrays of objects go through MCP / `run execute`. (Grep: `--(params|select|sources|subprotocols|header-names|metadata-names|names|rows|cookies|client-messages) '\[`.)
- backend `request http` without `--method` (required, no default).
- backend gRPC `--proto-source` stale shapes: `{"kind":"protoFile"…}` and `{"kind":"descriptor","dataBase64"…}` (use `{"kind":"files","paths":[…]}`, `{"kind":"descriptor","path":"…"}`, `{"kind":"reflection"}`); `--streaming-mode clientStream` / `serverStream` (use `client-stream` / `server-stream`).
- backend `request replay --source '{"kind":"curl","value":…}'` (the field is `command`; HAR is `{"kind":"har","filePath":…,"entryIndex":…}`).
- backend multipart file part `fileName` (the field is `filename`).
- backend `{{secret:…}}` references in `request grpc` / `request replay` (or any non-sink tool) — refused at call time.
- legacy / unprefixed CLI binary names: do NOT use `browser-devtools-cli`, `node-devtools-cli`, `python-devtools-cli`, `backend-devtools-cli`, `android-devtools-cli`, `ios-devtools-cli`, `terminal-devtools-cli`, or `browser-devtools-mcp` — the binaries are `ironbee-browser-devtools-cli` (alias `ironbee-devtools-cli`), `ironbee-node-devtools-cli`, `ironbee-python-devtools-cli`, `ironbee-backend-devtools-cli`, `ironbee-android-devtools-cli`, `ironbee-ios-devtools-cli`, `ironbee-terminal-devtools-cli`
- terminal: do NOT pass `--args` (pty start/run) or `--keys` (interaction send-keys) as a JSON array (`--keys '["ls","Enter"]'`, `--args '["-l"]'`) — both are variadic (`--keys ls Enter`, `--args -l`); do NOT split `--env` (a single JSON object) into per-key flags. Do NOT use `--no-literal` or `--no-strip-ansi` on `interaction send-keys` / `content capture` (those fields are `.default(false)`, switch-only); `pty run --no-strip-ansi` IS valid (that field is `.default(true)`).
- scenario-run `--param`: do NOT pass it as a JSON array (`--param '[...]'`) or with comma-joined pairs. It is a **repeatable** `key=value` flag — `--param origin=JFK --param count=3`. A malformed pair (no `=`) or a value that fails coercion to the declared param's type rejects the run.
- scenario-add / scenario-update `--params`: do NOT document a JSON `--params '[...]'` CLI invocation — the auto-derived flag is a variadic string and cannot carry the object-array shape. Declare `params` over MCP (or via `run execute` calling `scenario-add`).
- scenario-run has **no `--scope` flag** (it resolves project-first, then global automatically); do NOT add one. The CRUD scenario tools take `--scope`, but `scenario-run` does not (`scenario-recorded-actions` takes only `--name`).
- scenario-run pause/resume: do NOT document `--no-persist-cache`, `--no-resume`, or `--no-step-by-step` (all three fields are `z.boolean().optional()`, switch-only). Do NOT split `--cache` into `--cache-script` / `--cache-covered-paths` — it is a single JSON object. Do NOT write `--refresh '["a","b"]'` as `--refresh a b` (it is a JSON-parsed single value, not a variadic array).
- scenario-add / scenario-update: do NOT split `--body` / `--setup` / `--teardown` into per-step flags — each is a single JSON object (`--body '{"steps":[…]}'`). `--required-platforms` IS variadic (`--required-platforms browser backend`), NOT JSON.
- scenario-update `--metadata`: do NOT describe it as a wholesale replace — it is a JSON Merge Patch (RFC 7386; `null` deletes a key, omitted keys survive). `--params` IS a wholesale replace — do not mix the two up.
- do NOT claim the four trace-**read** tools (`o11y get-trace`, `get-session-traces`, `get-trace-logs`, `get-session-logs`) are missing on terminal or ios, or that they are gated by `isTraceSupported` / by credentials at registration — `traceToolsFor()` appends them on all seven platforms, and they fail at call time when no `SERVICE_OAUTH_TOKEN` / `SERVICE_API_KEY` is configured.
- backend `db`: do NOT tell users to `npm install better-sqlite3` — SQLite runs on Node's built-in `node:sqlite` (Node >= 22.16.0). `pg` / `mysql2` are still optional peer deps. Same for the `FTS5` search strategy, which no longer needs a native module.
- compose prefixes: do NOT document `ibdt_`-prefixed tool names in a CLI skill — compose is MCP-only and ships no CLI binary.
- `--no-<flag>` for backend boolean fields whose Zod schema is `z.boolean().optional()` without `.default(true)` (e.g. `follow-redirects`, `use-cookie-jar`, `use-default-headers`, `use-default-metadata`, `include-control-frames`, `drain`, `allow-writes`, `allow-auto-commit`, `expect-stream`, `new-trace-id`, `replace`, `include-expired`, `sort-by-timestamp`, `writable`, `parse-json`): only `--<flag>` is registered as a switch. To send `false`, call via MCP / `run execute` instead.
- `--no-<flag>` for android boolean fields (none use `.default(true)`): `headless`, `take-over`, `include-base64`, `normalize-status-bar`, `show-touches`, `append`, `settle`, `parse-json`, `refresh`, `drain`, `include-headers`, `include-bodies`, `clear`, `airplane`, `wifi`, `mobile-data`, `enabled` are switches only — to send `false`, call via MCP / `run execute`. Do NOT split android `o11y log` filters (`--json-filter` / `--coalesce` are single JSON params, `--select` is one variadic flag), and do NOT split android `stub` object flags (`--headers` / `--set-headers`).
- android switches take no value: do NOT write `settings set-animations --enabled false`, `--enabled=false`, `settings set-network --wifi false` / `--airplane false`, or `--settle true`. Animations off / Wi-Fi off / airplane mode off go through `run execute` (`callTool('settings_set-animations', { enabled: false })`).
- android object flags are single JSON params: do NOT split `--crop-to` (content take-screenshot), `--until` (interaction scroll), `--from` / `--to` (interaction drag), `--target` (interaction pinch / multi-finger-tap) or `--extras` (app broadcast) into per-key flags (no `--until-text`, `--from-x`, `--from-ref`, `--target-ref`, `--crop-to-ref`, `--extras-<key>`).
- android array flags are variadic: do NOT pass `a11y audit --types` or `o11y log-read / log-get-followed --select` as a JSON array (`--types '["hitRegion"]'`, `--select '["event","userId"]'`) — write `--types hitRegion duplicateDescription`, `--select event userId`.
- do NOT document `--package-name` as required on android `device launch-app` / `device terminate-app` / `o11y get-perf-metrics`, `--follow-id` as required on `o11y log-get-followed` / `log-stop-follow`, or `--direction` as required on `interaction scroll` (all optional since 0.54.0).
- do NOT claim android `a11y audit` checks contrast, clipped text or text scaling, or that a clean result means the screen is accessible.
- do NOT describe android `app broadcast` as a push notification — it sends an `am broadcast` intent; a Firebase push cannot be faked from outside the app.
- **ios** Android-only flags: do NOT use `--package-name`, `--serial`, `--avd-name`, `--resource-id`, `--content-desc`, `--apk-path`, `--bit-rate-mbps`, `--size` on `content start-recording`, `--time-limit-sec`, `--activity`, or `settings set-text-size --scale` with `ironbee-ios-devtools-cli`. The iOS equivalents are `--bundle-id`, `--udid` / `--device-name`, `--identifier` / `--label` / `--text`, `--app-path`, `--codec`, `settings set-text-size --size <named size>`.
- **ios** Android-only tools: do NOT document `o11y get-http-requests`, `stub mock-http-response` / `intercept-http-request` / `list` / `clear`, `sync wait-for-network-idle`, `settings set-network`, `settings set-animations`, `app broadcast`, or the trace-PIN tools `o11y new-trace-id` / `set-trace-context` / `get-trace-context` as `ironbee-ios-devtools-cli` subcommands (iOS has no network capture and `isTraceSupported` is unset). The trace-READ tools (`o11y get-trace`, `get-session-traces`, `get-trace-logs`, `get-session-logs`) DO exist on iOS.
- **ios** `--no-<flag>`: only `a11y take-ui-snapshot --no-compact` / `--no-settle` are registered. Do NOT use `--no-settle` on `interaction` tools, nor `--no-headless`, `--no-take-over`, `--no-include-base64`, `--no-normalize-status-bar`, `--no-show-touches`, `--no-interactive-only`, `--no-off-screen`, `--no-append`, `--no-precise`, `--no-all-processes`, `--no-include-system`, `--no-parse-json`, `--no-drain`, `--no-clear`, `--no-submit`, `--no-refresh` (switch-only; to send `false` call via `run execute` / MCP).
- **ios** object flags: do NOT split `--crop-to`, `--until`, `--from`, `--to`, `--target`, `--payload`, `--json-filter`, or an object `--coalesce` into per-key flags (no `--until-label`, `--from-x`, `--target-ref`, `--payload-aps`). Each is a single JSON object.
- **ios** variadic arrays: do NOT write `--args`, `--types` or `--select` as JSON arrays (`--types '["contrast"]'`); they are repeated tokens.
- **ios** keys: do NOT use `interaction press-key --key BACK` (or arrow keys, `TAB`, `ESCAPE`) on iOS; use `interaction back` to go back.
- **ios** units: do NOT pass screenshot pixel positions as `--x` / `--y` (or swipe/drag/pinch coordinates); iOS coordinates are points (divide pixels by `pointScale`).
- **ios** `--take-over`: do NOT document `device connect --take-over` as a default or a retry step; it is only for when the user says the other session should lose the simulator.
- jira / linear `--fields` on `create-issue` / `update-issue` / `transition-issue`: a **single JSON object** flag (`--fields '{"customfield_10010":"..."}'`) — do NOT split into per-field flags. Do NOT confuse it with `jira get-issue --fields`, which is a **variadic string array** of field ids/names (`--fields customfield_10010 duedate`) — do NOT document THAT one as JSON.
- jira / linear `report-verification --artifacts` and `--labels` (jira update-issue, linear create/update-issue): **variadic** scalar arrays (`--artifacts shot.png trace.har`, `--labels regression ui`) — NOT JSON arrays.
- jira / linear `--create-bug`: switch only (`z.boolean().optional()`) — no `--no-create-bug`, no `--create-bug true`.
- cross-tracker idioms: linear has NO `--jql` (use `--filter` JSON), NO `--project` / `--issue-type` (use `--team` / `--labels`), NO `transition-issue` / `list-transitions` (use `set-state` / `list-states`), and `report-verification` takes `--state` / `--bug-team` / `--bug-label`; jira has NO `--priority`, NO `set-state` / `list-states`, and `report-verification` takes `--transition` / `--bug-project` / `--bug-issue-type`. Do NOT mix.
- do NOT document the `jira` / `linear` subcommand groups as unconditionally available: each is creds-gated (`JIRA_BASE_URL` + creds / `LINEAR_API_KEY`) and its write tools additionally require `JIRA_WRITE_ENABLED` / `LINEAR_WRITE_ENABLED` (default off ⇒ intake tools only).
- browser navigation `--wait-until networkidle`: the enum is `load` | `domcontentloaded` | `commit` only. The navigation tools' own settle (5 s at most, the page's own requests) replaces it; for every request of the tab use `sync wait-for-network-idle`.
- browser `stub mock-http-response --status` / `--headers` / `--body`: there are no shortcut flags — put them inside the single `--response` JSON (`--response '{"status":500,"body":{...}}'`).
- browser `interaction click --no-include-snapshot` / `--no-animate` (and `--no-animate` on fill / hover / select / press-key / drag): both fields are `z.boolean().optional()`, switch-only. (`--no-include-snapshot` IS valid on the navigation tools, whose field is `.default(true)`; `--no-show-actions` IS valid on `content start-recording`.)
- `toolOutputs` in an `execute` / `scenario-run` response: it does not exist — a call's output is `toolCalls[].output` (with `returnOutput: true`), and a call that threw is `toolCalls[].failed: true`.
- `run execute --timeout-ms` above `900000` (the cap since 0.46.0; it was 120000).
- a `{{secret:…}}` reference in a tool that is no sink (a navigation `--url`, `interaction press-key`, any node / python / android / ios / terminal platform tool): only browser `interaction fill --value` and the backend `request http` / `graphql` / `websocket-open` / `websocket-send` / `db connect` substitute one; `run execute` and the scenario tools only carry it to such a call. Do NOT show a reference to a `headers` secret at all (they are applied automatically and refused when written).
- node / python `debug connect`: do NOT say a second connect errors — the same target named by id (`--container-id`, `--pid`, host + port, node `--ws-url`) reuses the connection, a different target replaces it. Do NOT say a `--process-name` / `--container-name` connect reuses it either: a name-based connect always reconnects and drops the probes and snapshots.
- legacy env-var names in new content: prefer `BROWSER_HTTP_CAPTURE_BUFFER_SIZE`, `ANDROID_HTTP_CAPTURE_BUFFER_SIZE`, `ANDROID_HTTP_CAPTURE_BODY_MAX_BYTES`, `BACKEND_HTTP_HEADERS_REDACT`, `BACKEND_HTTP_BODY_REDACT_KEYS` over their legacy fallbacks (`BROWSER_HTTP_REQUESTS_BUFFER_SIZE`, `ANDROID_HTTP_REQUESTS_BUFFER_SIZE`, `ANDROID_HTTP_BODY_MAX_BYTES`, `BACKEND_REQUEST_HEADERS_REDACT`, `BACKEND_REQUEST_BODY_REDACT_KEYS`) — mention a legacy name only as an explicitly-labelled fallback.

---

## 9. Ref files → tools they document

| Ref file | Tools |
|----------|--------|
| ironbee-browser-devtools-cli/references/content.md | take-screenshot, get-as-html, get-as-text, save-as-pdf, start-recording, stop-recording |
| ironbee-browser-devtools-cli/references/navigation.md | go-to, go-back-or-forward, reload, list-tabs, switch-tab, close-tab |
| ironbee-browser-devtools-cli/references/interaction.md | click, fill, hover, select, press-key, scroll, drag, resize-viewport, resize-window, handle-dialog |
| ironbee-browser-devtools-cli/references/sync.md | wait-for-network-idle |
| ironbee-browser-devtools-cli/references/stub.md | intercept-http-request, mock-http-response, list, clear |
| ironbee-browser-devtools-cli/references/o11y.md | get-web-vitals, get-console-messages, get-http-requests, set-trace-context, get-trace-context, new-trace-id, get-trace, get-session-traces, get-trace-logs, get-session-logs |
| ironbee-browser-devtools-cli/references/a11y.md | take-aria-snapshot, take-ax-tree-snapshot |
| ironbee-browser-devtools-cli/references/debug.md | put-tracepoint, put-logpoint, put-exceptionpoint, list-probes, remove-probe, clear-probes, get-probe-snapshots, clear-probe-snapshots, add-watch, status, resolve-source-location |
| ironbee-browser-devtools-cli/references/react.md | get-component-for-element, get-element-for-component |
| ironbee-browser-devtools-cli/references/figma.md | compare-page-with-design |
| ironbee-browser-devtools-cli/references/execute.md | execute |
| ironbee-browser-devtools-cli/references/secrets.md | list |
| ironbee-browser-devtools-cli/references/jira.md | get-issue, search-issues, list-transitions, download-attachment, add-comment, attach-file, create-issue, update-issue, transition-issue, link-issue, report-verification |
| ironbee-browser-devtools-cli/references/linear.md | get-issue, search-issues, list-states, download-attachment, add-comment, attach-file, create-issue, update-issue, set-state, link-issue, report-verification |
| ironbee-browser-devtools-cli/references/scenario.md | scenario-add, scenario-update, scenario-delete, scenario-list, scenario-search, scenario-recorded-actions, scenario-run, flush |
| ironbee-node-devtools-cli/references/debug.md | connect, disconnect, status, put-tracepoint, put-logpoint, put-exceptionpoint, get-probe-snapshots, clear-probe-snapshots, list-probes, remove-probe, clear-probes, add-watch, get-logs, resolve-source-location |
| ironbee-node-devtools-cli/references/o11y.md | get-http-requests, clear-http-requests, new-trace-id, set-trace-context, get-trace-context, get-trace, get-session-traces, get-trace-logs, get-session-logs |
| ironbee-node-devtools-cli/references/scenario.md | scenario-add, scenario-update, scenario-delete, scenario-list, scenario-search, scenario-recorded-actions, scenario-run, flush |
| ironbee-node-devtools-cli/references/execute.md | execute |
| ironbee-node-devtools-cli/references/secrets.md | list |
| ironbee-node-devtools-cli/references/jira.md | get-issue, search-issues, list-transitions, download-attachment, add-comment, attach-file, create-issue, update-issue, transition-issue, link-issue, report-verification |
| ironbee-node-devtools-cli/references/linear.md | get-issue, search-issues, list-states, download-attachment, add-comment, attach-file, create-issue, update-issue, set-state, link-issue, report-verification |
| ironbee-python-devtools-cli/references/debug.md | connect, disconnect, status, put-tracepoint, put-logpoint, put-exceptionpoint, get-probe-snapshots, clear-probe-snapshots, list-probes, remove-probe, clear-probes, add-watch, get-logs, dump-threads |
| ironbee-python-devtools-cli/references/o11y.md | get-http-requests, clear-http-requests, new-trace-id, set-trace-context, get-trace-context, get-trace, get-session-traces, get-trace-logs, get-session-logs |
| ironbee-python-devtools-cli/references/scenario.md | scenario-add, scenario-update, scenario-delete, scenario-list, scenario-search, scenario-recorded-actions, scenario-run, flush |
| ironbee-python-devtools-cli/references/execute.md | execute |
| ironbee-python-devtools-cli/references/secrets.md | list |
| ironbee-python-devtools-cli/references/jira.md | get-issue, search-issues, list-transitions, download-attachment, add-comment, attach-file, create-issue, update-issue, transition-issue, link-issue, report-verification |
| ironbee-python-devtools-cli/references/linear.md | get-issue, search-issues, list-states, download-attachment, add-comment, attach-file, create-issue, update-issue, set-state, link-issue, report-verification |
| ironbee-backend-devtools-cli/references/request.md | http, grpc, grpc-describe, openapi-list-operations, openapi-get-operation, graphql, replay, websocket-open, websocket-send, websocket-receive, websocket-close, websocket-list, set-default-headers, clear-default-headers, list-default-headers, set-default-metadata, clear-default-metadata, list-default-metadata, set-cookies, list-cookies, clear-cookies |
| ironbee-backend-devtools-cli/references/log.md | register-source, unregister-source, list-sources, check-source, read, read-multi, follow, get-followed, stop-follow |
| ironbee-backend-devtools-cli/references/db.md | connect, disconnect, list-connections, list-tables, describe-table, query, snapshot, diff, watch-changes, get-changes, transaction-begin, transaction-commit, transaction-rollback, seed, run-script |
| ironbee-backend-devtools-cli/references/o11y.md | new-trace-id, set-trace-context, get-trace-context, get-trace, get-session-traces, get-trace-logs, get-session-logs |
| ironbee-backend-devtools-cli/references/scenario.md | scenario-add, scenario-update, scenario-delete, scenario-list, scenario-search, scenario-recorded-actions, scenario-run, flush |
| ironbee-backend-devtools-cli/references/execute.md | execute |
| ironbee-backend-devtools-cli/references/secrets.md | list |
| ironbee-backend-devtools-cli/references/jira.md | get-issue, search-issues, list-transitions, download-attachment, add-comment, attach-file, create-issue, update-issue, transition-issue, link-issue, report-verification |
| ironbee-backend-devtools-cli/references/linear.md | get-issue, search-issues, list-states, download-attachment, add-comment, attach-file, create-issue, update-issue, set-state, link-issue, report-verification |
| ironbee-android-devtools-cli/references/device.md | connect, disconnect, status, list-targets, launch-app, terminate-app, set-orientation |
| ironbee-android-devtools-cli/references/content.md | take-screenshot, start-recording, stop-recording, compare-screenshots, make-contact-sheet |
| ironbee-android-devtools-cli/references/a11y.md | take-ui-snapshot, find-element, audit |
| ironbee-android-devtools-cli/references/interaction.md | tap, double-tap, long-press, swipe, scroll, input-text, press-key, back, deep-link, drag, pinch, multi-finger-tap |
| ironbee-android-devtools-cli/references/o11y.md | log-read, log-follow, log-get-followed, log-stop-follow, get-http-requests, get-perf-metrics, new-trace-id, set-trace-context, get-trace-context, get-trace, get-session-traces, get-trace-logs, get-session-logs |
| ironbee-android-devtools-cli/references/stub.md | mock-http-response, intercept-http-request, list, clear |
| ironbee-android-devtools-cli/references/sync.md | wait-for, wait-for-network-idle |
| ironbee-android-devtools-cli/references/figma.md | compare-screen-with-design |
| ironbee-android-devtools-cli/references/alert.md | get, accept, dismiss |
| ironbee-android-devtools-cli/references/settings.md | set-permission, set-appearance, set-text-size, set-location, set-animations, biometric, set-network |
| ironbee-android-devtools-cli/references/app.md | install, uninstall, clear-data, broadcast |
| ironbee-android-devtools-cli/references/clipboard.md | read, write |
| ironbee-android-devtools-cli/references/keyboard.md | status, dismiss |
| ironbee-android-devtools-cli/references/scenario.md | scenario-add, scenario-update, scenario-delete, scenario-list, scenario-search, scenario-recorded-actions, scenario-run, flush |
| ironbee-android-devtools-cli/references/execute.md | execute |
| ironbee-android-devtools-cli/references/secrets.md | list |
| ironbee-android-devtools-cli/references/jira.md | get-issue, search-issues, list-transitions, download-attachment, add-comment, attach-file, create-issue, update-issue, transition-issue, link-issue, report-verification |
| ironbee-android-devtools-cli/references/linear.md | get-issue, search-issues, list-states, download-attachment, add-comment, attach-file, create-issue, update-issue, set-state, link-issue, report-verification |
| ironbee-ios-devtools-cli/references/device.md | connect, disconnect, status, list-targets, launch-app, terminate-app, set-orientation, set-posture |
| ironbee-ios-devtools-cli/references/content.md | take-screenshot, start-recording, stop-recording, compare-screenshots, make-contact-sheet |
| ironbee-ios-devtools-cli/references/a11y.md | take-ui-snapshot, find-element, audit |
| ironbee-ios-devtools-cli/references/interaction.md | tap, double-tap, long-press, input-text, swipe, scroll, press-key, back, deep-link, drag, pinch, multi-finger-tap |
| ironbee-ios-devtools-cli/references/alert.md | get, accept, dismiss |
| ironbee-ios-devtools-cli/references/o11y.md | log-read, log-follow, log-get-followed, log-stop-follow, get-perf-metrics, get-trace, get-session-traces, get-trace-logs, get-session-logs |
| ironbee-ios-devtools-cli/references/settings.md | set-appearance, set-text-size, set-permission, set-location, biometric, reset-keychain |
| ironbee-ios-devtools-cli/references/sync.md | wait-for |
| ironbee-ios-devtools-cli/references/keyboard.md | status, dismiss |
| ironbee-ios-devtools-cli/references/clipboard.md | read, write |
| ironbee-ios-devtools-cli/references/app.md | install, uninstall, clear-data |
| ironbee-ios-devtools-cli/references/notification.md | push |
| ironbee-ios-devtools-cli/references/figma.md | compare-screen-with-design |
| ironbee-ios-devtools-cli/references/scenario.md | scenario-add, scenario-update, scenario-delete, scenario-list, scenario-search, scenario-recorded-actions, scenario-run, flush |
| ironbee-ios-devtools-cli/references/execute.md | execute |
| ironbee-ios-devtools-cli/references/secrets.md | list |
| ironbee-ios-devtools-cli/references/jira.md | get-issue, search-issues, list-transitions, download-attachment, add-comment, attach-file, create-issue, update-issue, transition-issue, link-issue, report-verification |
| ironbee-ios-devtools-cli/references/linear.md | get-issue, search-issues, list-states, download-attachment, add-comment, attach-file, create-issue, update-issue, set-state, link-issue, report-verification |
| ironbee-terminal-devtools-cli/references/pty.md | start, stop, run, signal, resize, list |
| ironbee-terminal-devtools-cli/references/interaction.md | send-keys, send-text |
| ironbee-terminal-devtools-cli/references/content.md | capture, get-cursor |
| ironbee-terminal-devtools-cli/references/sync.md | wait-for, wait-for-idle |
| ironbee-terminal-devtools-cli/references/o11y.md | get-trace, get-session-traces, get-trace-logs, get-session-logs |
| ironbee-terminal-devtools-cli/references/scenario.md | scenario-add, scenario-update, scenario-delete, scenario-list, scenario-search, scenario-recorded-actions, scenario-run, flush |
| ironbee-terminal-devtools-cli/references/execute.md | execute |
| ironbee-terminal-devtools-cli/references/secrets.md | list |
| ironbee-terminal-devtools-cli/references/jira.md | get-issue, search-issues, list-transitions, download-attachment, add-comment, attach-file, create-issue, update-issue, transition-issue, link-issue, report-verification |
| ironbee-terminal-devtools-cli/references/linear.md | get-issue, search-issues, list-states, download-attachment, add-comment, attach-file, create-issue, update-issue, set-state, link-issue, report-verification |

---

## 10. Check steps (run repeatedly)

Scope: all files under `skills/` (refs + SKILL.md), **excluding** this file (CHECK_PLAN.md).

1. **Forbidden grep:** Search `skills/` for forbidden patterns; fix any match in refs or SKILL.md.
   - Patterns: `--figma-url`, `--mssim-weight`, `--image-weight`, `--text-weight`, `--limit-count`, `--limit-from`, `--full-page true`, `--full-page false`, `scroll.*--direction`, `scroll.*--amount`, `--snapshot-interactive-only`, `--snapshot-cursor-interactive`, `--status-min`, `--status-max`, `--create-bug true`, `--create-bug false`, `--no-create-bug`, jira/linear cross-tracker idioms (`linear .*--jql`, `linear .*--issue-type`, `jira .*--priority`, `jira set-state`, `linear transition-issue`), legacy binary names (`browser-devtools-cli`, `node-devtools-cli`, `python-devtools-cli`, `backend-devtools-cli`, `android-devtools-cli`, `ios-devtools-cli`, `terminal-devtools-cli`, `browser-devtools-mcp`) without `ironbee-` prefix, `--cache-script`, `better-sqlite3`, `ibdt_` in any CLI skill, `--wait-until networkidle`, `toolOutputs`, browser `stub mock-http-response` with `--body` / `--status` / `--headers`, `interaction click --no-include-snapshot`, `--no-animate`, `--no-settle` outside `a11y take-ui-snapshot` (ios), `--no-enabled`, `--no-take-over`, `--enabled false`, `--settle true`, `--until-text`, `--from-x`, JSON arrays on variadic flags (`--(params|select|sources|subprotocols|header-names|metadata-names|names|rows|cookies|client-messages|types|args|keys) '\[`, minus the documented exceptions in step 3), `request http` without `--method`, `"kind":"protoFile"`, `"kind":"descriptor","dataBase64"` (a raw HTTP body or a binary WebSocket frame legitimately uses `dataBase64`), `clientStream`, `serverStream`, `fileName`.
   - `--no-persist-cache` (and any other `--no-<flag>` for a switch-only field) is forbidden **as a usable flag**, not as an explicit denial: a table cell reading "there is no `--no-persist-cache`" is correct and follows the existing `--no-drain` convention in the backend `log` / `db` refs. Flag matches inside such a denial.
   - For scroll, only the **browser** `interaction scroll` tool is forbidden `--direction`/`--amount`; navigation `go-back-or-forward --direction` is allowed, and the **android** and **ios** `interaction scroll` legitimately use `--direction` (exclude `ironbee-android-devtools-cli/` and `ironbee-ios-devtools-cli/` from the scroll grep, or whitelist their `--direction up|down|left|right`).
2. **§9 vs refs:** Each ref path in §9 must exist under `skills/`. Each ref's content (sections/headings) must cover the tools listed in §9 for that ref (no tool in §9 missing from the ref, no ref file missing from §9).
3. **Ref argument tables:** In each ref under `ironbee-browser-devtools-cli/references/`, `ironbee-node-devtools-cli/references/`, `ironbee-python-devtools-cli/references/`, `ironbee-backend-devtools-cli/references/`, `ironbee-android-devtools-cli/references/`, `ironbee-ios-devtools-cli/references/`, and `ironbee-terminal-devtools-cli/references/`, every `| \`--...\` |` must be an allowed flag for the tool(s) that ref documents. Object/array params (limit, weights, margin, response, modifications, headers, set-headers, query, body, metadata, metadata-match, request, client-messages, proto-source, source, overrides, subprotocols, header-names, metadata-names, cookies, names, json-filter, coalesce, select, sources, params, rows, persisted-query, data, args, env, keys, filter, fields (jira/linear create/update/transition — object), body, setup, teardown, cache (scenario), crop-to, until, from, to, target, extras, payload (android / ios), and any other object in §1–§7) must be a single `--param`, not split (e.g. no --limit-count, no --limit-from). **Exception:** `scenario-run --param` is intentionally a repeatable `key=value` flag (`--param origin=JFK --param count=3`), and `scenario-add`/`scenario-update --params` is a variadic-string flag documented as declare-via-MCP — neither is the "single JSON" form, so do not flag their documented usage (see §1 scenario notes). Likewise the **variadic scalar arrays** — jira/linear `jira get-issue --fields`, `report-verification --artifacts`, `--labels`, scenario's `--required-platforms`, backend `--params` / `--select` / `--sources` / `--subprotocols` / `--header-names` / `--metadata-names` / `--names`, android / ios `--select` / `--types`, ios `device launch-app --args`, terminal `pty start` / `pty run --args` and `interaction send-keys --keys` — are correctly documented as repeated tokens, not JSON (see the §1, §4, §5, §6, §7 notes); `scenario-run --refresh` / `--resume-output` are single JSON-parsed values (`--refresh true`, `--refresh '["fill-form"]'`), not variadic.
4. **Skill examples:** Every `ironbee-browser-devtools-cli` / `ironbee-node-devtools-cli` / `ironbee-python-devtools-cli` / `ironbee-backend-devtools-cli` / `ironbee-android-devtools-cli` / `ironbee-ios-devtools-cli` / `ironbee-terminal-devtools-cli` command in SKILL.md files and refs must use only allowed flags, and only subcommands that exist on that binary; booleans as flag only (e.g. `--full-page` not `--full-page true`). Object params in examples must use single `--param` with JSON (e.g. `--limit '{"count":10,"from":"end"}'`); array params use repeated tokens (e.g. `--keys ls Enter`).
5. **Run 3 full passes;** if any pass finds an issue, fix and re-run from step 1.

**Maintenance:** When MCP adds or renames tools, update §1–§7 (allowed flags) and §9 (ref → tools) so the plan stays the source of truth for checks. A walk of every binary's `--help` (`<group> --help`, then `<group> <command> --help`) gives the exact subcommand and flag list to compare §1–§7 against; env-gated tools (`FIGMA_ACCESS_TOKEN`, `BROWSER_FOLLOW_NEW_TABS=true`, `BROWSER_DIALOG_MODE=hold`, jira/linear creds + `*_WRITE_ENABLED`) only show up when their gate is set.
