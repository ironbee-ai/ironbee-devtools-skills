---
name: ironbee-android-devtools-cli
description: CLI for driving an Android emulator (AVD) over adb and an on-device IronBee helper. Use when the user needs to connect to an emulator (attach to a running one or boot/manage an AVD; one session per emulator), tap/swipe/scroll/type/drag/pinch/press back on the UI (repeated taps, scroll until an element is visible, settle reports of what changed), wait for an element or a still screen, read the UI/accessibility tree or audit a screen for accessibility issues, answer permission prompts and system dialogs, change device settings (app permissions, dark mode, text size, GPS location, animations, airplane/Wi-Fi/mobile data, fingerprint), use the clipboard and soft keyboard, install/uninstall/clear apps or send broadcasts, take screenshots or screen recordings (screenshot diffs, recording contact sheets), capture logcat (per app), capture HTTP(S) requests in-process (Frida OkHttp hook — no proxy/CA, pinning bypassed), mock/intercept HTTP responses, pin a W3C trace id across app API calls, measure app performance, wait for network idle, or compare a screen against a Figma design. Emulator-only (no physical devices, no on-device tracepoints); network capture/mocking needs a rootable emulator image. Requires daemon; connect a device before other commands. Also covers the creds-gated Jira and Linear issue-tracker domains: fetch/search issues, download attachments, attach evidence, comment, transition/set state, and report verification results back to the tracker.
allowed-tools: Bash(ironbee-android-devtools-cli:*)
---

# IronBee Android DevTools CLI

