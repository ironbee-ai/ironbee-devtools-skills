# Interaction Tools

User interaction simulation commands. All tools accept **CSS selector or ref** (e.g. `e1`, `@e1`) from the last snapshot (`a11y take-aria-snapshot`, a navigation tool, or a navigating `interaction click`). Use refs when selectors are fragile or elements lack stable IDs.

**Refs are refused, not waited for, once stale.** A ref resolves only while the page is still the one its snapshot was taken on (origin + path + hash route; query string and plain anchors ignored). A ref-shaped selector with no snapshot, from another page, or unknown fails at once instead of waiting out `--timeout-ms`: take a fresh snapshot (or use the refs the navigating call returned).

**Action marks.** `click` (a ripple at the click point, drawn before the click), `fill` / `select` / `hover` (a box around the element, drawn after), `press-key` (a box around the focused element, only with `--selector`) and `drag` (a box around source and target) mark what they act on, so a screen recording shows each action. `--animate` forces the mark for one call; by default it follows the recording (marks while a screen recording runs, none otherwise; `BROWSER_ACTION_ANIMATION=true|false` forces it server-wide). `scroll` is never marked. A mark that fails to draw never fails the action.

## click

Click an element on the page.

```bash
ironbee-browser-devtools-cli interaction click --selector <selector-or-ref>
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--selector` | string | Yes | - | CSS selector or ref (e1, @e1) for element to click |
| `--timeout-ms` | number | No | 10000 | Timeout when waiting for element (`BROWSER_SELECTOR_TIMEOUT_MS`) |
| `--wait-for-navigation` | boolean | No | `false` | Wait for the navigation the click triggers (use when the click opens a new page), then up to 5 s for `load` and the page's own requests; returns the new page's ARIA snapshot |
| `--wait-for-timeout-ms` | number | No | 30000 | Timeout for the navigation plus its settle when `--wait-for-navigation` is set (`BROWSER_NAVIGATION_WAIT_TIMEOUT_MS`) |
| `--include-snapshot` | boolean | No | = `--wait-for-navigation` | Return an ARIA snapshot with refs after the click. Switch only: passing it sends `true`; to send `false` on a navigating click, call via MCP / `run execute` |
| `--animate` | boolean | No | recording running | Draw a ripple at the click point so the click shows in recordings |

**Navigating clicks.** With `--wait-for-navigation` the click waits for the navigation, then for the page's `load` event and its own requests to go quiet (500 ms with none in flight; requests to the page's registrable domain only, not ads, trackers, WebSockets or EventSources), 5 s at most for both. The result then carries `output` (page URL, title, ARIA tree) and `refs`: the previous page's refs stop working, use these. When the page goes quiet for 5 s without navigating, the call **fails** instead of holding the full timeout: "The action completed and the page went quiet without navigating (no network activity for 5000ms). Ensure the click triggers a page load (e.g. link or submit)." The click did happen. So a submit that stays on the page (wrong credentials, a validation error) returns this error, not a snapshot: take one with `a11y take-aria-snapshot` to read the page. While an EventSource the click opened is still open the page does not count as quiet, since its end may be what navigates.

**Output (JSON):** `{}` for a plain click; with a snapshot (`--include-snapshot`, or by default with `--wait-for-navigation`):

```json
{
  "output": "- Page URL: https://app.example.com/dashboard\n- Page Title: Dashboard\n...",
  "refs": { "e1": { "role": "link", "name": "Settings", "selector": "..." } }
}
```

**Examples:**

```bash
# Click by ref (from ARIA snapshot)
ironbee-browser-devtools-cli a11y take-aria-snapshot
ironbee-browser-devtools-cli interaction click --selector "e1"

# Click a button
ironbee-browser-devtools-cli interaction click --selector "button#submit"

# Click by data-testid
ironbee-browser-devtools-cli interaction click --selector "[data-testid='login-btn']"

# Submit and land on the next page with its refs in one call
# (a submit that stays on the page fails with "...went quiet without navigating...", though the click happened)
ironbee-browser-devtools-cli --json interaction click --selector "button[type=submit]" --wait-for-navigation
```

---

## fill

