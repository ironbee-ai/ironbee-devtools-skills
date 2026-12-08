---
name: backend-testing
description: Test backend services end-to-end. Use when the user wants to drive HTTP/gRPC/GraphQL/WebSocket endpoints against a real server, look up the operation to call in an OpenAPI / Swagger contract or describe a gRPC service (server reflection or .proto files) first, correlate requests with server logs (file/Docker/Kubernetes), verify database side-effects with snapshot/diff or watch-changes, replay captured curl/HAR requests, use run secrets without seeing their values, or seed and roll back fixtures inside a writable transaction.
allowed-tools: Bash(ironbee-backend-devtools-cli:*)
---

# Backend Testing Skill

End-to-end backend verification with the IronBee Backend DevTools CLI. Read the contract, drive requests, watch logs, and assert on database state — all in one session.

See the full CLI reference at [`ironbee-backend-devtools-cli`](../ironbee-backend-devtools-cli/SKILL.md). Domain-level docs: [request](../ironbee-backend-devtools-cli/references/request.md), [log](../ironbee-backend-devtools-cli/references/log.md), [db](../ironbee-backend-devtools-cli/references/db.md), [o11y](../ironbee-backend-devtools-cli/references/o11y.md), [secrets](../ironbee-backend-devtools-cli/references/secrets.md).

## When to Use

This skill activates when:
- User wants to test backend APIs over HTTP/1.1, HTTP/2, gRPC, GraphQL, or WebSocket
- User wants to exercise an operation from an OpenAPI / Swagger contract, or a gRPC service whose methods and messages are not known yet
- User needs to assert on log lines that a request produced (file, Docker, or Kubernetes logs)
- User needs to verify that a request changed exactly the right database rows
- User wants to replay a captured `curl` command or HAR entry
- User needs to seed test fixtures and roll them back automatically
- User wants to correlate a request chain with a single W3C trace id

## Core principle: correlate by trace id

Pin a trace id once on the session and every request automatically carries it. Then read your server logs filtered by that trace id — that's the cleanest agent-driven verification loop.

```bash
SESSION="--session-id e2e"
TRACE=$(ironbee-backend-devtools-cli $SESSION --json o11y new-trace-id | jq -r .traceId)
ironbee-backend-devtools-cli $SESSION request http --url "https://api.example.com/orders" --method POST --body '{"kind":"json","value":{"sku":"ABC"}}'
ironbee-backend-devtools-cli $SESSION --json log read --source app --pattern "$TRACE" --parse-json --select timestamp level msg span_id

# Same id, read back as spans from the IronBee platform (needs SERVICE_OAUTH_TOKEN or SERVICE_API_KEY)
ironbee-backend-devtools-cli $SESSION --json o11y get-trace --wait-ms 10000 --status error
```

## Capabilities

### Discover the API before calling it
```bash
# OpenAPI / Swagger: an index of operations (the document itself stays out of the conversation)
ironbee-backend-devtools-cli --json request openapi-list-operations \
  --source "https://api.example.com/openapi.json" --search order

# One operation, ready to call: parameters, request body, responses, servers
ironbee-backend-devtools-cli --json request openapi-get-operation \
  --source "https://api.example.com/openapi.json" --method POST --path "/orders"

# gRPC: services and methods over server reflection (no .proto files needed) ...
ironbee-backend-devtools-cli --json request grpc-describe \
  --target "api.example.com:443" --proto-source '{"kind":"reflection"}'

# ... then the message and enum shapes of the service you will call
ironbee-backend-devtools-cli --json request grpc-describe \
  --target "api.example.com:443" --proto-source '{"kind":"reflection"}' --service "orders.v1.OrderService"
```