Command-line interface for driving an Android emulator over `adb`. Part of [IronBee DevTools](https://github.com/ironbee-ai/ironbee-devtools). Collects the same data categories as the other platforms — screenshots, video, logs (logcat), the UI/accessibility tree, and performance metrics — and drives the UI via taps, gestures, key events, text input, and deep links. It also answers permission prompts and dialogs and sets device state (permissions, appearance, text size, location, animations, network, clipboard, apps).

`device connect` installs (when the device has none, or another version) and starts a small **IronBee helper** on the emulator (`ai.ironbee.devtools.helper`, an instrumentation holding the device's UI automation connection). Through it UI reads take milliseconds instead of seconds, taps and multi-finger gestures are injected directly, and `interaction input-text` sets a field's text and reads it back. When the helper cannot start, every tool falls back to `uiautomator` / `input` / `screencap`, except multi-finger gestures (`pinch`, `multi-finger-tap`) and the clipboard, which need it. `ANDROID_HELPER_ENABLE=false` turns it off.

It also captures HTTP(S) traffic **in-process via a Frida OkHttp hook** — no proxy, no CA install, certificate pinning bypassed — and can mock or intercept those requests and pin a W3C trace id across the app's API calls. This path covers OkHttp-based stacks (React Native/Expo, Retrofit, Android `HttpURLConnection`) over HTTP/1.1 and HTTP/2; native / Flutter / Cronet are not covered. It provisions `frida-server` on first use, so it needs a **rootable emulator image** (Google APIs or AOSP — not a Play Store image).

Scope: **Android emulator only.** Physical devices and on-device debugging (tracepoints/logpoints/etc.) are out of scope. For browser UIs use [../ironbee-browser-devtools-cli/SKILL.md](../ironbee-browser-devtools-cli/SKILL.md); for Node.js processes use [../ironbee-node-devtools-cli/SKILL.md](../ironbee-node-devtools-cli/SKILL.md); for server APIs use [../ironbee-backend-devtools-cli/SKILL.md](../ironbee-backend-devtools-cli/SKILL.md).

## Installation

```bash
# Install this skill (skills.sh)
npx skills add ironbee-ai/ironbee-devtools-skills

# Install the CLI binary (same package as the rest of IronBee DevTools)
npm install -g @ironbee-ai/devtools
```

Requires **Node.js >= 22.16.0** (`engines.node` in the package): the backend `db` domain's SQLite engine and the `FTS5` scenario-search strategy run on Node's built-in `node:sqlite`, which replaced the last native dependency.


You also need the Android SDK with `adb` (and `emulator` for managed mode). The CLI resolves them from `ANDROID_HOME` / `ANDROID_SDK_ROOT` or the OS-default SDK location (macOS `~/Library/Android/sdk`, Windows `%LOCALAPPDATA%\Android\Sdk`, Linux `~/Android/Sdk`). Override with `ANDROID_ADB_PATH` / `ANDROID_EMULATOR_PATH` if they live elsewhere.

## Port note

All IronBee DevTools CLIs default to daemon port `2020`. To run the Android daemon alongside browser (2020), node (2021), and backend (2022) daemons, start it on its own port and pass `--port` to every Android CLI call:

```bash
PLATFORM=android ironbee-android-devtools-cli daemon start --port 2023
ironbee-android-devtools-cli --port 2023 device list-targets
```

## Quick Start

```bash
# 1. Start daemon (if not running)
ironbee-android-devtools-cli daemon start

# 2. List connectable targets (running emulators + defined AVDs)
ironbee-android-devtools-cli --json device list-targets

# 3. Connect (attach to a running emulator by serial)
ironbee-android-devtools-cli --session-id my-app device connect --serial emulator-5554

# 4. Launch the app under test
ironbee-android-devtools-cli --session-id my-app device launch-app --package-name com.example.app

# 5. Read the UI tree (structured, gives refs)
ironbee-android-devtools-cli --session-id my-app --json a11y take-ui-snapshot

# 6. Tap an element by ref; --settle waits for the screen to stop moving
#    and reports what changed, with fresh refs (no separate snapshot needed)
ironbee-android-devtools-cli --session-id my-app --json interaction tap --ref e5 --settle
```

## Global Options

| Option | Description | Default |
|--------|-------------|---------|
| `--port <number>` | Daemon server port | `2020` |
| `--session-id <string>` | Session for emulator connection persistence | auto |
| `--json` | Output as JSON (recommended for AI) | `false` |
| `--quiet` | Suppress log messages | `false` |
| `--verbose` | Enable debug output | `false` |
| `--timeout <ms>` | How long the CLI waits for a tool's answer (`0` = no limit). Keep it above the tool wait in force (`--timeout-ms`, `--wait-ms`), a tool's default included, since a 30000 default would otherwise be cut first: when it runs out the CLI fails with "The operation was aborted due to timeout" while the daemon finishes the call | `30000` |

**AI Agent Recommended:**

```bash
ironbee-android-devtools-cli --json --quiet --session-id "android-session" <command>
```

## Verification model (raw read → trigger → verify)

There is no assert tool. Trigger an action (tap, launch an app, deep link), then read raw observations and decide for yourself. Default to the UI tree (`a11y take-ui-snapshot`) — it is structured, gives `ref`s, and is the cheap way to confirm state. **Do NOT screenshot after every action**: `content take-screenshot` is heavy (capture + encode + upload). Take one only when the UI tree is insufficient (visual-only state: rendering, images, layout, custom-drawn views) or once to confirm after a screen change — and pass `--scale 0.4` when you will read the image back yourself.

**Fewer turns.** Wait with `sync wait-for` (`present` / `absent` / `stable`, a selector) instead of a snapshot loop; it answers the element's ref. `interaction scroll --until '{"text":"…"}'` scrolls to an element in one call. `interaction tap --count 3` taps repeatedly in one call. `--settle` on any interaction tool waits for the screen to stop changing and answers what changed, with fresh refs, so a separate snapshot is usually not needed. `interaction drag` / `pinch` / `multi-finger-tap` cover gestures a swipe cannot.

**Going back and dialogs.** `interaction back` presses BACK. A permission prompt or a system dialog blocks the app: `alert get` names it, `alert accept` / `alert dismiss` press its button; `settings set-permission` skips the prompt altogether.

**Accessibility.** `a11y audit` checks the current screen for controls with nothing to announce, touch targets under 48dp and controls announced alike. It does not see contrast or clipped text — never call a screen accessible on its result alone.

Emulator performance numbers are NOT representative of a real device (the emulator runs on the host CPU) — use `o11y get-perf-metrics` comparatively only.

## Tool Domains

| Domain | Description | Reference |
|--------|-------------|-----------|
| device | Connection and lifecycle, one session per emulator (connect, disconnect, status, list-targets, launch-app, terminate-app, set-orientation) | [device](./references/device.md) |
| content | Screenshot, screen recording, screenshot diff, recording contact sheet (take-screenshot, start-recording, stop-recording, compare-screenshots, make-contact-sheet) | [content](./references/content.md) |
| a11y | UI/accessibility tree, element resolution, accessibility audit (take-ui-snapshot, find-element, audit) | [a11y](./references/a11y.md) |
| interaction | Tap, gestures, scroll, type, keys, back, deep links; `--settle` on all (tap, double-tap, long-press, swipe, scroll, input-text, press-key, back, deep-link, drag, pinch, multi-finger-tap) | [interaction](./references/interaction.md) |
| o11y | Logcat capture, in-process HTTP(S) capture, performance, W3C trace context (log-read, log-follow, log-get-followed, log-stop-follow, get-http-requests, get-perf-metrics, new-trace-id, set-trace-context, get-trace-context, get-trace, get-session-traces, get-trace-logs, get-session-logs) | [o11y](./references/o11y.md) |
| stub | Proxy-free HTTP mocking / request interception via the Frida OkHttp hook (mock-http-response, intercept-http-request, list, clear) | [stub](./references/stub.md) |
| sync | Wait for a UI state or for emulator network idle (wait-for, wait-for-network-idle) | [sync](./references/sync.md) |
| figma | Compare the current screen against a Figma design (compare-screen-with-design) | [figma](./references/figma.md) |
| alert | Permission prompts and system dialogs (get, accept, dismiss) | [alert](./references/alert.md) |
| settings | Device state: permissions, appearance, text size, location, animations, fingerprint, network (set-permission, set-appearance, set-text-size, set-location, set-animations, biometric, set-network) | [settings](./references/settings.md) |
| app | Install, remove, reset apps; broadcast intents (install, uninstall, clear-data, broadcast) | [app](./references/app.md) |
| clipboard | Device clipboard (read, write) | [clipboard](./references/clipboard.md) |
| keyboard | Soft keyboard (status, dismiss) | [keyboard](./references/keyboard.md) |
| execute | Batch tool calls via JavaScript (`run execute`; CLI and MCP). **Note:** only `callTool` is available inside the VM (no `page` binding — that is browser-only). | [execute](./references/execute.md) |
| secrets | The run's secrets: `secrets list` names each one and its `{{secret:NAME.FIELD}}` reference. This platform has no sink tool, so a reference is refused in its tools (shared domain) | [secrets](./references/secrets.md) |
| jira | Jira issue tracker: intake, evidence, outcome, verification report (creds-gated shared domain; writes opt-in) | [jira](./references/jira.md) |
| linear | Linear issue tracker: intake, evidence, outcome, verification report (creds-gated shared domain; writes opt-in) | [linear](./references/linear.md) |

**Jira / Linear** are platform-agnostic shared issue-tracker domains (like scenario/execute) — registered on every platform CLI, but **only when credentials are configured**: jira needs `JIRA_BASE_URL` plus `JIRA_EMAIL` + `JIRA_API_TOKEN` (Cloud) or `JIRA_PAT` (Server/DC); linear needs `LINEAR_API_KEY`. Without creds the `jira` / `linear` subcommand group does not exist. Write tools (add-comment, attach-file, create/update-issue, transition-issue / set-state, link-issue, report-verification) additionally require `JIRA_WRITE_ENABLED=true` / `LINEAR_WRITE_ENABLED=true` (default off ⇒ read-only intake tools only). Close the loop after a verification run: `ironbee-android-devtools-cli jira report-verification --key PROJ-123 --result pass --report "..." --artifacts ./artifacts/evidence.png` (linear: same shape with `--state` instead of `--transition`). See [jira](./references/jira.md) / [linear](./references/linear.md).

**Full `scenario` surface on this CLI.** The Android CLI registers the scenario CRUD subcommands (`scenario-add` / `scenario-update` / `scenario-delete` / `scenario-list` / `scenario-search` / `scenario-recorded-actions`) plus a direct `scenario-run` subcommand under the `default` group — e.g. `ironbee-android-devtools-cli default scenario-run --name <name>` (with `--args` / `--param key=value` / `--timeout-ms`, and `--resume` / `--step-by-step` / `--refresh` for step-based scenarios). `scenario-run` is also reachable from inside `run execute` via `await callTool('scenario-run', { name: '...' })`. See the [scenario](./references/scenario.md) reference. Inside a scenario script only `callTool` is available (no `page` binding — that is browser-only). The same `default` group holds `flush`, which waits until the session's background reporting (collector events, artifact uploads such as recordings, scenario step events) has been sent — call it before ending a run.

## Connection model (one target per session)

Connect with `device connect`. Launch modes:

| Mode | What it does | On disconnect |
|------|--------------|---------------|
| `attach` (default) | Connect to an already-running emulator | Leaves it running |
| `managed` | Boot an AVD on connect | Shuts down the emulator it booted |

Target selection order: explicit `--serial` > the single running emulator > booting `--avd-name` (or `ANDROID_DEFAULT_AVD`). When multiple emulators are running and no serial/avd is given, connect fails and lists targets — enumerate them first with `device list-targets`.

**One session per emulator.** A session claims its emulator at `device connect` and gives it back at disconnect / session close: two sessions on one screen would press each other's buttons and read each other's screens. Connecting to an emulator another live IronBee session holds fails with who holds it; `device list-targets` marks such targets with `inUseBy`. Pick another emulator or wait — pass `--take-over` only when the user says that session is gone or should lose the device. A claim whose process is gone is taken over without asking.

**Awake for the session.** Connect turns the screen on when the emulator slept (`wokeUp: true`) and keeps it on until disconnect (`ANDROID_KEEP_AWAKE_ENABLE`): a sleeping device shows no window, so every read would come back empty.

**The session app.** The package `device launch-app` started is the default for tools with an optional `--package-name` (`launch-app`, `terminate-app`, `a11y audit`, `o11y get-perf-metrics`, `settings set-permission`, `app uninstall`, `app clear-data`); with no session app, most of them use the app in front, but `app uninstall` / `app clear-data` never do. Device settings the session changed (network, animations, text size, appearance, location) are put back at disconnect.

## CLI Management Commands

### Daemon

```bash
ironbee-android-devtools-cli daemon status
ironbee-android-devtools-cli daemon start
ironbee-android-devtools-cli daemon stop
ironbee-android-devtools-cli daemon restart
ironbee-android-devtools-cli daemon info
```

### Session

```bash
ironbee-android-devtools-cli session list
ironbee-android-devtools-cli session info <session-id>
ironbee-android-devtools-cli session delete <session-id>
```

### Tools

```bash
ironbee-android-devtools-cli tools list
ironbee-android-devtools-cli tools search <query>
ironbee-android-devtools-cli tools info <tool-name>
```

### Config

```bash
ironbee-android-devtools-cli config
```

## Android-specific configuration

| Env var | Type | Default | Purpose |
|---------|------|---------|---------|
| `ANDROID_ADB_PATH` | string | (resolved from SDK) | Explicit path to the `adb` binary. |
| `ANDROID_EMULATOR_PATH` | string | (resolved from SDK) | Explicit path to the `emulator` binary (managed mode + AVD listing). |
| `ANDROID_DEFAULT_SERIAL` | string | (unset) | Default emulator serial for `device connect` when none is given. |
| `ANDROID_DEFAULT_AVD` | string | (unset) | Default AVD name to boot in `managed` mode when none is given. |
| `ANDROID_LOG_BUFFER_SIZE` | number | `1000` | Per-follower logcat ring-buffer line cap (`o11y log-follow`). |
| `ANDROID_LOG_REDACT_ENABLE` | boolean | `true` | Redact well-known secrets from logcat before returning lines. |
| `ANDROID_HELPER_ENABLE` | boolean | `true` | Drive the device through the IronBee on-device helper (fast UI reads, injected taps/gestures, text set and read back); `false` uses `uiautomator` / `input` only, and `pinch` / `multi-finger-tap` / `clipboard` then fail. |
| `ANDROID_KEEP_AWAKE_ENABLE` | boolean | `true` | Wake the emulator at connect and keep its screen on for the session (put back at disconnect). |
| `ANDROID_IME_ENABLE` | boolean | `true` | When the helper cannot set a field's text, type it through a bundled IME (Unicode-safe, auto-installed) instead of adb keystrokes. |
| `ANDROID_IME_APK_PATH` | string | (auto-download) | Path to the IME APK, for hosts that cannot download it. |
| `MOBILE_SELECTOR_WAIT_MS` | number | `3000` | How long a tap-style selector waits for its element to appear before the tool fails; `0` = no wait. |
| `MOBILE_DEVICE_CLAIMS_ENABLE` | boolean | `true` | One session per emulator (`device connect` claims it); `false` turns claims off. |
| `ANDROID_NETWORK_AUTOSTART` | boolean | `false` | Start network capture at `device connect` / `device launch-app` instead of at the first network / stub tool call, so the app's traffic is buffered from its start. |
| `ANDROID_FRIDA_SERVER_PATH` | string | (auto-download) | Explicit path to a `frida-server` binary for network capture; omit to let the daemon download/provision it. |
| `ANDROID_HTTP_CAPTURE_BUFFER_SIZE` | number | `1000` | Per-session ring-buffer cap for captured HTTP requests (`o11y get-http-requests`). Legacy fallback: `ANDROID_HTTP_REQUESTS_BUFFER_SIZE`. |
| `ANDROID_HTTP_CAPTURE_BODY_MAX_BYTES` | number | `262144` | Max captured request/response body size in bytes (larger bodies are truncated). Legacy fallback: `ANDROID_HTTP_BODY_MAX_BYTES`. |
| `ANDROID_HTTP_HEADERS_REDACT` | string (csv) | `authorization,cookie,x-api-key` | Header names redacted when `--include-headers` is set. |
| `ANDROID_HTTP_BODY_REDACT_KEYS` | string (csv) | `password,token,secret,…` | JSON body keys redacted recursively when `--include-bodies` is set. |

## Examples

### Trigger-and-verify a login flow

```bash
SESSION="--session-id login"

ironbee-android-devtools-cli $SESSION device connect --serial emulator-5554
ironbee-android-devtools-cli $SESSION device launch-app --package-name com.example.app

# Read the UI tree and find the username field
ironbee-android-devtools-cli $SESSION --json a11y take-ui-snapshot

# Type into fields (the helper sets the text and reads it back: check "verified"), then tap login
ironbee-android-devtools-cli $SESSION --json interaction input-text --resource-id "com.example.app:id/username" --text "alice"
ironbee-android-devtools-cli $SESSION --json interaction input-text --resource-id "com.example.app:id/password" --text "secret"
ironbee-android-devtools-cli $SESSION interaction tap --text "Sign in"

# Wait for the next screen in one call (satisfied: false on timeout, not an error)
ironbee-android-devtools-cli $SESSION --json sync wait-for --text "Welcome back" --timeout-ms 15000
```

### Fewer turns: wait, scroll to, tap repeatedly

```bash
SESSION="--session-id cart"

# Wait for a loading spinner to go away
ironbee-android-devtools-cli $SESSION --json sync wait-for --state absent --resource-id "com.example.app:id/progress"

# Scroll until the product is visible; the answer carries its ref
ironbee-android-devtools-cli $SESSION --json interaction scroll --until '{"text":"Espresso beans"}'

# Tap "+" three times in one call and get what changed, with fresh refs
ironbee-android-devtools-cli $SESSION --json interaction tap --content-desc "Increase quantity" --count 3 --settle
```

### Permission prompt, dialog, device state

```bash
SESSION="--session-id perms"

# Skip the prompt: grant up front (the app must declare the permission)
ironbee-android-devtools-cli $SESSION --json settings set-permission --action grant --permission location --package-name com.example.app

# Or answer a prompt / dialog that is already on screen
ironbee-android-devtools-cli $SESSION --json alert get
ironbee-android-devtools-cli $SESSION --json alert accept

# Dark mode, a GPS position, airplane mode (all put back at disconnect)
ironbee-android-devtools-cli $SESSION --json settings set-appearance --appearance dark
ironbee-android-devtools-cli $SESSION --json settings set-location --latitude 52.52 --longitude 13.405
ironbee-android-devtools-cli $SESSION --json settings set-network --airplane
```

### Correlate a UI action with logcat

```bash
SESSION="--session-id logs"

# Start following the app's logcat (kept across relaunches of the app)
ironbee-android-devtools-cli $SESSION --json o11y log-follow --package-name com.example.app

# Trigger the action
ironbee-android-devtools-cli $SESSION interaction tap --text "Checkout"

# Drain the buffered lines, filtered to errors (with one follower running, --follow-id may be left out;
# a drain clears the whole buffer, filtered-out lines included)
ironbee-android-devtools-cli $SESSION --json o11y log-get-followed --level ERROR
```

### Capture (and trace-correlate) app HTTP traffic

Network capture is forward-looking — start it, then trigger traffic, then read. Requires a rootable emulator image.

```bash
SESSION="--session-id net"

ironbee-android-devtools-cli $SESSION device connect --serial emulator-5554
ironbee-android-devtools-cli $SESSION device launch-app --package-name com.example.app

# Pin a trace id the backend can later be searched by, then start capture
ironbee-android-devtools-cli $SESSION --json o11y new-trace-id
ironbee-android-devtools-cli $SESSION --json o11y get-http-requests   # first call starts capture

# Trigger traffic in the app, then read what was captured (headers/bodies opt-in)
ironbee-android-devtools-cli $SESSION interaction tap --text "Refresh"
ironbee-android-devtools-cli $SESSION --json o11y get-http-requests --url-pattern "*/api/*" --include-headers --include-bodies
```

### Mock or intercept a response

```bash
# Short-circuit an endpoint with a canned response
ironbee-android-devtools-cli --json stub mock-http-response --url-glob "https://api.example.com/me" --status 200 --body '{"name":"Alice"}'

# Or mutate an outgoing request's headers
ironbee-android-devtools-cli --json stub intercept-http-request --url-glob "https://api.example.com/*" --set-headers '{"X-Test":"1"}'

ironbee-android-devtools-cli --json stub list
ironbee-android-devtools-cli stub clear
```

### Batch with execute

```bash
# Run multiple tool calls in one request — Android exposes only callTool (no `page`)
ironbee-android-devtools-cli run execute --code "await callTool('device_status', {}, true); await callTool('a11y_take-ui-snapshot', {}, true);"
```

## Interactive Mode

```bash
ironbee-android-devtools-cli interactive
```

| Command | Description |
|---------|-------------|
| `help` | Show commands |
| `exit`, `quit` | Exit |
| `device connect` | Connect to an emulator |
| `device status` | Connection status |
| `<domain> <tool>` | Execute tool |

## Shell Completions

```bash
eval "$(ironbee-android-devtools-cli completion bash)"
eval "$(ironbee-android-devtools-cli completion zsh)"
```