Fill out an input field (clears existing content first).

```bash
ironbee-browser-devtools-cli interaction fill --selector <selector-or-ref> --value <value>
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--selector` | string | Yes | - | CSS selector or ref (e1, @e1) for input field |
| `--value` | string | Yes | - | Value to fill. May be a `{{secret:NAME.FIELD}}` reference (see [secrets](./secrets.md)) |
| `--timeout-ms` | number | No | 10000 | Timeout when waiting for element |
| `--animate` | boolean | No | recording running | Draw a box around the field so the fill shows in recordings |

**Credentials.** `fill` is the browser's secret sink: write the reference from `secrets list` into `--value` (and nowhere else — a reference in any other field is refused). The value is typed for the secret's bound origins only, checked against the frame the field is in, and a `login-credentials` password goes into an `<input type="password">` only; anything else is an error, never typed as literal text.

**Password fields stay out of the record.** When a literal (not a reference) is typed into a password field, the call's record (the IronBee tool-call event, the live view, a nested call's node in `execute` / `scenario-run`) shows `--value` as `[masked]`, and the literal reads `[masked]` in that call's response and error. The call itself is unchanged. Known limits: a password written into a `run execute` script or a `scenario-run`'s args stays in that container's own record; a field in a closed shadow root is never recognised; a fill through a `<label>` may be recorded unmasked when the page moves focus away right after the write, when the element is replaced on input, or when the label's control is hidden or disabled (the write fails before the control has focus). Use a `{{secret:…}}` reference to keep a credential out of every record.

**Examples:**

```bash
# Fill text input
ironbee-browser-devtools-cli interaction fill --selector "#email" --value "user@example.com"

# Fill password from the run's secrets (see secrets list)
ironbee-browser-devtools-cli interaction fill --selector "input[type=password]" --value "{{secret:app-login.password}}"

# Fill textarea
ironbee-browser-devtools-cli interaction fill --selector "textarea#message" --value "Hello world"
```

---

## hover

Hover over an element.

```bash
ironbee-browser-devtools-cli interaction hover --selector <selector-or-ref>
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--selector` | string | Yes | - | CSS selector or ref (e1, @e1) for element to hover |
| `--timeout-ms` | number | No | 10000 | Timeout when waiting for element |
| `--animate` | boolean | No | recording running | Draw a box around the element so the hover shows in recordings |

**Examples:**

```bash
# Hover over menu
ironbee-browser-devtools-cli interaction hover --selector ".dropdown-menu"

# Hover to reveal tooltip
ironbee-browser-devtools-cli interaction hover --selector "[data-tooltip]"
```

---

## select

Select an option from a dropdown.

```bash
ironbee-browser-devtools-cli interaction select --selector <selector-or-ref> --value <value>
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--selector` | string | Yes | - | CSS selector or ref (e1, @e1) for select element |
| `--value` | string | Yes | - | Option value to select |
| `--timeout-ms` | number | No | 10000 | Timeout when waiting for element |
| `--animate` | boolean | No | recording running | Draw a box around the control so the selection shows in recordings |

**Examples:**

```bash
# Select by value
ironbee-browser-devtools-cli interaction select --selector "#country" --value "US"

# Select by visible text
ironbee-browser-devtools-cli interaction select --selector "#size" --value "Large"
```

---

## press-key

Press a keyboard key. Supports optional hold and repeat (e.g. for scroll-by-key).

```bash
ironbee-browser-devtools-cli interaction press-key --key <key> [options]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--key` | string | Yes | - | Key to press (e.g., Enter, Tab, Escape, ArrowDown, Space) |
| `--selector` | string | No | - | CSS selector or ref (e1, @e1) to focus before pressing |
| `--hold-ms` | number | No | - | Ms between keydown and keyup |
| `--repeat` | boolean | No | `false` | Repeat key while holdMs (e.g. for scroll) |
| `--repeat-interval-ms` | number | No | `50` | Interval between repeated presses when repeat=true (min 10) |
| `--timeout-ms` | number | No | 10000 | Timeout when waiting for selector (if used) |
| `--animate` | boolean | No | recording running | Draw a box around the focused element (with `--selector` only) so the key shows in recordings |

