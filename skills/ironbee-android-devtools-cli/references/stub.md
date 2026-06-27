# Stub Domain

Proxy-free response mocking and request interception, applied at the in-process Frida OkHttp interceptor-chain hook (HTTP/1.1 and HTTP/2). Works for OkHttp-based apps (Retrofit, React Native, most Android HTTP); native / Flutter / Cronet stacks that bypass OkHttp are not affected. Any `stub` tool **starts network capture on first use** (provisions `frida-server`, attaches to the foreground app) — so it requires a rootable emulator image (Google APIs or AOSP). Object params (`--headers`, `--set-headers`) are single JSON-valued flags — do NOT split them. Related: [o11y](./o11y.md) network capture and trace context share the same hook.

## stub mock-http-response

Install a rule that **short-circuits** requests matching `--url-glob` with a canned response (status / headers / body) — the request never hits the network. Returns the rule id. Use `stub intercept-http-request` instead to mutate (rather than replace) an outgoing request.

```bash
ironbee-android-devtools-cli --json stub mock-http-response --url-glob "https://api.example.com/me" --status 200 --body '{"name":"Alice"}'
ironbee-android-devtools-cli --json stub mock-http-response --url-glob "https://api.example.com/*" --status 503 --headers '{"Retry-After":"30"}'
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--url-glob` | string | Yes | — | URL glob to match (`*` wildcard), e.g. `https://api.example.com/*`. |
| `--method` | string | No | — | Optional HTTP method constraint. |
| `--status` | number | No | `200` | Response status code. |
| `--headers` | object | No | — | JSON map of response headers. |
| `--body` | string | No | — | Response body text. |

## stub intercept-http-request

Install a rule that **mutates** outgoing requests matching `--url-glob` before they leave the app: add/override headers and/or replace the request body. The request still hits the network. Returns the rule id.

```bash
ironbee-android-devtools-cli --json stub intercept-http-request --url-glob "https://api.example.com/*" --set-headers '{"X-Test":"1"}'
ironbee-android-devtools-cli --json stub intercept-http-request --url-glob "*/login" --method POST --set-body '{"user":"bob"}'
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--url-glob` | string | Yes | — | URL glob to match (`*` wildcard). |
| `--method` | string | No | — | Optional HTTP method constraint. |
| `--set-headers` | object | No | — | JSON map of headers to add/override on the outgoing request. |
| `--set-body` | string | No | — | Replacement request body text. |

## stub list

List the active stub rules for this session. Empty when no rules have been added (or network capture hasn't been started).

```bash
ironbee-android-devtools-cli --json stub list
```

No arguments.

## stub clear

Remove stub rules. With `--id`, removes that single rule; without, clears all rules for this session. No-op when network capture hasn't been started.

```bash
ironbee-android-devtools-cli stub clear
ironbee-android-devtools-cli stub clear --id <rule-id>
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--id` | string | No | — | Rule id to remove; omit to clear all. |
