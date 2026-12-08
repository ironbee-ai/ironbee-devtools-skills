# Request Tools

HTTP / gRPC / GraphQL / WebSocket protocol surface, OpenAPI contract lookup, gRPC service discovery, session-scoped state (cookie jar, default headers, default gRPC metadata) and replay.

**Base request fields shared by `http`, `grpc`, `grpc-describe`, `graphql`, `replay`, `websocket-open`** (each tool takes all five flags, but not every one has an effect everywhere, as the rows say):

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--timeout-ms` | number | No | `30000` | Total request timeout in ms, retries included. The CLI stops waiting after its global `--timeout` (default `30000`, `0` = no limit), whose clock starts first: keep it above the `--timeout-ms` in force, the default included (e.g. `--timeout 40000` for a 30000 wait). |
| `--retries` | object | No | - | JSON: `{"attempts":<n>,"delayMs":<n>,"retryOn":["5xx","network","timeout"]}` (`attempts` and `retryOn` required). Applies to `http`, `graphql` and `replay` only; `grpc`, `grpc-describe` and `websocket-open` ignore it. |
| `--auth` | object | No | - | JSON, one of `{"kind":"bearer","token":"..."}`, `{"kind":"basic","username":"...","password":"..."}`, `{"kind":"apiKey","placement":"header"\|"query","name":"...","value":"..."}`, `{"kind":"none"}`. An `apiKey` with `placement:"query"` applies to `http`, `graphql` and `replay` only: `websocket-open` and gRPC drop it (use `"header"` there). |
| `--trace-id` | string | No | (see description) | Trace id for this call. Precedence: `--trace-id` > `_metadata.traceId` from the MCP client > session pin (`o11y set-trace-context` / `new-trace-id`) > random. |
| `--tls` | object | No | - | JSON: `{"insecure":true}` skips certificate validation (dev only). On `grpc` / `grpc-describe` it opens a plaintext channel instead. No effect on `replay`: put `-k` in the curl command. |

**Flag shapes.** Object params (`--headers`, `--query`, `--body`, `--auth`, `--proto-source`, `--source`, `--metadata`, ...) are one JSON-valued flag, never split. Array params (`--subprotocols`, `--header-names`, `--metadata-names`, `--names`, `--client-messages`) are **variadic**: repeated tokens (`--header-names authorization x-tenant-id`), each sent as a raw string with no JSON parsing. An array of objects (`set-cookies --cookies`, and `grpc --client-messages` when the messages are objects) cannot be built from the CLI: call the tool through MCP or `run execute`.

**Boolean flag convention.** Fields typed `z.boolean().optional()` upstream are a single CLI switch (e.g. `--follow-redirects`): passing it sends `true`, omitting it sends nothing and the server applies its default (shown in the `Default` column). **`--no-<flag>` is NOT registered.** To send `false` (e.g. to turn off the cookie jar or default headers for one call), call via MCP or `run execute`.

**4xx / 5xx, gRPC non-OK status and GraphQL `errors` are normal results, not errors.** The `error` field is populated by transport-level failures and by a request the run refused to send. On `http` / `graphql` / `replay` its `code` is one of `NETWORK` / `TIMEOUT` / `DNS` / `TLS` / `ABORT` / `BLOCKED`. On `grpc` a transport failure is a non-OK `status` instead (see [grpc](#grpc)), so check `status` there, not only `error`. The per-tool sections list the codes of the other tools.

## Network rules

**Egress allowlist (`BACKEND_ALLOWED_DOMAINS`).** When set (comma-separated), every outbound target is checked before a socket opens. An entry matches the host itself **and any subdomain** (`example.com` → `api.example.com`), case-insensitively, and a port on the checked host is ignored. **Loopback is not implicitly allowed**: list `localhost` / `127.0.0.1` when local targets are intended.

| Tool | Checked | Refusal |
|------|---------|---------|
| `http`, `graphql`, `replay` | **per hop**: each redirect target is re-checked | `error.code: "BLOCKED"`. A permanent decision: it consumes **no** retries |
| `openapi-list-operations`, `openapi-get-operation` (URL source) | the document fetch, per hop like `http` | `error.code: "BLOCKED"` |
| `grpc`, `grpc-describe` | the `host:port` target, before proto load, reflection or channel creation | `error.code: "BLOCKED"` |
| `websocket-open` | before the handshake socket is opened | throws (tool error) |
| `db connect` | the connection-string host (sqlite is a local file, exempt) | throws (tool error) |

`log_*` sources are not covered: they shell out to `docker` / `kubectl`, whose endpoints are local tool configuration.

**Egress proxy (`BACKEND_PROXY_SERVER`).** When set to an `http://host[:port]` proxy, every HTTP, WebSocket and gRPC connection (and an OpenAPI document URL) goes through it as a CONNECT tunnel, plain HTTP and loopback targets included: there is no bypass list (gRPC alone still skips what `no_grpc_proxy` / `no_proxy` name). For HTTP and WebSocket a proxy that refuses the CONNECT surfaces as `error.code: "NETWORK"` carrying its status; for gRPC it is the `UNAVAILABLE` status of any other unreachable target (see [grpc](#grpc)). `db connect` stays direct.