### HTTP / GraphQL / gRPC / WebSocket requests
```bash
# HTTP with JSON body (--method is required)
ironbee-backend-devtools-cli --json request http \
  --url "https://api.example.com/orders" \
  --method POST \
  --body '{"kind":"json","value":{"sku":"ABC","qty":2}}'

# GraphQL
ironbee-backend-devtools-cli --json request graphql \
  --url "https://api.example.com/graphql" \
  --query 'mutation($s:String!){createOrder(sku:$s){id}}' \
  --variables '{"s":"ABC"}'

# gRPC unary, descriptors from server reflection
ironbee-backend-devtools-cli --json request grpc \
  --target "api.example.com:443" \
  --service "orders.v1.OrderService" \
  --method "GetOrder" \
  --proto-source '{"kind":"reflection"}' \
  --request '{"orderId":"abc-123"}'

# gRPC unary via .proto files
ironbee-backend-devtools-cli --json request grpc \
  --target "api.example.com:443" \
  --service "orders.v1.OrderService" \
  --method "GetOrder" \
  --proto-source '{"kind":"files","paths":["./protos/orders.proto"]}' \
  --request '{"orderId":"abc-123"}'

# WebSocket — multi-step (open / send / receive / close)
CONN=$(ironbee-backend-devtools-cli --json request websocket-open --url "wss://api.example.com/stream" | jq -r .connectionId)
ironbee-backend-devtools-cli request websocket-send --connection-id "$CONN" --data '{"kind":"json","value":{"subscribe":"orders"}}'
ironbee-backend-devtools-cli --json request websocket-receive --connection-id "$CONN" --max-count 50 --timeout-ms 5000
ironbee-backend-devtools-cli request websocket-close --connection-id "$CONN"
```

### Session state: cookies, default headers, default gRPC metadata
```bash
# Pin auth on every call to api.example.com for this session
ironbee-backend-devtools-cli request set-default-headers \
  --host "api.example.com" \
  --headers '{"Authorization":"Bearer <token>"}'

# Pin gRPC metadata for a specific target
ironbee-backend-devtools-cli request set-default-metadata \
  --target "api.example.com:443" \
  --metadata '{"x-tenant-id":"acme"}'

# Inspect / clear when needed (pre-seeded headers show up in the list but cannot be cleared)
ironbee-backend-devtools-cli request list-default-headers
ironbee-backend-devtools-cli request list-cookies
ironbee-backend-devtools-cli request clear-cookies --domain "api.example.com"
```

### Credentials from run secrets
```bash
# The run's secrets: names, bound hosts, and the reference to write (never the value)
ironbee-backend-devtools-cli --json secrets list

# Write the reference where the value goes: request http / graphql / websocket-open / websocket-send, db connect
ironbee-backend-devtools-cli --json request http --url "https://api.example.com/me" --method GET \
  --headers '{"Authorization":"Bearer {{secret:api.token}}"}'
ironbee-backend-devtools-cli db connect --name main --type postgres \
  --connection-string 'postgres://app:{{secret:orders-db.password}}@db.example.com:5432/orders'
```

### Replay captured calls (curl or HAR)
```bash
ironbee-backend-devtools-cli --json request replay \
  --source '{"kind":"curl","command":"curl -X POST https://api.example.com/orders -d ..."}' \
  --overrides '{"headers":{"Authorization":"Bearer <new-token>"}}'

ironbee-backend-devtools-cli --json request replay \
  --source '{"kind":"har","filePath":"./capture.har","entryIndex":0}'
```

### Log capture: register → read or follow
```bash
# Point-in-time read with JSON filters
ironbee-backend-devtools-cli log register-source --name app --type file --path /var/log/app.log
ironbee-backend-devtools-cli --json log read --source app --tail 200 \
  --level ERROR --parse-json --json-filter '{"span.kind":"server"}'

# Multi-line stack coalescing
ironbee-backend-devtools-cli --json log read --source app --pattern "TypeError" --coalesce true \
  --context-before 2 --context-after 10

# Live follow during a request (drain after)
FOLLOW=$(ironbee-backend-devtools-cli --json log follow --source app --max-buffer-lines 1000 | jq -r .followId)
ironbee-backend-devtools-cli request http --url "https://api.example.com/orders" --method POST --body '{"kind":"json","value":{}}'
ironbee-backend-devtools-cli --json log get-followed --follow-id "$FOLLOW" --drain --pattern "trace_id="
ironbee-backend-devtools-cli log stop-follow --follow-id "$FOLLOW"

# Read across multiple sources (file + docker + kubernetes), interleaved by timestamp
ironbee-backend-devtools-cli log register-source --name api --type docker --container my-api
ironbee-backend-devtools-cli log register-source --name worker --type kubernetes --pod worker-0 --namespace staging
ironbee-backend-devtools-cli --json log read-multi --sources app api worker --tail 500 --pattern "$TRACE"
```

