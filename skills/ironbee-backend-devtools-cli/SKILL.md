---
name: ironbee-backend-devtools-cli
description: CLI for backend service verification — drive HTTP/1.1+HTTP/2, gRPC, GraphQL, and WebSocket endpoints; look up OpenAPI / Swagger operations and describe gRPC services (server reflection, .proto files or descriptor sets) before calling them; capture logs from file, Docker, and Kubernetes sources; and verify state against Postgres, MySQL, or SQLite databases with snapshot/diff and change-feed primitives. Use when the user needs to call backend APIs over any of those protocols, read an API contract without pulling the whole document into context, assert on log lines or database rows, replay captured curl/HAR requests, manage session-scoped cookies/default headers, use run secrets via {{secret:NAME.FIELD}} references, or correlate flows with W3C trace ids. Also covers the creds-gated Jira and Linear issue-tracker domains: fetch/search issues, download attachments, attach evidence, comment, transition/set state, and report verification results back to the tracker.
allowed-tools: Bash(ironbee-backend-devtools-cli:*)
---

# IronBee Backend DevTools CLI

Command-line interface for the **backend platform** of [IronBee DevTools](https://github.com/ironbee-ai/ironbee-devtools). Talks to backend services over their wire protocols (HTTP, gRPC, GraphQL, WebSocket), reads their contracts (OpenAPI documents, gRPC descriptors), captures logs from file / Docker / Kubernetes sources, and verifies state against Postgres / MySQL / SQLite databases. Runtime- and language-agnostic — it binds to protocols, not frameworks.

For browser automation use [`ironbee-browser-devtools-cli`](../ironbee-browser-devtools-cli/SKILL.md). For Node.js inspector-based debugging use [`ironbee-node-devtools-cli`](../ironbee-node-devtools-cli/SKILL.md).

## Installation

```bash
# Install this skill (skills.sh)
npx skills add ironbee-ai/ironbee-devtools-skills

# Install the CLI binary (same package as the rest of IronBee DevTools)
npm install -g @ironbee-ai/devtools
```

Requires **Node.js >= 22.16.0** (`engines.node` in the package): the backend `db` domain's SQLite engine and the `FTS5` scenario-search strategy run on Node's built-in `node:sqlite`, which replaced the last native dependency.


## Port note

All IronBee DevTools CLIs default to daemon port `2020`. If you run more than one daemon at a time, give the backend daemon its own port (browser 2020, node 2021, backend 2022, android 2023, terminal 2024, python 2025 by convention):

```bash
PLATFORM=backend ironbee-backend-devtools-cli daemon start --port 2022
ironbee-backend-devtools-cli --port 2022 request http --url "https://api.example.com/health" --method GET
```

## Quick Start

```bash
# 1. Start daemon (if not running)
ironbee-backend-devtools-cli daemon start

# 2. Call an HTTP endpoint (--method is required)
ironbee-backend-devtools-cli --json request http --url "https://api.example.com/health" --method GET

# 3. Capture logs around a request (file source)
ironbee-backend-devtools-cli log register-source --name app --type file --path /var/log/app.log
ironbee-backend-devtools-cli --json log read --source app --tail 100 --level ERROR

# 4. Verify a database row changed after the operation
ironbee-backend-devtools-cli db connect --name main --type postgres --connection-string-env DATABASE_URL
ironbee-backend-devtools-cli --json db query --connection main --sql 'SELECT id, status FROM orders WHERE id = $1' --params abc-123
```

## Global Options

| Option | Description | Default |
|--------|-------------|---------|
| `--port <number>` | Daemon server port | `2020` |
| `--session-id <string>` | Session id (cookies, default headers, default gRPC metadata, cached OpenAPI documents, WS connections, log followers, db connections / snapshots / watchers, trace pin all live in the session) | auto |
| `--json` | Output as JSON (recommended for AI) | `false` |
| `--quiet` | Suppress log messages | `false` |
| `--verbose` | Enable debug output | `false` |
| `--timeout <ms>` | How long the CLI waits for a tool's answer (`0` = no limit). Keep it above the tool wait in force (`--timeout-ms`, `--wait-ms`), a tool's default included, since a 30000 default would otherwise be cut first: when it runs out the CLI fails with "The operation was aborted due to timeout" while the daemon finishes the call | `30000` |

**AI Agent Recommended:**

```bash
ironbee-backend-devtools-cli --json --quiet --session-id "verify-session" <command>
```

## Tool Domains

| Domain | Description | Reference |
|--------|-------------|-----------|
| request | HTTP / gRPC / GraphQL / WebSocket calls, gRPC service description (`grpc-describe`), OpenAPI contract lookup (`openapi-list-operations`, `openapi-get-operation`), cookies, default headers/metadata, curl/HAR replay | [request](./references/request.md) |
| log | File / Docker / Kubernetes log capture: read, follow, multi-source, filtering, JSON parsing, coalescing | [log](./references/log.md) |
| db | Postgres / MySQL / SQLite verification: query, snapshot/diff, watch-changes, transactions, seed, run-script | [db](./references/db.md) |
| o11y | Session-pinned W3C trace context (`traceparent` auto-injection) + reading spans and log records back from the IronBee platform (get-trace, get-session-traces, get-trace-logs, get-session-logs) | [o11y](./references/o11y.md) |
| secrets | Run secrets: `secrets list` shows the secrets this run was seeded with and the `{{secret:NAME.FIELD}}` reference to write in place of a value, never the value | [secrets](./references/secrets.md) |
| scenario | Reusable step-based (or legacy single-script) flows — add, update, delete, list, search, recorded-actions, run; `scenario-run` is a direct subcommand with pause/resume for `llm-action` steps and an optional typed `params` contract. Identical surface on every platform CLI; `default flush` waits for background reporting before a run ends | [scenario](./references/scenario.md) |
| execute | Batch JavaScript execution (run execute; CLI and MCP). **Note:** the `page` binding is browser-only; on backend only `callTool` is available inside the VM. | [execute](./references/execute.md) |
| jira | Jira issue tracker: intake, evidence, outcome, verification report (creds-gated shared domain; writes opt-in) | [jira](./references/jira.md) |
| linear | Linear issue tracker: intake, evidence, outcome, verification report (creds-gated shared domain; writes opt-in) | [linear](./references/linear.md) |

**Jira / Linear** are platform-agnostic shared issue-tracker domains (like scenario/execute) — registered on every platform CLI, but **only when credentials are configured**: jira needs `JIRA_BASE_URL` plus `JIRA_EMAIL` + `JIRA_API_TOKEN` (Cloud) or `JIRA_PAT` (Server/DC); linear needs `LINEAR_API_KEY`. Without creds the `jira` / `linear` subcommand group does not exist. Write tools (add-comment, attach-file, create/update-issue, transition-issue / set-state, link-issue, report-verification) additionally require `JIRA_WRITE_ENABLED=true` / `LINEAR_WRITE_ENABLED=true` (default off ⇒ read-only intake tools only). Close the loop after a verification run: `ironbee-backend-devtools-cli jira report-verification --key PROJ-123 --result pass --report "..." --artifacts ./artifacts/evidence.png` (linear: same shape with `--state` instead of `--transition`). See [jira](./references/jira.md) / [linear](./references/linear.md).

## Key concepts

**4xx / 5xx and gRPC non-OK status are normal results, not errors.** The response `error` field is populated by transport-level failures and by a request the run refused to send: on `request http` / `graphql` / `replay` its `code` is `NETWORK` / `TIMEOUT` / `DNS` / `TLS` / `ABORT` / `BLOCKED`. `request grpc` reports a transport failure in `status` instead: an unreachable target is `status.code: 14` (`UNAVAILABLE`, or `4` `DEADLINE_EXCEEDED`) with no `error`, except with `--proto-source '{"kind":"reflection"}'`, where it is `error.code: "REFLECTION_UNAVAILABLE"`. The agent decides whether a given result counts as a failure for its task.

**Read the contract first.** When the API publishes an OpenAPI / Swagger document, read it with `request openapi-list-operations` (the index) and `request openapi-get-operation` (one operation, `$ref`s followed) instead of fetching it with `request http`: the document stays out of the conversation and only the operations you exercise come into it. For gRPC, `request grpc-describe` lists services, methods and message shapes; `--proto-source '{"kind":"reflection"}'` needs no `.proto` files, only a server that exposes reflection.

**Egress allowlist.** With `BACKEND_ALLOWED_DOMAINS` set (comma list), every outbound target is checked before a socket opens — subdomains of a listed host match, ports are ignored, and **loopback is not implicitly allowed** (list `localhost` explicitly). `request http` / `graphql` / `replay` and an OpenAPI document URL are checked **per redirect hop** and report `error.code: "BLOCKED"` without consuming retries; `request grpc` / `grpc-describe` report the same on their `host:port` target; `request websocket-open` and `db connect` throw instead (sqlite is exempt — it is a local file). Log sources are not covered.

**Egress proxy.** With `BACKEND_PROXY_SERVER` set, every HTTP, WebSocket and gRPC connection goes through that proxy as a CONNECT tunnel, loopback included (gRPC still honours `no_grpc_proxy` / `no_proxy`); `db connect` stays direct. No client opens a Unix socket: `websocket-open` takes only `ws:` / `wss:`, a gRPC target only `host[:port]` (else `error.code: "INVALID_TARGET"`), and a Postgres / MySQL connection string must be an absolute URI with a host.

**Cookie jar** is shared across HTTP requests within a session (RFC 6265 host/path scoping). Login flows work transparently — the jar captures `Set-Cookie`; `request list-cookies` inspects it, `request clear-cookies` drops entries, `request set-cookies` seeds it (an array of objects, so call it through `run execute`).

**Host-scoped default headers / target-scoped gRPC metadata** merge into every matching call: `request set-default-headers`, `request set-default-metadata`. Auth tokens stay scoped to the host/target you pinned them to. A default-header host includes a non-default port (`localhost:3000`). The embedding environment may have **pre-seeded** default headers for a host: they apply underneath yours, `request list-default-headers` shows them, and you cannot replace or clear them. `appliedDefaultHeaders` in each response lists the defaults that actually went on the wire.

**Run secrets.** A run may be seeded with secrets the agent can use but never see. `secrets list` gives each secret's `{{secret:NAME.FIELD}}` reference; write it in place of the value into `request http`, `request graphql`, `request websocket-open`, `request websocket-send` or `db connect`. It is substituted only for the secret's bound hosts; any other use (another tool such as `request grpc` or `request replay`, an unbound host, plain `http` to a non-loopback host) is refused with a tool error. `run execute` code and scenario arguments may carry a reference to one of those five tools. `headers` secrets are applied to requests automatically and have no reference. See [secrets](./references/secrets.md).

**W3C trace propagation** auto-injects `traceparent` on every `request_*` call. Pin a session trace id once with `o11y new-trace-id` (or `o11y set-trace-context`) and every subsequent request uses it as the correlation root. Per-call `--trace-id` overrides the pin; `_metadata.traceId` from the MCP client outranks the pin too.

**SQLite needs no driver** — it runs on Node's built-in `node:sqlite` (hence `engines.node >= 22.16.0`); Postgres (`pg`) and MySQL (`mysql2`) remain optional peer deps loaded on first use.

**Readonly database access by default.** `db query` and `db snapshot` only accept SELECT-like statements (parser + server-side `READ ONLY`). To write, open the connection with `--allow-writes` and use `db transaction-begin --writable` + `db seed` / `db run-script` + `db transaction-rollback` (or `commit`). Column-name redaction (`password`, `token`, `api_key`, …) is applied to every result path; nested JSON values are walked too.

**Array flags are variadic.** `--params`, `--select`, `--sources`, `--subprotocols`, `--header-names`, `--names` take repeated tokens (`--params cust-1 42`), each sent as a string — not a JSON array. An array of objects (`db seed --rows`, `request set-cookies --cookies`) cannot be built from the CLI: use `run execute`.

## CLI Management Commands

### Daemon

```bash
ironbee-backend-devtools-cli daemon status
ironbee-backend-devtools-cli daemon start
ironbee-backend-devtools-cli daemon stop
ironbee-backend-devtools-cli daemon restart
ironbee-backend-devtools-cli daemon info
```

### Session

```bash
ironbee-backend-devtools-cli session list
ironbee-backend-devtools-cli session info <session-id>
ironbee-backend-devtools-cli session delete <session-id>
```

### Tools

```bash
ironbee-backend-devtools-cli tools list
ironbee-backend-devtools-cli tools search <query>
ironbee-backend-devtools-cli tools info <tool-name>
```

### Config & Updates

```bash
ironbee-backend-devtools-cli config
ironbee-backend-devtools-cli update --check
```

## Examples

### Simple HTTP call with JSON body

```bash
ironbee-backend-devtools-cli --json request http \
  --url "https://api.example.com/orders" \
  --method POST \
  --body '{"kind":"json","value":{"sku":"ABC","qty":2}}' \
  --auth '{"kind":"bearer","token":"<token>"}'
```

### Credential from a run secret

```bash
# Find the reference (never the value)
ironbee-backend-devtools-cli --json secrets list

# Write it where the value goes; it is substituted only for the secret's bound host
ironbee-backend-devtools-cli --json request http \
  --url "https://api.example.com/me" --method GET \
  --headers '{"Authorization":"Bearer {{secret:api.token}}"}'
```

### Login flow with shared cookie jar

```bash
SESSION="--session-id login-flow"

# Log in — server sets cookies, jar captures them
ironbee-backend-devtools-cli $SESSION request http \
  --url "https://api.example.com/login" \
  --method POST \
  --body '{"kind":"form","fields":{"email":"u@example.com","password":"pw"}}'

# Subsequent calls re-use the jar automatically (useCookieJar defaults to true)
ironbee-backend-devtools-cli $SESSION --json request http --url "https://api.example.com/me" --method GET
```

### OpenAPI: find the operation, then call it

```bash
# Index of the contract, narrowed to one tag
ironbee-backend-devtools-cli --json request openapi-list-operations \
  --source "https://api.example.com/openapi.json" --tag orders

# One operation: parameters, request body, responses ($refs followed to --ref-depth)
ironbee-backend-devtools-cli --json request openapi-get-operation \
  --source "https://api.example.com/openapi.json" --operation-id createOrder

# Send it
ironbee-backend-devtools-cli --json request http --url "https://api.example.com/orders" --method POST \
  --body '{"kind":"json","value":{"sku":"ABC","qty":2}}'
```

### gRPC: describe over reflection, then call

```bash
# Services and method signatures, straight from the server
ironbee-backend-devtools-cli --json request grpc-describe \
  --target "api.example.com:443" --proto-source '{"kind":"reflection"}'

# Message shapes of one service (field names as request expects them)
ironbee-backend-devtools-cli --json request grpc-describe \
  --target "api.example.com:443" --proto-source '{"kind":"reflection"}' --service "orders.v1.OrderService"

# Unary call, descriptors again from reflection
ironbee-backend-devtools-cli --json request grpc \
  --target "api.example.com:443" \
  --service "orders.v1.OrderService" \
  --method "GetOrder" \
  --proto-source '{"kind":"reflection"}' \
  --request '{"orderId":"abc-123"}' \
  --metadata '{"authorization":"Bearer <token>"}'
```

### gRPC unary call (via .proto file)

```bash
ironbee-backend-devtools-cli --json request grpc \
  --target "api.example.com:443" \
  --service "orders.v1.OrderService" \
  --method "GetOrder" \
  --proto-source '{"kind":"files","paths":["./protos/orders.proto"],"importPaths":["./protos"]}' \
  --request '{"orderId":"abc-123"}'
```

### GraphQL query

```bash
ironbee-backend-devtools-cli --json request graphql \
  --url "https://api.example.com/graphql" \
  --query 'query($id: ID!) { order(id: $id) { id status } }' \
  --variables '{"id":"abc-123"}' \
  --operation-name "OrderById"
```

### WebSocket session

```bash
SESSION="--session-id ws-test"

# Open connection — returns connectionId
ironbee-backend-devtools-cli $SESSION --json request websocket-open \
  --url "wss://api.example.com/stream" \
  --subprotocols v1.events

# Send a frame
ironbee-backend-devtools-cli $SESSION request websocket-send \
  --connection-id "<id>" \
  --data '{"kind":"json","value":{"subscribe":"orders"}}'

# Drain buffered messages (wait up to 5s, max 50)
ironbee-backend-devtools-cli $SESSION --json request websocket-receive \
  --connection-id "<id>" --max-count 50 --timeout-ms 5000

# Close
ironbee-backend-devtools-cli $SESSION request websocket-close --connection-id "<id>"
```

### Replay a captured curl command

```bash
ironbee-backend-devtools-cli --json request replay \
  --source '{"kind":"curl","command":"curl -X POST https://api.example.com/orders -d ..."}' \
  --overrides '{"headers":{"Authorization":"Bearer <new-token>"}}'
```

### Log capture around a request (correlated by trace id)

```bash
SESSION="--session-id correlated-flow"

# Pin a fresh trace id on the session
TRACE=$(ironbee-backend-devtools-cli $SESSION --json o11y new-trace-id | jq -r .traceId)

# Register the app log file and start following BEFORE the request
ironbee-backend-devtools-cli $SESSION log register-source --name app --type file --path /var/log/app.log
FOLLOW=$(ironbee-backend-devtools-cli $SESSION --json log follow --source app --max-buffer-lines 1000 | jq -r .followId)

# Trigger the operation
ironbee-backend-devtools-cli $SESSION request http --url "https://api.example.com/orders" --method POST --body '{"kind":"json","value":{}}'

# Drain just the lines tagged with our trace id
ironbee-backend-devtools-cli $SESSION --json log get-followed \
  --follow-id "$FOLLOW" --drain --pattern "$TRACE" --parse-json --select timestamp level msg

ironbee-backend-devtools-cli $SESSION log stop-follow --follow-id "$FOLLOW"
```

### Database verification via snapshot + diff

```bash
SESSION="--session-id db-verify"

# Connect with creds in env (preferred — never enters agent context)
ironbee-backend-devtools-cli $SESSION db connect --name main --type postgres --connection-string-env DATABASE_URL

# Snapshot the affected rows BEFORE the request
BEFORE=$(ironbee-backend-devtools-cli $SESSION --json db snapshot \
  --connection main --table orders --where 'customer_id = $1' --params cust-1 | jq -r .snapshotId)

# Trigger
ironbee-backend-devtools-cli $SESSION request http --url "https://api.example.com/orders" --method POST --body '{"kind":"json","value":{"customer_id":"cust-1"}}'

# Snapshot AFTER
AFTER=$(ironbee-backend-devtools-cli $SESSION --json db snapshot \
  --connection main --table orders --where 'customer_id = $1' --params cust-1 | jq -r .snapshotId)

# Diff — added / removed / changed rows keyed by PK
ironbee-backend-devtools-cli $SESSION --json db diff --from "$BEFORE" --to "$AFTER"
```

### Writable transaction (test fixtures, always rollback)

```bash
SESSION="--session-id fixtures"

ironbee-backend-devtools-cli $SESSION db connect --name main --type postgres --connection-string-env TEST_DATABASE_URL --allow-writes

ironbee-backend-devtools-cli $SESSION db transaction-begin --connection main --writable
# db seed takes an array of row objects, so it goes through run execute
ironbee-backend-devtools-cli $SESSION run execute --code "return await callTool('db_seed', { connection: 'main', table: 'users', rows: [{ id: 'u1', email: 'a@example.com' }, { id: 'u2', email: 'b@example.com' }] }, true);"
# ... run requests / verifications ...
ironbee-backend-devtools-cli $SESSION db transaction-rollback --connection main
```

## Interactive Mode

```bash
ironbee-backend-devtools-cli interactive
```

## Shell Completions

```bash
eval "$(ironbee-backend-devtools-cli completion bash)"
eval "$(ironbee-backend-devtools-cli completion zsh)"
```
