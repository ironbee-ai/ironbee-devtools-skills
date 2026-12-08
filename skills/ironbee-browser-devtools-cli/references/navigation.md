# Navigation Tools

Browser navigation commands for page control.

**The settle after a navigation.** With `--wait-for-navigation` (the default on all three tools), once the document is there the tool waits for the page's `load` event and then for the **page's own requests** to go quiet (500 ms with none in flight), **5 s at most for both**, before taking the snapshot/screenshot. A request is the page's own when it goes to the page's registrable domain (`api.shop.com` belongs to `www.shop.com`; a host with no registrable domain such as `localhost` or an IP is its own, ports ignored), is not a WebSocket or EventSource, and is not an ad or tracker. A page whose API lives on another domain is not waited for: the next tool waits for what it needs (an interaction for its element), or call `sync wait-for-network-idle`, which counts every request. `--wait-until load` is awaited inside that 5 s settle, since ads can hold `load` back indefinitely. With `--no-wait-for-navigation` the tool navigates as asked and nothing is bounded.

**Timeouts.** The navigation itself is bounded by `--timeout` (default `0`, no limit). `--wait-for-timeout-ms` (default `BROWSER_NAVIGATION_WAIT_TIMEOUT_MS`, 30000) only caps the settle, which stops at 5 s anyway. From the CLI, a `--timeout` typed on these commands is taken by the global `--timeout` (the tool's own field keeps its `0`): it bounds how long the CLI waits for the answer (default 30000, `0` = none), and a navigation the CLI stops waiting for goes on in the daemon.

**Navigation allowlist.** When the server runs with `BROWSER_ALLOWED_NAVIGATION_DOMAINS` (or `BROWSER_ALLOWED_DOMAINS`), `go-to` to a host outside the list fails with an error naming the list instead of loading; top-level navigations a page makes itself (links, popups) to such hosts are blocked too. Subdomains match.

## go-to

Navigate to a URL.

```bash
ironbee-browser-devtools-cli navigation go-to --url <url> [options]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--url` | string | Yes | - | URL to navigate to (include scheme: `http://`, `https://`) |
| `--timeout` | number | No | `0` | Max time for the navigation itself in ms (`0` = no timeout). From the CLI this is the global `--timeout` (see Timeouts above) |
| `--wait-until` | enum | No | `load` | When to consider navigation complete (`load`, `domcontentloaded`, `commit`) |
| `--wait-for-navigation` | boolean | No | `true` | Wait for navigation, then up to 5 s for `load` and the page's own requests, before snapshot/screenshot (`--no-wait-for-navigation` to skip) |
| `--wait-for-timeout-ms` | number | No | `30000` | Cap on the settle after the navigation (ms); the settle stops at 5 s anyway |
| `--include-snapshot` | boolean | No | `true` | Return ARIA snapshot with refs after navigation (`--no-include-snapshot` to skip) |
| `--snapshot-options` | object | No | - | JSON: `{"interactiveOnly":bool,"cursorInteractive":bool}` — snapshot ref options (same as a11y) |
| `--include-screenshot` | boolean | No | `false` | Take a screenshot after navigation (saved to disk; path in `screenshotFilePath`) |
| `--screenshot-options` | object | No | - | JSON: `outputPath`, `name`, `fullPage`, `type`, `annotate`, `includeBase64` |

**wait-until values:**
- `load` - Wait for `load` event (with `--wait-for-navigation`, awaited within the 5 s settle)
- `domcontentloaded` - Wait for `DOMContentLoaded` event
- `commit` - Wait for network response and document loading started

There is no `networkidle` value: the settle above covers the page's own requests, and `sync wait-for-network-idle` waits for every request of the tab.

**Examples:**

```bash
# Basic navigation
ironbee-browser-devtools-cli navigation go-to --url "https://example.com"

# Stop waiting after 10 s (the CLI's wait for the answer)
ironbee-browser-devtools-cli navigation go-to --url "https://example.com" --timeout 10000

# Wait for DOM ready
ironbee-browser-devtools-cli navigation go-to --url "https://example.com" --wait-until domcontentloaded

# JSON output for parsing
ironbee-browser-devtools-cli --json navigation go-to --url "https://example.com"
```

**Output (JSON):** When `--include-snapshot` is true (default), `output` (ARIA tree text) and `refs` (e1, e2, ...) are also returned. When `--include-screenshot` is true, `screenshotFilePath` is returned (screenshot saved to disk; use `screenshotOptions.includeBase64` only when the file cannot be read from the path; a server started with `BROWSER_SCREENSHOT_INLINE_ENABLE=true` returns the image inline on every call).

```json
{
  "url": "https://example.com/",
  "status": 200,
  "statusText": "OK",
  "ok": true,
  "output": "...",
  "refs": { "e1": { "role": "button", "name": "Submit", "selector": "..." }, ... }
}
```

---

## go-back-or-forward

Navigate backward or forward in browser history.

```bash
ironbee-browser-devtools-cli navigation go-back-or-forward --direction <back|forward> [options]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--direction` | enum | Yes | - | `back` or `forward` |
| `--timeout` | number | No | `0` | Max time for the navigation itself in ms (`0` = no timeout). From the CLI this is the global `--timeout` |
| `--wait-until` | enum | No | `load` | When to consider navigation complete (`load`, `domcontentloaded`, `commit`) |
| `--wait-for-navigation` | boolean | No | `true` | Wait for navigation, then up to 5 s for `load` and the page's own requests (`--no-wait-for-navigation` to skip) |
| `--wait-for-timeout-ms` | number | No | `30000` | Cap on the settle after the navigation (ms); the settle stops at 5 s anyway |
| `--include-snapshot` | boolean | No | `true` | Return ARIA snapshot with refs after navigation (`--no-include-snapshot` to skip) |
| `--snapshot-options` | object | No | - | JSON: `{"interactiveOnly":bool,"cursorInteractive":bool}` |
| `--include-screenshot` | boolean | No | `false` | Take a screenshot after navigation |
| `--screenshot-options` | object | No | - | JSON: same as go-to |

**Examples:**

```bash
ironbee-browser-devtools-cli navigation go-back-or-forward --direction back
ironbee-browser-devtools-cli navigation go-back-or-forward --direction forward
ironbee-browser-devtools-cli navigation go-back-or-forward --direction back --wait-until domcontentloaded
```

---

## reload

Reload the current page. By default returns ARIA snapshot with refs (same as go-to).

```bash
ironbee-browser-devtools-cli navigation reload [options]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--timeout` | number | No | `0` | Max time for the navigation itself in ms (`0` = no timeout). From the CLI this is the global `--timeout` |
| `--wait-until` | enum | No | `load` | When to consider navigation complete (`load`, `domcontentloaded`, `commit`) |
| `--wait-for-navigation` | boolean | No | `true` | Wait for reload, then up to 5 s for `load` and the page's own requests (`--no-wait-for-navigation` to skip) |
| `--wait-for-timeout-ms` | number | No | `30000` | Cap on the settle after the reload (ms); the settle stops at 5 s anyway |
| `--include-snapshot` | boolean | No | `true` | Return ARIA snapshot with refs after reload (`--no-include-snapshot` to skip) |
| `--snapshot-options` | object | No | - | JSON: `{"interactiveOnly":bool,"cursorInteractive":bool}` |
| `--include-screenshot` | boolean | No | `false` | Take a screenshot after reload |
| `--screenshot-options` | object | No | - | JSON: same as go-to |

**Examples:**

```bash
# Simple reload
ironbee-browser-devtools-cli navigation reload

# Reload, then wait for every request of the tab to finish
ironbee-browser-devtools-cli navigation reload
ironbee-browser-devtools-cli sync wait-for-network-idle
```

---

## Tabs (list-tabs, switch-tab, close-tab)

**Availability (env-gated):** the three tab tools are registered only when the server runs with `BROWSER_FOLLOW_NEW_TABS=true`. Off (default), the session stays on its first page and a `target=_blank` link or `window.open` does not change what the tools act on. On, the session follows the tabs its page opens like a person: the new tab becomes the one the tools act on, and when the active tab closes the most recent remaining one comes back. The ARIA refs of a tab are dropped when another tab becomes active; a recording running across a switch continues on the new tab in a new file (see `content stop-recording` `parts`).

All three return the tabs after the call:

```json
{
  "tabs": [
    { "index": 0, "url": "https://shop.example.com/cart", "title": "Cart", "active": false },
    { "index": 1, "url": "https://pay.example.com/checkout", "title": "Checkout", "active": true }
  ]
}
```

A tab's `index` is its position among the open tabs: closing one shifts the later ones, so list again before switching.

### list-tabs

List the session's open tabs and which one the tools act on. No arguments.

```bash
ironbee-browser-devtools-cli --json navigation list-tabs
```

### switch-tab

Switch to an open tab; the tools act on it from then on.

```bash
ironbee-browser-devtools-cli --json navigation switch-tab --index 0
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--index` | number | Yes | - | Tab index from `list-tabs` |

### close-tab

Close a tab; the most recent remaining tab becomes active.

```bash
ironbee-browser-devtools-cli --json navigation close-tab            # the active tab
ironbee-browser-devtools-cli --json navigation close-tab --index 1
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--index` | number | No | active tab | Tab to close |

## Workflow Example

```bash
SESSION="--session-id nav-test"

# Navigate to page
ironbee-browser-devtools-cli $SESSION navigation go-to --url "https://example.com"

# Click a link (handled by interaction tools)
ironbee-browser-devtools-cli $SESSION interaction click --selector "a.next-page"

# Go back
ironbee-browser-devtools-cli $SESSION navigation go-back-or-forward --direction back

# Go forward
ironbee-browser-devtools-cli $SESSION navigation go-back-or-forward --direction forward

# Reload
ironbee-browser-devtools-cli $SESSION navigation reload
```
