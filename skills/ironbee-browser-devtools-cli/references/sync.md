# Sync Tools

Synchronization and waiting commands.

## wait-for-network-idle

Wait for network activity to settle.

```bash
ironbee-browser-devtools-cli sync wait-for-network-idle [options]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--timeout-ms` | number | No | `30000` | Max wait time in ms |
| `--idle-time-ms` | number | No | `500` | Network must stay idle for this many ms |
| `--max-connections` | number | No | `0` | Consider idle when in-flight requests ≤ this |
| `--poll-interval-ms` | number | No | `50` | Polling interval in ms |

**Description:**

Waits until the active tab's in-flight requests stay at or below `--max-connections` for `--idle-time-ms`. It counts every request of the tab (the navigation tools' own settle counts only the page's own requests, see [navigation](./navigation.md)). Useful for:
- Waiting after navigation
- Waiting after triggering async operations
- Ensuring all API calls have completed

An EventSource and a WebSocket are not counted, since they stay open by design: a page that keeps one open still reaches idle, and the wait does not wait for what they deliver. Wait for the element or text they fill instead. Every other request, a `fetch` that reads a streamed (`text/event-stream`) answer included, counts until it ends or fails, so an endless one runs the wait out.

The CLI aborts any call after the global `--timeout` (default `30000` ms), the same as this tool's default `--timeout-ms`. To see this tool's own timeout error, or for a wait longer than that, raise it above `--timeout-ms` (`ironbee-browser-devtools-cli --timeout 70000 sync wait-for-network-idle --timeout-ms 60000`); otherwise the CLI ends with "The operation was aborted due to timeout".

On a timeout the error names the requests still pending, oldest first (at most 10, then `…and N more`), each with its method, URL, resource type and how long it has been open:

```
Timed out after 30014ms waiting for network idle (idleTimeMs=500, maxConnections=0, inFlight=1).
Still pending, oldest first:
GET http://127.0.0.1:3000/api/hang?session=abc (fetch, open 35031ms)
```

A URL the tool names is masked for the run's seeded secrets, then shortened: a long one loses its query string, then its end.

**Examples:**

```bash
# Default wait (500ms idle)
ironbee-browser-devtools-cli sync wait-for-network-idle

# Shorter idle time for faster tests
ironbee-browser-devtools-cli sync wait-for-network-idle --idle-time-ms 200

# Longer timeout for slow pages (raise the CLI's --timeout above it)
ironbee-browser-devtools-cli --timeout 70000 sync wait-for-network-idle --timeout-ms 60000

# Stricter idle requirement
ironbee-browser-devtools-cli sync wait-for-network-idle --idle-time-ms 1000

# JSON output
ironbee-browser-devtools-cli --json sync wait-for-network-idle
```

**Output (JSON):**

```json
{
  "waitedMs": 1234,
  "idleTimeMs": 500,
  "timeoutMs": 30000,
  "maxConnections": 0,
  "pollIntervalMs": 50,
  "finalInFlightRequests": 0,
  "observedIdleMs": 500
}
```

With `--max-connections` above 0 the tool can return while requests are still in flight. `pendingRequests` then lists them, oldest first (at most 10). It is present only when `finalInFlightRequests` is above 0. `method` is absent for a document still loading in a newly opened tab.

`openStreams` lists the EventSources still open when the tool returned, oldest first (at most 10), each with its URL and how long it has been open. It is present only when there are any. They were not waited for: wait for what they fill.

```json
{
  "waitedMs": 512,
  "idleTimeMs": 500,
  "timeoutMs": 30000,
  "maxConnections": 1,
  "pollIntervalMs": 50,
  "finalInFlightRequests": 1,
  "observedIdleMs": 512,
  "pendingRequests": [
    { "method": "GET", "url": "https://example.com/api/poll", "resourceType": "fetch", "openMs": 4210 }
  ],
  "openStreams": [
    { "url": "https://example.com/api/notifications", "openMs": 9870 }
  ]
}
```

## Common Usage Patterns

### After Navigation

```bash
ironbee-browser-devtools-cli navigation go-to --url "https://example.com"
ironbee-browser-devtools-cli sync wait-for-network-idle
ironbee-browser-devtools-cli content take-screenshot --name "loaded"
```

### After User Interaction

```bash
ironbee-browser-devtools-cli interaction click --selector "#submit"
ironbee-browser-devtools-cli sync wait-for-network-idle
ironbee-browser-devtools-cli --json o11y get-http-requests
```

### Before Assertions

```bash
ironbee-browser-devtools-cli interaction fill --selector "#search" --value "test"
ironbee-browser-devtools-cli interaction press-key --key "Enter"
ironbee-browser-devtools-cli sync wait-for-network-idle
ironbee-browser-devtools-cli content get-as-text --selector ".results"
```

## Form Submission Workflow

```bash
SESSION="--session-id form-test"

# Fill form
ironbee-browser-devtools-cli $SESSION interaction fill --selector "#email" --value "user@example.com"
ironbee-browser-devtools-cli $SESSION interaction fill --selector "#password" --value "{{secret:app-login.password}}"

# Submit
ironbee-browser-devtools-cli $SESSION interaction click --selector "button[type=submit]"

# Wait for API response
ironbee-browser-devtools-cli $SESSION sync wait-for-network-idle

# Check redirect URL (e.g. content get-as-text or a11y snapshot)
ironbee-browser-devtools-cli $SESSION content get-as-text
```

## Infinite Scroll Workflow

```bash
SESSION="--session-id scroll-test"

# Navigate
ironbee-browser-devtools-cli $SESSION navigation go-to --url "https://example.com/feed"
ironbee-browser-devtools-cli $SESSION sync wait-for-network-idle

# Scroll down to trigger load
ironbee-browser-devtools-cli $SESSION interaction scroll --mode by --dy 1000

# Wait for new content
ironbee-browser-devtools-cli $SESSION sync wait-for-network-idle --idle-time-ms 200

# Verify content (e.g. take screenshot or get-as-text)
ironbee-browser-devtools-cli $SESSION content take-screenshot --name "feed"
```

## Best Practices

1. **Use after actions that trigger network requests:**
   - Form submissions
   - Button clicks that fetch data
   - Navigation
   - Infinite scroll triggers

2. **Adjust idle time based on your app:**
   - Fast APIs: 200-300ms
   - Typical apps: 500ms (default)
   - Slow/complex apps: 1000ms+

3. **Set appropriate timeouts:**
   - Default 30s is usually sufficient
   - Increase for slow networks or heavy pages
   - Consider test timeout budgets

4. **Combine with sync and timeouts:** Use `--timeout-ms` and `--idle-time-ms` to tune for your app.

## Caveats

- WebSocket connections and EventSources don't affect network idle detection (open EventSources are listed in `openStreams`)
- Long-polling requests and endless fetch streams may prevent idle state: the timeout error names them
- Some SPAs continuously poll - consider using shorter idle times or a higher `--max-connections`
- With `BROWSER_FOLLOW_NEW_TABS` on, idle is measured per tab: another tab's traffic neither holds nor ends the active tab's wait