### Database verification: snapshot → request → snapshot → diff
```bash
# Prefer connection-string-env so the credential never enters the agent's context
ironbee-backend-devtools-cli db connect --name main --type postgres --connection-string-env DATABASE_URL

BEFORE=$(ironbee-backend-devtools-cli --json db snapshot \
  --connection main --table orders --where 'customer_id = $1' --params cust-1 | jq -r .snapshotId)

ironbee-backend-devtools-cli request http --url "https://api.example.com/orders" --method POST --body '{"kind":"json","value":{"customer_id":"cust-1"}}'

AFTER=$(ironbee-backend-devtools-cli --json db snapshot \
  --connection main --table orders --where 'customer_id = $1' --params cust-1 | jq -r .snapshotId)

ironbee-backend-devtools-cli --json db diff --from "$BEFORE" --to "$AFTER"
```

### Database watch-changes (async writes)
```bash
WATCH=$(ironbee-backend-devtools-cli --json db watch-changes \
  --connection main --table outbox --poll-interval-ms 500 | jq -r .watchId)

ironbee-backend-devtools-cli request http --url "https://api.example.com/orders" --method POST --body '{"kind":"json","value":{}}'

# Pull the latest diffs (each event = one poll cycle's added/removed/changed)
ironbee-backend-devtools-cli --json db get-changes --watch-id "$WATCH" --drain
```

### Writable transactions: fixtures with auto-rollback
```bash
ironbee-backend-devtools-cli db connect --name main --type postgres --connection-string-env TEST_DATABASE_URL --allow-writes

ironbee-backend-devtools-cli db transaction-begin --connection main --writable
# db seed takes an array of row objects, so it goes through run execute
ironbee-backend-devtools-cli run execute --code "return await callTool('db_seed', { connection: 'main', table: 'users', rows: [{ id: 'u1', email: 'a@example.com' }, { id: 'u2', email: 'b@example.com' }] }, true);"
# ... run requests, take snapshots, assert ...
ironbee-backend-devtools-cli db transaction-rollback --connection main
```

### Readonly probes: list-tables / describe-table / query
```bash
ironbee-backend-devtools-cli --json db list-tables --connection main
ironbee-backend-devtools-cli --json db describe-table --connection main --table orders
ironbee-backend-devtools-cli --json db query --connection main \
  --sql 'SELECT id, status FROM orders WHERE customer_id = $1' --params cust-1
```

## Canonical flows

### A. Log-correlated request → assertion

```bash
SESSION="--session-id flow-a"

# Pin trace id, register log source, start follower
TRACE=$(ironbee-backend-devtools-cli $SESSION --json o11y new-trace-id | jq -r .traceId)
ironbee-backend-devtools-cli $SESSION log register-source --name app --type file --path /var/log/app.log
FOLLOW=$(ironbee-backend-devtools-cli $SESSION --json log follow --source app --max-buffer-lines 2000 | jq -r .followId)

# Look up the operation in the contract, then trigger it
ironbee-backend-devtools-cli $SESSION --json request openapi-get-operation \
  --source "https://api.example.com/openapi.json" --method POST --path "/orders"
ironbee-backend-devtools-cli $SESSION request http \
  --url "https://api.example.com/orders" --method POST \
  --body '{"kind":"json","value":{"sku":"ABC"}}'

# Drain just the lines tagged with our trace id
ironbee-backend-devtools-cli $SESSION --json log get-followed \
  --follow-id "$FOLLOW" --drain --pattern "$TRACE" \
  --parse-json --select timestamp level msg error

ironbee-backend-devtools-cli $SESSION log stop-follow --follow-id "$FOLLOW"
```

### B. Database-correlated request → diff