**Password fields stay out of the record.** When the key may type a character (anything but modifiers, `Enter`, `Tab`, `Escape`, arrows and similar non-printing keys) and goes into a password field, the call's record shows `--key` as `[masked]`. The field is the `--selector` element (or a password field focused in that element's own frame); without `--selector`, a password field focused in the main frame. The check is capped at 300 ms: past it the key is pressed and the record is left unmasked. Known limit: a character pressed **without** `--selector` into a password field focused inside an iframe is recorded unmasked — name the field with `--selector`, or use `fill` (better: a `{{secret:…}}` reference with `fill`).

**Examples:**

```bash
# Press Enter
ironbee-browser-devtools-cli interaction press-key --key "Enter"

# Press Tab to navigate
ironbee-browser-devtools-cli interaction press-key --key "Tab"

# Press Escape to close modal
ironbee-browser-devtools-cli interaction press-key --key "Escape"

# Press on specific element
ironbee-browser-devtools-cli interaction press-key --selector "#search" --key "Enter"
```

---

## scroll

Scroll the page viewport or a scrollable element.

```bash
ironbee-browser-devtools-cli interaction scroll [options]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--mode` | enum | No | `by` | `by` (dx/dy), `to` (x/y), `top`, `bottom`, `left`, `right` |
| `--selector` | string | No | - | CSS selector or ref for scroll container (omit = viewport) |
| `--dx` | number | No | - | Delta X for mode=by (pixels) |
| `--dy` | number | No | - | Delta Y for mode=by (pixels) |
| `--x` | number | No | - | Absolute X for mode=to |
| `--y` | number | No | - | Absolute Y for mode=to |
| `--behavior` | enum | No | `auto` | `auto` or `smooth` |

**Examples:**

```bash
# Scroll down by 500px
ironbee-browser-devtools-cli interaction scroll --mode by --dy 500

# Scroll to bottom of page
ironbee-browser-devtools-cli interaction scroll --mode bottom

# Scroll inside a container
ironbee-browser-devtools-cli interaction scroll --selector "#sidebar" --mode bottom

# Scroll up
ironbee-browser-devtools-cli interaction scroll --mode by --dy -200

# Smooth scroll to position
ironbee-browser-devtools-cli interaction scroll --mode to --x 0 --y 1000 --behavior smooth
```

---

## drag

Drag an element to another location.

```bash
ironbee-browser-devtools-cli interaction drag --source-selector <selector-or-ref> --target-selector <selector-or-ref>
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--source-selector` | string | Yes | - | CSS selector or ref (e1, @e1) for element to drag |
| `--target-selector` | string | Yes | - | CSS selector or ref (e2, @e2) for drop target |
| `--timeout-ms` | number | No | 10000 | Timeout when waiting for elements |
| `--animate` | boolean | No | recording running | Draw a box around source and target so the drag shows in recordings |

**Examples:**

```bash
ironbee-browser-devtools-cli interaction drag --source-selector ".draggable" --target-selector ".dropzone"

# Using refs from ARIA snapshot
ironbee-browser-devtools-cli interaction drag --source-selector "e1" --target-selector "e2"
```

---

## resize-viewport

Resize the browser viewport.

```bash
ironbee-browser-devtools-cli interaction resize-viewport --width <px> --height <px>
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--width` | number | Yes | - | Viewport width in pixels |
| `--height` | number | Yes | - | Viewport height in pixels |

**Examples:**

```bash
# Mobile viewport
ironbee-browser-devtools-cli interaction resize-viewport --width 375 --height 667

# Desktop viewport
ironbee-browser-devtools-cli interaction resize-viewport --width 1920 --height 1080

# Tablet viewport
ironbee-browser-devtools-cli interaction resize-viewport --width 768 --height 1024
```

---

## resize-window

Resize the real browser window (OS-level). Best with Chromium and headful mode.

```bash
ironbee-browser-devtools-cli interaction resize-window [options]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--width` | number | No* | - | Window width in pixels (*required when state=normal) |
| `--height` | number | No* | - | Window height in pixels (*required when state=normal) |
| `--state` | enum | No | `normal` | `normal`, `maximized`, `minimized`, `fullscreen` (width/height ignored when not normal) |

