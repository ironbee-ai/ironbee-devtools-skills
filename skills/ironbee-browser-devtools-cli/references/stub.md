# Stub Tools

HTTP request interception and mocking commands.

## intercept-http-request

Intercept and modify outgoing HTTP requests.

```bash
ironbee-browser-devtools-cli stub intercept-http-request --pattern <pattern> [options]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--pattern` | string | Yes | - | URL glob pattern to match (picomatch) |
| `--modifications` | object | No | - | `headers`, `body`, `method` to apply to the request |
| `--delay-ms` | number | No | `0` | Delay before forwarding (ms) |
| `--times` | number | No | - | Number of times to apply (-1 = infinite) |

**Examples:**

```bash
# Add auth header to API calls
ironbee-browser-devtools-cli stub intercept-http-request \
  --pattern "**/api/**" \
  --modifications '{"headers": {"Authorization": "Bearer token123"}}'

# Modify request body and method
ironbee-browser-devtools-cli stub intercept-http-request \
  --pattern "**/api/submit" \
  --modifications '{"method": "POST", "body": {"modified": true}}'

# Add delay to simulate slow network
ironbee-browser-devtools-cli stub intercept-http-request \
  --pattern "**/*" \
  --delay-ms 2000
```

---

## mock-http-response

Mock HTTP responses for matching requests.

```bash
ironbee-browser-devtools-cli stub mock-http-response --pattern <pattern> --response <json> [options]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--pattern` | string | Yes | - | URL glob pattern to match (picomatch) |
| `--response` | object | Yes | - | JSON (required; `--response '{}'` fulfills with the defaults): `action` (`fulfill` \| `abort`, default `fulfill`), `status` (100-599), `headers` (object of strings), `body` (string, object or array), `abortErrorCode` (with `abort`). There are no separate `--status` / `--headers` / `--body` flags: they go inside `--response`. |
| `--delay-ms` | number | No | `0` | Delay before responding (ms) |
| `--times` | number | No | - | Number of times to apply (-1 = infinite) |
| `--chance` | number | No | `1` | Probability 0–1 (flaky testing). Omit = always. |

**Examples:**

```bash
# Mock API response
ironbee-browser-devtools-cli stub mock-http-response \
  --pattern "**/api/users" \
  --response '{"status": 200, "headers": {"Content-Type": "application/json"}, "body": [{"id": 1, "name": "Test User"}]}'

# Simulate error response
ironbee-browser-devtools-cli stub mock-http-response \
  --pattern "**/api/data" \
  --response '{"status": 500, "body": {"error": "Internal Server Error"}}'

# Simulate network failure (abort request)
ironbee-browser-devtools-cli stub mock-http-response \
  --pattern "**/api/**" \
  --response '{"action": "abort"}'

# Mock with delay (slow API)
ironbee-browser-devtools-cli stub mock-http-response \
  --pattern "**/api/slow" \
  --delay-ms 3000 \
  --response '{"body": {"result": "delayed"}}'

# Mock only first 3 requests
ironbee-browser-devtools-cli stub mock-http-response \
  --pattern "**/api/limited" \
  --times 3 \
  --response '{"body": {"mocked": true}}'
```

---

## list

List all active stubs.

```bash
ironbee-browser-devtools-cli stub list
```

**Output (JSON):**

```json
{
  "stubs": [
    {
      "id": "stub-1",
      "kind": "intercept-http-request",
      "enabled": true,
      "pattern": "**/api/**",
      "delayMs": 0,
      "times": -1,
      "usedCount": 0
    },
    {
      "id": "stub-2",
      "kind": "mock-http-response",
      "enabled": true,
      "pattern": "**/api/users",
      "delayMs": 0,
      "times": -1,
      "usedCount": 3,
      "action": "fulfill",
      "status": 200
    }
  ]
}
```

---

## clear

Clear stubs.

```bash
ironbee-browser-devtools-cli stub clear [options]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--stub-id` | string | No | - | Specific stub ID to clear (from `stub list`). Omit to clear all. |

**Examples:**

```bash
# Clear specific stub
ironbee-browser-devtools-cli stub clear --stub-id "stub-1"

# Clear all stubs
ironbee-browser-devtools-cli stub clear
```

**Output (JSON):** `clearedCount` — number of stubs removed.

## API Mocking Example

```bash
SESSION="--session-id mock-test"

# Setup mock before navigation
ironbee-browser-devtools-cli $SESSION stub mock-http-response \
  --pattern "**/api/users" \
  --response '{"headers": {"Content-Type": "application/json"}, "body": [{"id": 1, "name": "Test User"}]}'

# Navigate (will use mocked data)
ironbee-browser-devtools-cli $SESSION navigation go-to --url "https://app.example.com"

# Verify mock is active
ironbee-browser-devtools-cli --json $SESSION stub list

# Test UI with mocked data
ironbee-browser-devtools-cli $SESSION content take-screenshot --name "mocked-data"

# Cleanup
ironbee-browser-devtools-cli $SESSION stub clear
```

## Error Handling Testing

```bash
SESSION="--session-id error-test"

# Navigate first
ironbee-browser-devtools-cli $SESSION navigation go-to --url "https://app.example.com"

# Setup error mock
ironbee-browser-devtools-cli $SESSION stub mock-http-response \
  --pattern "**/api/submit" \
  --response '{"status": 500, "body": {"error": "Server Error"}}'

# Trigger form submission
ironbee-browser-devtools-cli $SESSION interaction click --selector "#submit-btn"

# Wait for error handling
ironbee-browser-devtools-cli $SESSION sync wait-for-network-idle

# Verify error UI
ironbee-browser-devtools-cli $SESSION content get-as-text --selector ".error-message"
ironbee-browser-devtools-cli $SESSION content take-screenshot --name "error-state"

# Cleanup
ironbee-browser-devtools-cli $SESSION stub clear
```

## Offline Testing

```bash
SESSION="--session-id offline-test"

# Navigate while online
ironbee-browser-devtools-cli $SESSION navigation go-to --url "https://app.example.com"

# Simulate offline by aborting all requests
ironbee-browser-devtools-cli $SESSION stub mock-http-response \
  --pattern "**/*" \
  --response '{"action": "abort"}'

# Test offline behavior
ironbee-browser-devtools-cli $SESSION interaction click --selector "#refresh-data"
ironbee-browser-devtools-cli $SESSION content take-screenshot --name "offline-state"

# Cleanup
ironbee-browser-devtools-cli $SESSION stub clear
```

## Slow Network Testing

```bash
SESSION="--session-id slow-test"

# Add 3 second delay to all requests
ironbee-browser-devtools-cli $SESSION stub intercept-http-request \
  --pattern "**/*" \
  --delay-ms 3000

# Navigate and observe loading states
ironbee-browser-devtools-cli $SESSION navigation go-to --url "https://app.example.com"

# Screenshot during loading
ironbee-browser-devtools-cli $SESSION content take-screenshot --name "loading-state"

# Wait for completion
ironbee-browser-devtools-cli $SESSION --timeout 70000 sync wait-for-network-idle --timeout-ms 60000

# Screenshot after load
ironbee-browser-devtools-cli $SESSION content take-screenshot --name "loaded-state"

# Cleanup
ironbee-browser-devtools-cli $SESSION stub clear
```