```bash
SESSION="--session-id flow-b"

ironbee-backend-devtools-cli $SESSION db connect --name main --type postgres --connection-string-env DATABASE_URL

BEFORE=$(ironbee-backend-devtools-cli $SESSION --json db snapshot --connection main --table orders | jq -r .snapshotId)

ironbee-backend-devtools-cli $SESSION request http \
  --url "https://api.example.com/orders" --method POST \
  --body '{"kind":"json","value":{"sku":"ABC"}}'

AFTER=$(ironbee-backend-devtools-cli $SESSION --json db snapshot --connection main --table orders | jq -r .snapshotId)

ironbee-backend-devtools-cli $SESSION --json db diff --from "$BEFORE" --to "$AFTER"
```

### C. Sandboxed fixture write inside a transaction

```bash
SESSION="--session-id flow-c"

ironbee-backend-devtools-cli $SESSION db connect --name test --type postgres \
  --connection-string-env TEST_DATABASE_URL --allow-writes

ironbee-backend-devtools-cli $SESSION db transaction-begin --connection test --writable
ironbee-backend-devtools-cli $SESSION run execute --code "return await callTool('db_seed', { connection: 'test', table: 'customers', rows: [{ id: 'cust-1', email: 'a@example.com' }] }, true);"

# ... run requests / verifications that depend on the seeded row ...

# Always rollback unless you explicitly want to keep the rows
ironbee-backend-devtools-cli $SESSION db transaction-rollback --connection test
```

## Best Practices

1. **Pin a trace id at the start of a flow** — `o11y new-trace-id` once, then correlate logs / spans / db audit rows by it.
2. **Read the contract instead of guessing it.** `request openapi-list-operations` → `request openapi-get-operation` for HTTP APIs, `request grpc-describe` for gRPC. Don't fetch an OpenAPI document with `request http`: it pulls the whole contract into context. When `openapi-get-operation` reports `unexpandedRefs`, ask again with a larger `--ref-depth`.
3. **Treat 4xx / 5xx and non-OK gRPC as data, not errors.** Only transport-level failures and refused requests populate the `error` field, but on `request grpc` a transport failure does not: an unreachable gRPC target is `status.code: 14` (`UNAVAILABLE`) with no `error` (with reflection, `error.code: "REFLECTION_UNAVAILABLE"`), so check `status` there. A `BLOCKED` code means the target is outside `BACKEND_ALLOWED_DOMAINS` — that decision is permanent (no retries), and loopback is not implicitly allowed, so list `localhost` when testing locally. It also means a redirect was not followed because the request carries a secret not bound to the redirect's host.
4. **Prefer `--connection-string-env`** over inline credentials — the value stays in `process.env` and never enters the agent's context. On a run seeded with secrets, write `{{secret:NAME.FIELD}}` references instead of values; never paste a credential into a command.
5. **Default to readonly db access.** Open with `--allow-writes` only when you need fixtures, and always wrap writes in a transaction you roll back.
6. **Use the cookie jar for login flows.** It's on by default — set credentials once and every subsequent request inherits the session.
7. **Pin host-scoped default headers** (`request set-default-headers`) for auth tokens instead of passing `--headers` on every call. Check `request list-default-headers` first: the environment may already have pre-seeded headers for the host. Read `appliedDefaultHeaders` in a response to see which defaults were actually sent.
8. **Set up log followers BEFORE the request** so the buffer captures lines emitted during the call. `log get-followed` and `db get-changes` drain by default; passing `--drain` is a no-op but harmless. To peek without clearing, call via MCP / `run execute` with `drain: false`.
9. **Snapshot just the affected rows** with a tight `--where` clause — full-table snapshots are slow and noisy in the diff.
10. **Pass array flags as repeated tokens** (`--params cust-1`, `--select timestamp level`, `--sources app api`), not JSON arrays. Arrays of objects (`db seed` rows, `request set-cookies`) go through `run execute`.
11. **Compose flows in a scenario** when you'll reuse them — see [scenario reference](../ironbee-backend-devtools-cli/references/scenario.md). Scenarios are platform-agnostic and work on the backend CLI too. Prefer the step-based form (`--body`) with `setup` / `teardown` sections so fixtures come up and come down with the run, and let an `llm-action` step carry the part that still needs judgement.
12. **SQLite needs no driver** — it runs on Node's built-in `node:sqlite` (Node >= 22.16.0). Only Postgres (`pg`) and MySQL (`mysql2`) need an install.