---

## handle-dialog

Answer the native dialog (`alert` / `confirm` / `prompt`) the page opened and that is held open: accept (OK) or dismiss (Cancel).

**Availability (env-gated):** registered only when the server runs with `BROWSER_DIALOG_MODE=hold`. The other modes need no tool: `dismiss` (default) answers every dialog with Cancel as it opens (a `confirm("Delete?")` silently never deletes), `accept` answers OK (a prompt with its default). In `hold` mode a held dialog nobody answers is dismissed after `BROWSER_DIALOG_HOLD_TIMEOUT_MS` (default 60000), `beforeunload` is always accepted, and a dialog held on another tab brings that tab to the front. A held dialog blocks the page's JavaScript, so a snapshot, click or screenshot waits on it until it is answered or times out: answer it first. That includes the click whose handler opened it, which does not return until the dialog is answered or the click times out: answer it from a second call made while the click is pending, or after the click's timeout error, within `BROWSER_DIALOG_HOLD_TIMEOUT_MS`. Until the dialog has opened, `handle-dialog` fails with "no dialog is open".

```bash
ironbee-browser-devtools-cli interaction handle-dialog --action <accept|dismiss> [--prompt-text <text>]
```

**Arguments:**

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--action` | enum | Yes | - | `accept` (OK) or `dismiss` (Cancel) |
| `--prompt-text` | string | No | - | `prompt` only: the text to answer with |

**Output (JSON):** `{ "type": "confirm", "message": "Delete this item?", "accepted": true }` (`type` is `alert`, `confirm` or `prompt`).

```bash
# The click whose handler opened the dialog does not return until the dialog is answered
# (or the click times out): answer it from a second call while the click is pending.
# handle-dialog does not wait for a dialog ("no dialog is open" until it opens), so retry it,
# for about 10 s: a click that opens no dialog would otherwise keep the loop going.
ironbee-browser-devtools-cli interaction click --selector "#delete" &
for i in $(seq 20); do ironbee-browser-devtools-cli --json interaction handle-dialog --action accept && break; sleep 0.5; done
wait
```

## Form Automation Example

```bash
SESSION="--session-id form-test"

# Navigate to form
ironbee-browser-devtools-cli $SESSION navigation go-to --url "https://example.com/signup"

# Fill registration form
ironbee-browser-devtools-cli $SESSION interaction fill --selector "#firstName" --value "John"
ironbee-browser-devtools-cli $SESSION interaction fill --selector "#lastName" --value "Doe"
ironbee-browser-devtools-cli $SESSION interaction fill --selector "#email" --value "john@example.com"
ironbee-browser-devtools-cli $SESSION interaction fill --selector "#password" --value "{{secret:signup.password}}"

# Select country
ironbee-browser-devtools-cli $SESSION interaction select --selector "#country" --value "US"

# Check terms checkbox
ironbee-browser-devtools-cli $SESSION interaction click --selector "#terms"

# Submit form
ironbee-browser-devtools-cli $SESSION interaction click --selector "button[type=submit]"

# Wait for response
ironbee-browser-devtools-cli $SESSION sync wait-for-network-idle

# Verify success
ironbee-browser-devtools-cli $SESSION content get-as-text --selector ".success-message"
```

## Responsive Testing Example

```bash
SESSION="--session-id responsive-test"

# Navigate
ironbee-browser-devtools-cli $SESSION navigation go-to --url "https://example.com"

# Test mobile
ironbee-browser-devtools-cli $SESSION interaction resize-viewport --width 375 --height 667
ironbee-browser-devtools-cli $SESSION content take-screenshot --name "mobile"

# Test tablet
ironbee-browser-devtools-cli $SESSION interaction resize-viewport --width 768 --height 1024
ironbee-browser-devtools-cli $SESSION content take-screenshot --name "tablet"

# Test desktop
ironbee-browser-devtools-cli $SESSION interaction resize-viewport --width 1920 --height 1080
ironbee-browser-devtools-cli $SESSION content take-screenshot --name "desktop"
```