**Target shapes.** No client opens a Unix socket by path, whatever the allowlist says. `websocket-open` accepts only `ws:` / `wss:` URLs (any other scheme throws). `grpc` / `grpc-describe` accept `host[:port]`, `dns:host[:port]` or `dns:///host[:port]`; `unix:`, `unix-abstract:`, `ipv4:` / `ipv6:`, a `dns://resolver/` authority or a path return `error.code: "INVALID_TARGET"`.

**Run secrets.** On a run seeded with secrets, five backend tools accept a `{{secret:NAME.FIELD}}` reference in place of a credential value: `http`, `graphql`, `websocket-open`, `websocket-send` and `db connect`. Every other tool, `grpc` and `replay` included, refuses a reference with a tool error and sends nothing; only the carriers (`run execute` code, scenario arguments) may hold one for a sink call they make. See [secrets](./secrets.md) for `secrets list` and the reference rules; each sink section below says what is specific to it.

---

## http

Full HTTP/1.1 and HTTP/2 (ALPN auto-negotiation over TLS; plain `http://` is HTTP/1.1). Cookie jar, default headers and W3C trace context are wired in.

```bash
ironbee-backend-devtools-cli request http --url <url> --method <method> [options]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--url` | string | Yes | - | Absolute URL (`http://` or `https://`). |
| `--method` | enum | Yes | - | `GET` / `POST` / `PUT` / `PATCH` / `DELETE` / `HEAD` / `OPTIONS`. Required: there is no default. |
| `--headers` | object | No | - | JSON header map. Wins over every default header of the same name. |
| `--query` | object | No | - | JSON map of query params; a value is a string, number, boolean or an array of those. |
| `--body` | object | No | - | JSON, exactly one `kind`. See body shapes below. |
| `--follow-redirects` | boolean | No | server `true` | Follow 3xx. Switch only. |
| `--max-redirects` | number | No | `5` | Cap on followed redirects. |
| `--response-body-max-bytes` | number | No | `1048576` (1 MiB) | Larger bodies spill to a temp file and become artifacts. |
| `--expect-stream` | boolean | No | server `false` | Switch: capture an SSE / chunked response as events. |
| `--use-cookie-jar` | boolean | No | server `true` | Read and write the session cookie jar. Switch only. |
| `--use-default-headers` | boolean | No | server `true` | Merge the host's default headers (see [Default headers](#default-headers-three-layers)). Switch only. |
| `--timeout-ms`, `--retries`, `--auth`, `--trace-id`, `--tls` | | | | Base request fields. |

**Body shapes (`--body`):**
- `{"kind":"json","value":<any>}`
- `{"kind":"text","value":"<string>"}`
- `{"kind":"form","fields":{"<name>":"<value>",...}}`
- `{"kind":"multipart","parts":[{"kind":"field","name":"...","value":"..."},{"kind":"file","name":"...","filePath":"...","filename":"...","contentType":"..."}]}`
- `{"kind":"raw","contentType":"<mime>","dataBase64":"<base64>"}`

**Output:** `status`, `statusText`, `finalUrl`, `headers`, `body`, `redirects[]` (`url`, `status`), `timing` (`dnsMs`, `connectMs`, `tlsMs`, `ttfbMs`, `totalMs`), `traceId`, `appliedDefaultHeaders`, and `error` when set. `body` is one of:
- `{"kind":"json","value":...}` for a JSON content type
- `{"kind":"text","value":"...","truncated":false}` for a text content type
- `{"kind":"binary","filePath":"...","mimeType":"...","sizeBytes":<n>}` for a body over `--response-body-max-bytes` or a non-text type. `sizeBytes` is the size of that file, which differs from the wire size when a seeded secret's value in it was masked.
- `{"kind":"stream","events":[{"event":"...","data":"...","id":"...","ts":<ms>}]}` with `--expect-stream`

**Secret references.** Accepted. The secret must be bound to the host of `--url`, and a plain `http://` URL to a non-loopback host is refused (`... will not be sent to <host> over http — use https`). Write the reference where the credential goes: a `--headers` value, the `--auth` token, a `--body` field. Only `generic` secrets can be written here. A request carrying a resolved secret does not follow a 3xx to a host the secret is not bound to, or to plain `http` on a non-loopback host: the 3xx comes back with `error.code: "BLOCKED"` (`redirect to <host> not followed`).

