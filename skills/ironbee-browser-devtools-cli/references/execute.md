# Execute Tool

Batch-execute multiple tool calls in a single request via custom JavaScript. Available in both **CLI** and **MCP**. Reduces round-trips and token usage. On the browser platform the VM receives `page` (Playwright Page); use `page.evaluate()` or the Playwright API, or `await callTool(name, input, returnOutput?)` to invoke other tools.

## execute

Run JavaScript in the session VM. Code is the body only (no async wrapper). Use `await callTool(name, input, returnOutput?)` to call other tools; use `page` (browser) for Playwright or `page.evaluate()`.

```bash
ironbee-browser-devtools-cli run execute (--code "<javascript>" | --file <path>) [options]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--code` | string | Yes* | - | JavaScript code (body only; do not wrap in async function). Use `await callTool(name, input, returnOutput?)` and/or `page` (browser). |
| `--file` | string | Yes* | - | Read script body from a UTF-8 file. Mutually exclusive with `--code`; provide exactly one. |
| `--timeout-ms` | number | No | `30000` | Wall-clock timeout for the entire execution in ms, including awaited tool calls and `sleep`. Max: 900000. The CLI stops waiting after its global `--timeout` (default `30000`, `0` = no limit), whose clock starts first: keep it above the `--timeout-ms` in force, the default included (e.g. `--timeout 40000` for a 30000 wait). |

\*Exactly one of `--code` or `--file` is required.

> **`args` is MCP-only.** The `execute` MCP tool also accepts an `args` object, exposed inside the code as the `args` binding (default `{}`, opaque/not validated — read via plain JS, e.g. `const { baseUrl } = args;`). The CLI `run execute` command does **not** register an `--args` flag — from the CLI either inline the values into `--code`, or run a saved scenario with `await callTool('scenario-run', { name, args })`, which does forward `args`.

> **Scenario steps reuse this same sandbox — with two extra bindings.** A `script` step inside a scenario (and a cached `llm-action` realization) also gets `ctx` (the mutable object shared across the run's steps) and `assert` (mechanical checks tallied into the run's `assertionSummary`). Neither exists in `execute` itself. See the [scenario reference](./scenario.md).

**Description:**

- Code runs in an async context; use `await` and `return` directly.
- Max 50 tool calls per execution; fail-fast on first error with `failedTool` in the response.
- **Secrets:** `{{secret:NAME.FIELD}}` references may be written in the code (e.g. as a `callTool` input value); each is resolved per nested call, against that call's real destination, and refused there if the tool is no sink (see [secrets](./secrets.md)). A credential written into the code as a literal stays in this `execute` call's own record — use a reference.

**Bindings (available inside your code):**

| Binding | Description |
|--------|-------------|
| **`page`** | **(Browser platform only.)** Playwright [Page](https://playwright.dev/docs/api/class-page) instance for the current session. Use for navigation, DOM, or in-page script. All async methods must be called with `await` (e.g. `await page.title()`, `await page.goto(url)`, `await page.evaluate(() => ...)`). |
| **`callTool(name, input, returnOutput?)`** | Invoke any registered MCP tool from inside execute. **Always use `await`** — it returns a Promise. See below. |
| **`args`** | Plain object from the MCP `args` input (default `{}`); opaque, not validated. Read via plain JS, e.g. `const { baseUrl } = args;`. Empty when invoked via the CLI `run execute` (no `--args` flag) — inline values into `--code` there instead. |

**`callTool(name, input, returnOutput?)` — arguments:**

| Argument | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | Tool name with underscore (e.g. `'navigation_go-to'`, `'content_take-screenshot'`, `'a11y_take-aria-snapshot'`). |
| `input` | object | Yes | Tool input: key-value map matching the tool’s parameters (camelCase, e.g. `{ url: 'https://example.com' }`, `{ selector: 'e1', value: 'text' }`). |
| `returnOutput` | boolean | No | Default `false`. When `true`, the tool’s output is attached to that call’s entry in the response `toolCalls` array (as `output`) — and still returned from `callTool` for in-code use. |

- **Usage:** `await callTool('navigation_go-to', { url: 'https://example.com' });` or `const out = await callTool('content_get-as-text', {}, true);` — on failure `callTool` throws; response includes `failedTool` with the tool name and error.
- **`page` (browser):** e.g. `await page.title()`, `await page.evaluate(() => document.title)`, `await page.locator('button').click()`, `await page.goto(url)`. Not available on Node platform.
- **Navigating clicks (browser):** `await callTool('interaction_click', { selector: 'e7', waitForNavigation: true }, true)` returns the new page's ARIA snapshot + refs; refs from the previous page are refused after it. A navigation done through `page` (`page.locator(...).click()`, `page.goto`) returns no snapshot — take one with `a11y_take-aria-snapshot`.
- **Nested browser calls behave like top-level ones:** each nested browser `callTool` first exports the page's pending OpenTelemetry spans and logs (see [o11y](./o11y.md#opentelemetry-in-the-page)).

**Examples:**

```bash
# Return page title
ironbee-browser-devtools-cli run execute --code "return await page.title();"

# Batch: snapshot then screenshot (returnOutput=true to get results in response)
ironbee-browser-devtools-cli run execute --code "await callTool('a11y_take-aria-snapshot', {}, true); await callTool('content_take-screenshot', {}, true);"

# Custom timeout
ironbee-browser-devtools-cli run execute --code "await page.evaluate(() => 1+1);" --timeout-ms 10000

# Run script body from a file
ironbee-browser-devtools-cli run execute --file ./scripts/login-flow.js

# JSON output
ironbee-browser-devtools-cli --json run execute --code "return await page.title();"
```

**Output (JSON):**

Response includes:

- `toolCalls` — the complete, ordered list of every nested `callTool` invocation. Each entry always has `name` plus per-call timing (`startTime`, `endTime`, `duration` in ms); `output` is present only when the call used `returnOutput: true`; `failed: true` marks the call that threw (absent on success); composite calls (`scenario-run`) expose the inner run's `toolCalls` under `children` (recursively).
- `logs` — captured `console.log` / `warn` / `error`.
- `result` — the code's return value (JSON-safe; undefined on error or when nothing is returned).
- `error` and optionally `failedTool` (`{ name, error }`) on failure — partial `toolCalls` / `logs` are still returned.