```bash
ironbee-backend-devtools-cli --json request http --url "https://api.example.com/me" --method GET \
  --headers '{"Authorization":"Bearer {{secret:api.token}}"}'
```

---

## grpc

gRPC unary and the three streaming modes (server-stream, client-stream, bidi). JSON ↔ protobuf marshaling uses descriptors from `--proto-source` (Timestamp ↔ RFC 3339, bytes ↔ base64, int64 ↔ string). Run [`grpc-describe`](#grpc-describe) first when the service, its methods or the message fields are unknown.

```bash
ironbee-backend-devtools-cli request grpc --target <host:port> --service <fqn> --method <name> --proto-source <json> [options]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--target` | string | Yes | - | `host:port` (e.g. `api.example.com:443`). `localhost` / `127.0.0.1` targets use a plaintext channel, every other target TLS. |
| `--service` | string | Yes | - | Fully-qualified service name (e.g. `orders.v1.OrderService`). |
| `--method` | string | Yes | - | Method name as declared in the `.proto`; matched case-insensitively. |
| `--proto-source` | object | Yes | - | Where the descriptors come from. See proto sources below. |
| `--streaming-mode` | enum | No | (auto-detected) | `unary` / `client-stream` / `server-stream` / `bidi`. Detected from the descriptor when omitted. |
| `--request` | object | No | - | JSON request message for `unary` / `server-stream` (JSON-parsed, raw-string fallback). |
| `--client-messages` | array | No | - | Messages for `client-stream` / `bidi`, sent in order, then half-close. Variadic: each token is a raw string, so object messages need MCP / `run execute`. |
| `--metadata` | object | No | - | JSON gRPC metadata map. Wins over default metadata of the same key. |
| `--use-default-metadata` | boolean | No | server `true` | Merge the target's default metadata. Switch only. |
| `--max-receive-bytes` | number | No | `4194304` (4 MiB) | Per-message receive cap. |
| `--max-send-bytes` | number | No | `4194304` (4 MiB) | Per-message send cap. |
| `--compression` | enum | No | `identity` | `identity` / `gzip` / `deflate` (sets `grpc-encoding`). |
| `--timeout-ms`, `--retries`, `--auth`, `--trace-id`, `--tls` | | | | Base request fields. One `--timeout-ms` deadline covers reflection and the call together. `--retries` and an `apiKey` with `placement:"query"` have no effect here. |

**Proto sources (`--proto-source`, shared with `grpc-describe`):**

| JSON | Reads | Needs |
|------|-------|-------|
| `{"kind":"reflection"}` | the server's own descriptors, over gRPC reflection (`grpc.reflection.v1`, then `v1alpha`) | a target that registers reflection; no files |
| `{"kind":"files","paths":["./protos/orders.proto"],"importPaths":["./protos"]}` | `.proto` files (`importPaths` optional) | the files on disk |
| `{"kind":"descriptor","path":"./orders.pb"}` | a compiled `FileDescriptorSet` (`protoc --descriptor_set_out`, `buf build -o`) | the file on disk |

The reflection call carries the same metadata as the call it serves, so a server that guards its methods and its reflection the same way accepts both.

**Output:** `status` (`code`, `codeName`, `message`), `response` (unary / client-stream) or `responses[]` (server-stream / bidi), `initialMetadata`, `trailers`, `timing` (`totalMs`, `ttfbMs`), `traceId`, `appliedDefaultMetadata`, and `error` when set. A non-OK `status.code` (e.g. `NOT_FOUND`, `INVALID_ARGUMENT`) is a normal result.

**Transport failures come back in `status`, not `error`.** With `files` / `descriptor` descriptors, an unreachable target (connection refused, DNS, TLS, a proxy that refuses the tunnel) returns `status.code: 14` / `codeName: "UNAVAILABLE"` (or `4` / `DEADLINE_EXCEEDED` when the deadline ran out) and no `error`. With `reflection` the reflection call fails first: `error.code: "REFLECTION_UNAVAILABLE"` (or `REFLECTION_DEADLINE_EXCEEDED`) and `status.code: -1`.

**`error.code` values:** `BLOCKED`, `INVALID_TARGET`, `PROTO_LOAD_FAILED`, `SERVICE_NOT_FOUND`, `METHOD_NOT_FOUND`, `METHOD_DEFINITION_MISSING`, `STREAMING_MODE_UNKNOWN`, and for reflection `REFLECTION_NOT_SUPPORTED` (the server registers neither reflection version), `REFLECTION_SYMBOL_NOT_FOUND`, `REFLECTION_TOO_LARGE`, `REFLECTION_STREAM_CLOSED`, `REFLECTION_ERROR`, or `REFLECTION_<STATUS>` for a failed reflection call (`REFLECTION_UNAVAILABLE`, `REFLECTION_UNAUTHENTICATED`, ...). With `error` set, `status.code` is `-1`.

**Secret references: refused.** `grpc` is not a sink. A run's bound `headers` secrets are applied automatically as metadata to a target they are bound to (underneath the default metadata, never on a non-loopback plaintext channel) and reported in `appliedDefaultMetadata`.

---

## grpc-describe

Describe a gRPC API from its descriptors: every service with its method signatures and streaming mode, and with `--service` set, the message and enum shapes that service's methods use. Field names are reported as declared, which is the spelling `grpc --request` expects.

```bash
ironbee-backend-devtools-cli request grpc-describe --proto-source <json> [--target <host:port>] [--service <fqn>] [options]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--proto-source` | object | Yes | - | Same shapes as [`grpc`](#grpc). |
| `--target` | string | Conditional | - | `host:port`. Required for `{"kind":"reflection"}`, unused for `files` / `descriptor`. |
| `--service` | string | No | (all services) | Fully-qualified service name. When set, only this service is returned, with its message and enum shapes. |
| `--metadata` | object | No | - | JSON gRPC metadata for the reflection call. |
| `--use-default-metadata` | boolean | No | server `true` | Merge the target's default metadata into the reflection call. Switch only. |
| `--timeout-ms`, `--retries`, `--auth`, `--trace-id`, `--tls` | | | | Base request fields (used by the reflection call). `--retries` and an `apiKey` with `placement:"query"` have no effect here. |

**Output:** `services[]` (`name`, `methods[]` with `name`, `requestType`, `responseType`, `streamingMode`), `messages` (type name → fields with `name`, `type`, `repeated?`, `optional?`, `oneof?`), `enums` (type name → value names), `truncated` (the shapes reached were capped), and `error` when set: `TARGET_REQUIRED`, `INVALID_TARGET`, `BLOCKED`, `PROTO_LOAD_FAILED`, `SERVICE_NOT_FOUND`, or a `REFLECTION_*` code as on `grpc`. With reflection and no `--service`, the server's services are listed first (the reflection service itself excluded).

```bash
# List what a reflection-enabled server exposes, then describe one service's messages
ironbee-backend-devtools-cli --json request grpc-describe --target "localhost:50051" --proto-source '{"kind":"reflection"}'
ironbee-backend-devtools-cli --json request grpc-describe --target "localhost:50051" --proto-source '{"kind":"reflection"}' \
  --service "orders.v1.OrderService"
```

---

## openapi-list-operations

Read an OpenAPI 3.x or Swagger 2.0 document (JSON or YAML) and return it as an index: title, version, servers, security schemes, tags, one line per operation. Use it instead of fetching the document with `http`, which would put the whole contract into the conversation. Narrow with the filters, then call [`openapi-get-operation`](#openapi-get-operation) for the operations you will exercise.

```bash
ironbee-backend-devtools-cli request openapi-list-operations --source <url|path> [options]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--source` | string | Yes | - | The document: an `http(s)` URL or a file path. |
| `--refresh` | boolean | No | server `false` | Switch: reload instead of using this session's cached copy. |
| `--timeout-ms` | number | No | `30000` | Timeout for fetching a URL source. |
| `--insecure-tls` | boolean | No | server `false` | Switch: skip certificate validation when fetching a URL source. |
| `--tag` | string | No | - | Only operations with this tag. |
| `--path-prefix` | string | No | - | Only operations whose path starts with this. |
| `--method` | string | No | - | Only this HTTP method (case-insensitive). |
| `--search` | string | No | - | Case-insensitive text matched against path, operationId, summary and description. |
| `--limit` | number | No | `100` | Operations to return (max 500). |
| `--offset` | number | No | `0` | Operations to skip, for paging. |

**Output:** `title`, `version`, `specVersion`, `servers[]`, `securitySchemes[]` (`name`, `type`, `in?`, `parameterName?`, `scheme?`), `tags[]` (`name`, `operations`), `totalOperations`, `matchedOperations`, `operations[]` (`operationId?`, `method`, `path`, `summary?`, `tags?`, `deprecated?`), `truncated` (more matches past this page), and `error` when set.

**Loading (both OpenAPI tools).** A URL source is fetched like any other request of this session: same allowlist, proxy, default headers, cookie jar and per-hop redirect rules. Documents are capped at 16 MiB and cached per session by source; `--refresh` reloads. `error.code` is `LOAD_FAILED`, `DOCUMENT_TOO_LARGE`, `PARSE_FAILED`, `NOT_OPENAPI`, or the transport code of the fetch (e.g. `BLOCKED`).

---

## openapi-get-operation

Return one operation ready to call: server URLs, parameters (path-level ones merged in), request body and responses by content type, and the security requirement. A Swagger 2.0 `body` / `formData` parameter is returned as `requestBody`. Then send it with [`http`](#http).

```bash
ironbee-backend-devtools-cli request openapi-get-operation --source <url|path> (--operation-id <id> | --method <method> --path <path>) [options]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--source` | string | Yes | - | The document: an `http(s)` URL or a file path. |
| `--operation-id` | string | Conditional | - | The operation to return. Or use `--method` + `--path`. |
| `--method` | string | Conditional | - | HTTP method (case-insensitive), with `--path`. |
| `--path` | string | Conditional | - | Path template (`/users/{id}`) or a concrete path (`/users/42`), with `--method`. The template with the fewest parameters wins (`/users/me` beats `/users/{id}`). |
| `--ref-depth` | number | No | `3` | `$ref` levels to follow (max 8). |
| `--refresh` | boolean | No | server `false` | Switch: reload instead of using this session's cached copy. |
| `--timeout-ms` | number | No | `30000` | Timeout for fetching a URL source. |
| `--insecure-tls` | boolean | No | server `false` | Switch: skip certificate validation when fetching a URL source. |

Give either `--operation-id` or both `--method` and `--path`; neither returns `error.code: "SELECTOR_REQUIRED"`, no match `OPERATION_NOT_FOUND`.

**Output:** `operation` with `operationId?`, `method`, `path`, `summary?`, `description?`, `deprecated`, `tags`, `servers`, `parameters[]` (`name`, `in`, `required`, `description?`, `schema?`, `example?`), `requestBody?` (`required`, `content`), `responses`, `security?`, `unexpandedRefs` (references left in place: ask again with a larger `--ref-depth` when the part you need is behind one), `circularRefs`, `truncated` (the expansion was cut to fit). External references are left as written.

```bash
# Index the contract, then pull the one operation you will call
ironbee-backend-devtools-cli --json request openapi-list-operations --source "https://api.example.com/openapi.json" --tag orders
ironbee-backend-devtools-cli --json request openapi-get-operation --source "https://api.example.com/openapi.json" \
  --method POST --path "/orders"
```

---

## graphql

GraphQL query / mutation over the HTTP transport. HTTP 200 with a non-empty `errors` is normal GraphQL behaviour: `data`, `errors` and `extensions` come back as-is. Subscriptions are not handled here: open a WebSocket with the matching subprotocol and frame the messages yourself.

```bash
ironbee-backend-devtools-cli request graphql --url <url> --query <gql> [options]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--url` | string | Yes | - | GraphQL endpoint. |
| `--query` | string | Yes | - | GraphQL document (query or mutation). |
| `--variables` | object | No | - | JSON variables map. |
| `--operation-name` | string | No | - | Operation name when the document defines several. |
| `--method` | enum | No | `POST` | `POST` (JSON body `{query, variables, operationName}`) or `GET` (cacheable, with `--persisted-query`). |
| `--persisted-query` | object | No | - | JSON: `{"sha256Hash":"...","version":1}` (`version` optional). |
| `--headers` | object | No | - | JSON header map. |
| `--response-body-max-bytes` | number | No | `1048576` (1 MiB) | Response cap. |
| `--use-cookie-jar` | boolean | No | server `true` | Cookie jar control. Switch only. |
| `--use-default-headers` | boolean | No | server `true` | Default header merge. Switch only. |
| `--timeout-ms`, `--retries`, `--auth`, `--trace-id`, `--tls` | | | | Base request fields. |

**Output:** `data`, `errors[]` (`message`, `path?`, `extensions?`), `extensions`, `httpStatus`, `timing` (`totalMs`, `ttfbMs`), `traceId`, `appliedDefaultHeaders`, and `error` when set (same codes as `http`).

**Secret references.** Accepted, same rules as [`http`](#http): bound to the host of `--url`, `https` unless loopback, and no redirect to a host the secret is not bound to (`BLOCKED`); write it in `--headers`, `--auth` or `--variables`.

---

## replay

Replay a captured HTTP request from a `curl` command line or a HAR entry. After parsing, it runs through the same path as `http` (cookie jar, default headers, trace propagation, allowlist).

```bash
ironbee-backend-devtools-cli request replay --source <json> [options]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--source` | object | Yes | - | JSON: `{"kind":"curl","command":"curl ..."}` or `{"kind":"har","filePath":"./capture.har","entryIndex":0}`. |
| `--overrides` | object | No | - | JSON: `{"url":"...","headers":{...},"bodyPatch":<json>}`. `url` replaces, `headers` merge (later wins), `bodyPatch` is a JSON Merge Patch (RFC 7396) on a JSON body. |
| `--new-trace-id` | boolean | No | server `true` | Switch only: passing it and omitting it both mean `true`, which drops a `--trace-id` you pass (the replay takes `_metadata.traceId`, the session pin or a random id). To keep `--trace-id`, send `newTraceId: false` via MCP / `run execute`. |
| `--use-cookie-jar` | boolean | No | server `true` | Cookie jar control. Switch only. |
| `--use-default-headers` | boolean | No | server `true` | Default header merge. Switch only. |
| `--timeout-ms`, `--retries`, `--auth`, `--trace-id`, `--tls` | | | | Base request fields. `--tls` has no effect: put `-k` in the curl command to skip certificate validation. |

**Output:** the `http` output plus `replayedFrom` (`kind`) and `parseWarnings[]` (unknown curl flags, unsupported HAR fields). `error.code` includes `BLOCKED`.

**Secret references: refused.** `replay` is not a sink. Replay the request with its captured credential, or send it with `http` and a reference.

---

## websocket-open

Open a WebSocket and register it under a session-scoped `connectionId`. Server-pushed frames are buffered from that moment until you drain them with `websocket-receive`. HTTP/1.1 upgrade only.

```bash
ironbee-backend-devtools-cli request websocket-open --url <ws-url> [options]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--url` | string | Yes | - | `ws://` or `wss://` URL. Any other scheme throws. |
| `--subprotocols` | array | No | - | `Sec-WebSocket-Protocol` candidates, variadic (`--subprotocols graphql-transport-ws v1.events`). The server's pick is `upgrade.selectedSubprotocol`. |
| `--headers` | object | No | - | JSON header map for the upgrade request. |
| `--use-cookie-jar` | boolean | No | server `true` | Cookie jar on the upgrade request. Switch only. |
| `--use-default-headers` | boolean | No | server `true` | Default headers on the upgrade request. Switch only. |
| `--receive-buffer-size` | number | No | `1000` | Buffered frame capacity. |
| `--buffer-overflow` | enum | No | `drop-oldest` | `drop-oldest` or `drop-newest`. |
| `--max-frame-bytes` | number | No | `1048576` (1 MiB) | Binary frames larger than this spill to a file (`binaryFilePath`); smaller ones come back base64 in `data`. |
| `--include-control-frames` | boolean | No | server `false` | Switch: buffer ping / pong frames too. |
| `--idle-timeout-ms` | number | No | `300000` (5 min) | Auto-close after this long without `send` / `receive`. `0` disables. |
| `--max-lifetime-ms` | number | No | `3600000` (1 h) | Hard cap. `null` disables it, which only MCP / `run execute` can send. |
| `--timeout-ms`, `--retries`, `--auth`, `--trace-id`, `--tls` | | | | Base request fields. `traceparent` goes on the upgrade request only. `--retries` and an `apiKey` with `placement:"query"` have no effect here. |

**Output:** `connectionId`, `state`, `upgrade` (`httpStatus`, `selectedSubprotocol?`, `extensions`, `headers`), `timing` (`dnsMs`, `connectMs`, `tlsMs`, `upgradeMs`, `totalMs`), `traceId`, `appliedDefaultHeaders`, and `error` when set (`NETWORK` / `TIMEOUT` / `TLS` / `UPGRADE_FAILED` / `ABORT`). A host outside `BACKEND_ALLOWED_DOMAINS` throws instead.

**Secret references.** Accepted on the upgrade request: bound to the host of `--url`, `wss` unless loopback. Write it in a `--headers` value or `--auth`.

---

## websocket-send

Send one frame on an open WebSocket.

```bash
ironbee-backend-devtools-cli request websocket-send --connection-id <id> --data <json>
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection-id` | string | Yes | - | Id returned by `websocket-open`. |
| `--data` | object | Yes | - | JSON: `{"kind":"text","value":"..."}`, `{"kind":"json","value":<any>}` (sent as a text frame) or `{"kind":"binary","dataBase64":"..."}`. |

**Output:** `state`, `sentAt`, `relativeMs`, `bytesSent`, `closeFrame?`, and `error` when set (`NOT_FOUND`, `NOT_OPEN`, `WRITE_FAILED`, `FRAME_TOO_LARGE`). A connection that died since the last call returns `NOT_FOUND` / `NOT_OPEN` instead of throwing.

**Secret references.** Accepted in `--data`, for protocols that authenticate with a message (an init or join frame) rather than handshake headers. The binding is checked against the open connection's own URL.

```bash
ironbee-backend-devtools-cli request websocket-send --connection-id "<id>" \
  --data '{"kind":"json","value":{"type":"connection_init","payload":{"token":"{{secret:api.token}}"}}}'
```

---

## websocket-receive

Pull buffered server frames. Waits up to `--timeout-ms` for at least one frame and returns once `--max-count` is reached or the timeout fires.

```bash
ironbee-backend-devtools-cli request websocket-receive --connection-id <id> [options]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection-id` | string | Yes | - | Id returned by `websocket-open`. |
| `--max-count` | number | No | (unlimited) | Cap on returned frames. |
| `--timeout-ms` | number | No | `5000` | Wait window. `0` drains what is buffered without waiting. |

**Output:** `state`, `messages[]` (`kind`: `text` / `binary` / `ping` / `pong`; `data`; `binarySizeBytes` (wire size); `binaryFilePath` for a spilled frame; `binaryFileBytes` when masking a seeded secret's value made the spilled file differ from `binarySizeBytes`; `ts`; `relativeMs`), `bufferedRemaining`, `droppedSinceOpen` (non-zero means the buffer overflowed: data loss), `timedOut`, `closeFrame?`, and `error` when set (`NOT_FOUND`, `RECEIVE_IN_FLIGHT`). A closed connection still returns its buffered frames and `closeFrame` for 60 s.

---

## websocket-close

Send a close frame, wait for final frames, and return the close frame, drained frames and session totals.

```bash
ironbee-backend-devtools-cli request websocket-close --connection-id <id> [options]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--connection-id` | string | Yes | - | Id returned by `websocket-open`. |
| `--code` | number | No | `1000` | WebSocket close code. |
| `--reason` | string | No | - | Close reason. |
| `--drain-timeout-ms` | number | No | `1000` | Wait this long for final frames from the server. |

**Output:** `state` (`closed`), `closeFrame` (`code`, `reason`, `initiator`), `drainedMessages[]` (same fields as `websocket-receive` messages, `binaryFileBytes` included), `totals` (`messagesSent`, `messagesReceived`, `bytesSent`, `bytesReceived`, `bufferOverflowed`, `durationMs`), and `error` when set (`NOT_FOUND`, `ALREADY_CLOSED`).

---

## websocket-list

List every session-scoped WebSocket: open, opening, closing, and closed within the 60 s linger window, with buffered counts, overflow loss and per-connection stats.

```bash
ironbee-backend-devtools-cli request websocket-list
```

No arguments.

---

## Default headers: three layers

A request to a host carries that host's default headers, built from three layers, lowest first:

1. **The run's bound `headers` secrets** (see [secrets](./secrets.md)): applied automatically to a host they are bound to, never over plain `http` to a non-loopback host. Not shown by `list-default-headers`.
2. **Headers the embedding environment pre-seeded** (`BACKEND_HTTP_HEADERS_SEED`). You cannot replace or clear them.
3. **Headers you set** with `set-default-headers`.

A higher layer wins on the same header name. Above all three, each of these wins over a default of the same name (case-insensitive): per-call `--headers`, `--auth`, the cookie jar's `cookie`, the injected `traceparent` / `tracestate`, and the content type derived from `--body`. **`appliedDefaultHeaders` lists only the defaults that went on the wire with their default value**: a default name missing from it was displaced and not sent as configured. Turning `useDefaultHeaders` off (MCP / `run execute`) skips all three layers for that call.

Default headers apply to `http`, `graphql`, `replay`, the OpenAPI document fetch and the `websocket-open` upgrade request. They do not apply to `grpc` (it has default metadata) or to frames after the upgrade.

---

## set-default-headers

Set host-scoped default headers (exact host match, scheme-independent; no subdomain wildcards). Auth tokens stay scoped to the host you pin them to. The host is matched against the request URL's host as `URL.host` gives it, which includes `:port` when the port is not the scheme's default: `--host localhost` does not apply to `http://localhost:3000`, `--host localhost:3000` does.

```bash
ironbee-backend-devtools-cli request set-default-headers --host <host> --headers <json> [--replace]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--host` | string | Yes | - | Exact host, with `:port` when the URL has a non-default one (e.g. `api.example.com`, `localhost:3000`). |
| `--headers` | object | Yes | - | JSON header map. Case is preserved as written. |
| `--replace` | boolean | No | server `false` | Switch: discard the headers **you** set for the host and store this call's instead. Omit to merge (case-insensitive, later set wins). Pre-seeded headers are untouched either way. |

**Output:** `host` and `headers`: **your own** store for the host after this call, not the set a request sends (that is this map layered over any pre-seeded headers).

```bash
# A local server on a non-default port: the port is part of the host
ironbee-backend-devtools-cli request set-default-headers --host "localhost:3000" \
  --headers '{"Authorization":"Bearer dev-token"}'
ironbee-backend-devtools-cli --json request http --url "http://localhost:3000/api/me" --method GET
```

---

## clear-default-headers

Clear default headers you set. Pre-seeded headers cannot be cleared.

```bash
ironbee-backend-devtools-cli request clear-default-headers [--host <host>] [--header-names <name...>]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--host` | string | No | (all hosts) | Restrict the clear to one host. |
| `--header-names` | array | No | (all headers) | Variadic header names to drop (case-insensitive): `--header-names authorization x-tenant-id`. |

No flags clears every header you set for every host; `--host` alone clears that host; `--header-names` alone clears those names on every host. **Output:** `cleared[]` (`host`, `removedHeaders`). Clearing a pre-seeded header reports nothing removed and its host stays listed. Clearing your override of a pre-seeded name lets the pre-seeded value apply again.

---

## list-default-headers

List every host with default headers and the header set per host: yours layered over the pre-seeded ones, as the wire sees them, without marking which layer a value came from. The run's bound `headers` secrets are not listed; a request that carries one reports it in `appliedDefaultHeaders`.

```bash
ironbee-backend-devtools-cli request list-default-headers
```

No arguments. **Output:** `hosts[]` (`host`, `headers`).

---

## set-default-metadata

Set target-scoped (`host:port`, exact match; different ports are separate targets) default gRPC metadata. Applies to `grpc` and the `grpc-describe` reflection call.

```bash
ironbee-backend-devtools-cli request set-default-metadata --target <host:port> --metadata <json> [--replace]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--target` | string | Yes | - | gRPC target (`host:port`). |
| `--metadata` | object | Yes | - | JSON metadata map. Case is preserved; lookup is case-insensitive. |
| `--replace` | boolean | No | server `false` | Switch: replace the target's defaults. Omit to merge (later set wins). |

On a call, per-call `--metadata`, `--auth` and the injected `traceparent` win over a default of the same key; `appliedDefaultMetadata` lists the defaults that survived. The run's bound `headers` secrets sit underneath these defaults.

---

## clear-default-metadata

Clear target-scoped default gRPC metadata.

```bash
ironbee-backend-devtools-cli request clear-default-metadata [--target <host:port>] [--metadata-names <name...>]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--target` | string | No | (all targets) | Restrict to one target. |
| `--metadata-names` | array | No | (all keys) | Variadic metadata keys to drop (case-insensitive): `--metadata-names x-tenant-id`. |

**Output:** `cleared[]` (`target`, `removedNames`).

---

## list-default-metadata

List every target with default gRPC metadata.

```bash
ironbee-backend-devtools-cli request list-default-metadata
```

No arguments. **Output:** `targets[]` (`target`, `metadata`).

---

## set-cookies

Seed cookies into the session jar (a token copied from a browser, an out-of-band login). They behave like cookies captured from `Set-Cookie`: RFC 6265 scoped, attached when host and path match.

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--cookies` | array | Yes | - | One or more cookie objects: `{name, value, domain, path?, expires?, httpOnly?, secure?, sameSite?}`. `domain` is the host the cookie belongs to (a leading `.` makes it a domain cookie), `path` defaults to `/`, `expires` is ISO-8601 (omit for a session cookie), `sameSite` is `strict` / `lax` / `none`. An array of objects: not settable from the CLI, see below. |

`--cookies` is an **array of objects**, which the CLI's variadic flag cannot carry (each token arrives as a string). Call it through MCP or `run execute`:

```bash
ironbee-backend-devtools-cli run execute --code "return await callTool('request_set-cookies', { cookies: [{ name: 'session', value: 'abc123', domain: 'api.example.com', secure: true }] }, true);"
```

**Output:** `added[]` (`domain`, `path`, `name`).

---

## list-cookies

Inspect the session cookie jar.

```bash
ironbee-backend-devtools-cli request list-cookies [--url <url>] [--include-expired]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--url` | string | No | (whole jar) | Only cookies that would be sent to this URL. |
| `--include-expired` | boolean | No | server `false` | Switch: include expired cookies. |

---

## clear-cookies

Drop cookies from the session jar.

```bash
ironbee-backend-devtools-cli request clear-cookies [--domain <domain>] [--names <name...>]
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--domain` | string | No | (all domains) | Exact host match. |
| `--names` | array | No | (all names) | Variadic cookie names to drop: `--names session csrf`. |

No flags wipes the whole jar. **Output:** `cleared[]` (`domain`, `path`, `name`).
