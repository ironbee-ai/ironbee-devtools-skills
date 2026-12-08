---
name: ironbee-ios-devtools-cli
description: CLI for driving an app in the iOS Simulator (macOS with Xcode) through simctl and an XCUITest runner. Use when the user needs to connect to a simulator (attach to a booted one, boot one, or have a missing one created), install/launch/terminate/uninstall/clear an app, read the UI tree and get element refs, tap/type/swipe/scroll/drag/pinch (with settle to get what changed), go back, open deep links, wait for an element or a still screen, answer app and system alerts or permission prompts, take/crop/compare screenshots or record the screen, read or follow the app's unified log, read CPU and memory, run Apple's accessibility audit, switch dark mode, Dynamic Type, permissions, location or Face ID/Touch ID, read/write the pasteboard, push a notification, rotate or fold the simulator, or compare a screen against a Figma design. iOS Simulator only (no physical devices); no network capture, no HTTP mocking, no trace-id pinning. Requires daemon; connect a simulator before other commands. Also covers the creds-gated Jira and Linear issue-tracker domains.
allowed-tools: Bash(ironbee-ios-devtools-cli:*)
---

# IronBee iOS DevTools CLI

Command-line interface for driving an app in the **iOS Simulator**. Part of [IronBee DevTools](https://github.com/ironbee-ai/ironbee-devtools). Simulator management (boot, launch, terminate, permissions, location, the unified log, screen recording) goes through `xcrun simctl`; reading and touching the UI goes through a small XCUITest runner that the CLI starts on the simulator at connect and keeps up for the session. Collects the same data categories as the other platforms (screenshots, video, logs, the UI/accessibility tree, CPU and memory) and drives the UI with taps, gestures, text input, keys and deep links.

Scope: **iOS Simulator only, on macOS with Xcode (16 or newer).** A physical iPhone or iPad cannot be targeted. On any other OS the subcommands exist but `device connect` fails ("The iOS platform needs macOS with Xcode"). There is **no network capture, no HTTP stubbing, no network-idle wait and no trace-id pinning** on this platform, and nothing is injected into the app under test. For Android emulators use [../ironbee-android-devtools-cli/SKILL.md](../ironbee-android-devtools-cli/SKILL.md); for browser UIs use [../ironbee-browser-devtools-cli/SKILL.md](../ironbee-browser-devtools-cli/SKILL.md); for the app's server APIs use [../ironbee-backend-devtools-cli/SKILL.md](../ironbee-backend-devtools-cli/SKILL.md).

## Installation

```bash
# Install this skill (skills.sh)
npx skills add ironbee-ai/ironbee-devtools-skills

# Install the CLI binary (same package as the rest of IronBee DevTools)
npm install -g @ironbee-ai/devtools
```

Requires **Node.js >= 22.16.0** (`engines.node` in the package).

Requires **macOS with Xcode** and at least one **iOS simulator runtime**. `device connect` never installs a runtime (a download of several GB, the user's decision): when none is installed it fails and names the command to run (`xcodebuild -downloadPlatform iOS`, or Xcode > Settings > Components). A missing **simulator** is created by connect itself (see the connection model below).

The first connect on a machine builds the XCUITest runner with `xcodebuild` and caches it (`~/.ironbee/devtools/ios-runner`, override with `IOS_RUNNER_CACHE_DIR`). To pay for that build ahead of time (a setup script, a CI image):

```bash
# Build the iOS runner into its cache; --browsers none skips the Playwright browser download
npx -y @ironbee-ai/devtools prefetch --browsers none --ios-runner
```

`--ios-runner` is skipped on a machine that is not macOS; `--json` prints a summary with an `iosRunner` field (`built` | `reused` | `skipped` | `failed`).

## Port note

All IronBee DevTools CLIs default to daemon port `2020`. To run the iOS daemon alongside browser (2020), node (2021), backend (2022), android (2023), terminal (2024) and python (2025) daemons, start it on its own port and pass `--port` to every iOS CLI call:

```bash
PLATFORM=ios ironbee-ios-devtools-cli daemon start --port 2026
ironbee-ios-devtools-cli --port 2026 device list-targets
```

## Quick Start

```bash
# 1. Start daemon (if not running)
ironbee-ios-devtools-cli daemon start

# 2. List simulators (booted first; inUseBy marks one another session holds)
ironbee-ios-devtools-cli --json device list-targets

# 3. Connect. The first connect builds and starts the runner, which can outlast the
#    CLI's default 30 s --timeout: raise it for this call
ironbee-ios-devtools-cli --session-id my-app --timeout 600000 device connect --device-name "iPhone 17"

# 4. Launch the app under test (it becomes the app every other tool acts on)
ironbee-ios-devtools-cli --session-id my-app device launch-app --bundle-id com.example.app

# 5. Read the UI tree (structured, gives refs; bounds in points)
ironbee-ios-devtools-cli --session-id my-app --json a11y take-ui-snapshot --interactive-only

# 6. Tap by ref and get what changed, with fresh refs, in the same call
ironbee-ios-devtools-cli --session-id my-app --json interaction tap --ref e5 --settle
```

## Global Options

| Option | Description | Default |
|--------|-------------|---------|
| `--port <number>` | Daemon server port | `2020` |
| `--session-id <string>` | Session for simulator connection persistence | auto |
| `--json` | Output as JSON (recommended for AI) | `false` |
| `--quiet` | Suppress log messages | `false` |
| `--verbose` | Enable debug output | `false` |
| `--timeout <ms>` | How long the CLI waits for a tool's answer (`0` = no limit). Keep it above the tool wait in force (`--timeout-ms`, `--wait-ms`), a tool's default included, since a 30000 default would otherwise be cut first: when it runs out the CLI fails with "The operation was aborted due to timeout" while the daemon finishes the call | `30000` |
| `-V`, `--version` | Print the CLI version | |

**AI Agent Recommended:**

```bash
ironbee-ios-devtools-cli --json --quiet --session-id "ios-session" <command>
```

**`--timeout` and `device connect`.** The CLI aborts a tool call after `--timeout` (default 30 s). `device connect` can take longer (a first runner build, a simulator boot, a runner start on a freshly booted simulator), so pass a larger `--timeout` on that call. When the CLI gives up first, the daemon keeps connecting: `device status` reports `connected: false` until it is done, and another `device connect` in the same session meanwhile fails with "A connect is already under way in this session".

## Verification model (raw read → trigger → verify)

There is no assert tool. Trigger an action (tap, type, launch, deep link), then read raw observations and decide for yourself. Default to the UI tree (`a11y take-ui-snapshot`): it is structured, gives `ref`s, waits for the screen to settle, and is the cheap way to confirm state. **Do NOT screenshot after every action**: take a `content take-screenshot` only for what the tree cannot tell (rendering, images, layout, custom-drawn views) or once to confirm a screen; pass `--scale 0.4` when you will read the image yourself.

Spend fewer calls:

- `--settle` on any `interaction` tool waits for the screen to stop changing and returns what changed (lines added and removed, the added ones with refs), so a separate snapshot is usually not needed.
- `sync wait-for` waits for an element to be `present` / `absent` or for the screen to be `stable` in one call, instead of a snapshot loop.
- `interaction scroll --until '{"label":"…"}'` scrolls to an element and returns it with a ref in one call.
- `interaction tap --count 3` taps three times in one call.

**Coordinates are POINTS.** Snapshot bounds and `--x`/`--y` share one space (points, origin top-left). A screenshot is 2x or 3x that in pixels: divide a pixel position by the screenshot's `pointScale` before using it as a coordinate. A point outside the screen is refused.

**Alerts are not in the app's tree.** A system prompt (a permission, "Open in <app>?") belongs to iOS: when taps stop doing anything, check `alert get` and answer with `alert accept` / `alert dismiss`. To skip a permission prompt altogether, set the permission first with `settings set-permission`.

**iOS has no Back key.** Use `interaction back` (taps the navigation bar's back button, or swipes in from the left edge).

The simulator runs on the Mac's CPU: `o11y get-perf-metrics` numbers are NOT representative of a real device; compare runs with each other only.

## Tool Domains

| Domain | Description | Reference |
|--------|-------------|-----------|
| device | Connection, app lifecycle, rotation, folding (connect, disconnect, status, list-targets, launch-app, terminate-app, set-orientation, set-posture) | [device](./references/device.md) |
| content | Screenshots, recording, comparison (take-screenshot, start-recording, stop-recording, compare-screenshots, make-contact-sheet) | [content](./references/content.md) |
| a11y | UI tree, element lookup, Apple's accessibility audit (take-ui-snapshot, find-element, audit) | [a11y](./references/a11y.md) |
| interaction | Touches, gestures, text, keys, navigation (tap, double-tap, long-press, input-text, swipe, scroll, press-key, back, deep-link, drag, pinch, multi-finger-tap) | [interaction](./references/interaction.md) |
| alert | App and system alerts, permission prompts (get, accept, dismiss) | [alert](./references/alert.md) |
| o11y | Unified log, CPU and memory (log-read, log-follow, log-get-followed, log-stop-follow, get-perf-metrics), plus the IronBee-platform read tools (get-trace, get-session-traces, get-trace-logs, get-session-logs) | [o11y](./references/o11y.md) |
| settings | Simulator-wide settings (set-appearance, set-text-size, set-permission, set-location, biometric, reset-keychain) | [settings](./references/settings.md) |
| sync | Wait for an element, its absence, or a still screen (wait-for) | [sync](./references/sync.md) |
| keyboard | Software keyboard (status, dismiss) | [keyboard](./references/keyboard.md) |
| clipboard | Simulator pasteboard (read, write) | [clipboard](./references/clipboard.md) |
| app | App bundle management (install, uninstall, clear-data) | [app](./references/app.md) |
| notification | Simulated push notifications (push) | [notification](./references/notification.md) |
| figma | Compare the current screen against a Figma design (compare-screen-with-design); only with `FIGMA_ACCESS_TOKEN` | [figma](./references/figma.md) |
| execute | Batch tool calls via JavaScript (`run execute`; CLI and MCP). **Note:** only `callTool` is available inside the VM (no `page` binding — that is browser-only). | [execute](./references/execute.md) |
| scenario | Saved, reusable scenarios (`default scenario-{add,update,delete,list,search,recorded-actions,run}`) | [scenario](./references/scenario.md) |
| secrets | The run's secrets, by reference only (`secrets list`) | [secrets](./references/secrets.md) |
| jira | Jira issue tracker: intake, evidence, outcome, verification report (creds-gated shared domain; writes opt-in) | [jira](./references/jira.md) |
| linear | Linear issue tracker: intake, evidence, outcome, verification report (creds-gated shared domain; writes opt-in) | [linear](./references/linear.md) |

**Not on iOS** (an Android user looks for these): `o11y get-http-requests`, the `stub` domain, `sync wait-for-network-idle`, `settings set-network`, `settings set-animations`, `app broadcast`, and the trace-pin tools `o11y new-trace-id` / `set-trace-context` / `get-trace-context`. Where the two platforms share a tool, iOS names the app with `--bundle-id` (not `--package-name`) and selects elements with `--identifier` / `--label` / `--text` (not `--resource-id` / `--content-desc`).

**Jira / Linear** are platform-agnostic shared issue-tracker domains (like scenario/execute) — registered on every platform CLI, but **only when credentials are configured**: jira needs `JIRA_BASE_URL` plus `JIRA_EMAIL` + `JIRA_API_TOKEN` (Cloud) or `JIRA_PAT` (Server/DC); linear needs `LINEAR_API_KEY`. Without creds the `jira` / `linear` subcommand group does not exist. Write tools (add-comment, attach-file, create/update-issue, transition-issue / set-state, link-issue, report-verification) additionally require `JIRA_WRITE_ENABLED=true` / `LINEAR_WRITE_ENABLED=true` (default off ⇒ read-only intake tools only). Close the loop after a verification run: `ironbee-ios-devtools-cli jira report-verification --key PROJ-123 --result pass --report "..." --artifacts ./artifacts/evidence.png` (linear: same shape with `--state` instead of `--transition`). See [jira](./references/jira.md) / [linear](./references/linear.md).

**Full `scenario` surface on this CLI.** The iOS CLI registers the scenario CRUD subcommands (`scenario-add` / `scenario-update` / `scenario-delete` / `scenario-list` / `scenario-search` / `scenario-recorded-actions`) plus a direct `scenario-run` subcommand under the `default` group — e.g. `ironbee-ios-devtools-cli default scenario-run --name <name>` (with `--args` / `--param key=value` / `--timeout-ms`, and `--resume` / `--step-by-step` / `--refresh` for step-based scenarios). `scenario-run` is also reachable from inside `run execute` via `await callTool('scenario-run', { name: '...' })`. See the [scenario](./references/scenario.md) reference. Inside a scenario script only `callTool` is available (no `page` binding — that is browser-only).

**`default flush`** waits until this session's background work (collector events, artifact uploads, scenario step events) has been sent; call it before ending a run or handing off. `--timeout-ms` caps the wait (default `30000`, max `600000`); it answers `{ waited, durationMs, timedOut }` and is an instant no-op when idle.

## Connection model (one simulator per session)

Connect with `device connect`, then launch the app under test with `device launch-app`; that app becomes the default `--bundle-id` of every other tool. Launch modes:

| Mode | What it does | On disconnect |
|------|--------------|---------------|
| `attach` | Use a simulator that is already booted | Leaves it running |
| `managed` | Boot the simulator on connect | Shuts it down (also when the connect fails halfway) |

`--launch-mode` is inferred when omitted: `attach` for a booted target, `managed` for one that is not. Attaching to a simulator that is not booted fails.

- **Target selection:** `--udid` > `--device-name` > the single booted simulator (`IOS_DEFAULT_UDID` / `IOS_DEFAULT_DEVICE_NAME` stand in for the flags). With several booted and none named, connect fails and lists them.
- **A missing simulator is created** (`simulatorCreated: true`): with no simulator at all, the current iPhone on the newest installed runtime; with a `--device-name` that is a model no simulator has yet, that model. A `--udid` never creates one.
- **The simulator window** is opened in the background (`simulatorWindow: true`) and never closed on disconnect; `--headless` leaves it closed, in either launch mode. Where no window can be opened (no window server, CI) connect still succeeds with `simulatorWindow: false`.
- **One session per simulator.** Connect claims the simulator; a second session is refused with who holds it and what to do (another simulator, wait, or `--take-over`). `--take-over` is the **user's** call, not the agent's: pass it only when the user says the other session is gone or should lose the device. A claim whose process is gone is taken over without asking.
- **The runner outlives the session** for `IOS_RUNNER_KEEP_ALIVE_SECONDS` (default 300) on a simulator that stays booted, so the next connect reuses it (`runnerAdopted: true`). `0` stops it with the session.
- **Disconnect** ends a recording in progress (its file is deleted) and every log follower.
- **Runner errors** say what to do: "The iOS runner stopped and no longer answers" ⇒ `device disconnect`, then `device connect` (the simulator and the app stay as they are). "The connection to the iOS runner broke while this was being done" ⇒ the action **may have happened**: read the screen before repeating it.

## Refs and targeting

Every element a user could act on gets a `ref` (`e1`, `e2`, …). Targets resolve as **ref > selector > `--x`/`--y`**; pass ONE of them.

- An element **keeps its ref while it stays on screen**; a new element gets a number never used before; a ref whose element is gone names nothing ("take a new snapshot") and is never handed to another element. `--settle`, `sync wait-for` and `interaction scroll --until` refresh the refs as a snapshot does.
- Selectors: `--identifier` (accessibility identifier, exact), `--label` (accessibility label, exact), `--text` (substring of label, value or placeholder). A selector reads a fresh tree; when it matches nothing yet it waits for the element (`MOBILE_SELECTOR_WAIT_MS`, default 3000), and when the element is off screen or under a bar it scrolls it into reach first. It fails when the element never comes or the list ends.
- What a sheet, a modal, a bar or the keyboard covers gets no ref: a tap there would land on the cover.
- Folding (`device set-posture`) or rotating (`device set-orientation`) changes the layout: take a new `a11y take-ui-snapshot` after either.

## CLI Management Commands

### Daemon

```bash
ironbee-ios-devtools-cli daemon status
ironbee-ios-devtools-cli daemon start
ironbee-ios-devtools-cli daemon stop
ironbee-ios-devtools-cli daemon restart
ironbee-ios-devtools-cli daemon info
```

### Session

```bash
ironbee-ios-devtools-cli session list
ironbee-ios-devtools-cli session info <session-id>
ironbee-ios-devtools-cli session delete <session-id>
```

### Tools

```bash
ironbee-ios-devtools-cli tools list
ironbee-ios-devtools-cli tools search <query>
ironbee-ios-devtools-cli tools info <tool-name>
```

### Config

```bash
ironbee-ios-devtools-cli config
```

## iOS-specific configuration

| Env var | Type | Default | Purpose |
|---------|------|---------|---------|
| `IOS_DEFAULT_UDID` | string | (unset) | Simulator UDID `device connect` uses when none is passed. |
| `IOS_DEFAULT_DEVICE_NAME` | string | (unset) | Simulator name (e.g. `iPhone 17`) `device connect` uses when none is passed. |
| `IOS_RUNNER_CACHE_DIR` | string | `~/.ironbee/devtools/ios-runner` | Where built runners are cached. |
| `IOS_RUNNER_START_TIMEOUT_MS` | number | `180000` | How long the runner may take to answer after launch (used when `device connect --timeout-ms` is not given). |
| `IOS_RUNNER_KEEP_ALIVE_SECONDS` | number | `300` | Seconds a runner stays up after its session ended, for the next session on that simulator. `0` = stop it with the session. |
| `IOS_RECORDING_MAX_SIDE` | number | `1280` | `content stop-recording` re-encodes the video so its longer side is at most this many pixels. `0` keeps it as recorded. |
| `IOS_RECORDING_BIT_RATE` | number | `800000` | Average bit rate (bits/s) of that re-encode. |
| `IOS_AX_BRIDGE_ENABLE` | boolean | `true` | Read UI trees with the fast in-simulator accessibility reader first; the runner's reader is always the fallback. |
| `MOBILE_SELECTOR_WAIT_MS` | number | `3000` | How long a selector waits for its element before the tool fails. `0` = no wait. |
| `MOBILE_DEVICE_CLAIMS_ENABLE` | boolean | `true` | One session per simulator. `false` turns the claim (and the second-session refusal) off. |
| `IOS_LOG_BUFFER_SIZE` | number | `1000` | Per-follower ring-buffer line cap (`o11y log-follow`). |
| `IOS_LOG_REDACT_ENABLE` | boolean | `true` | Redact well-known secrets from log lines before returning them. |
| `FIGMA_ACCESS_TOKEN` | string | (unset) | Enables the `figma` domain. |

## Examples

### Trigger-and-verify a login flow

```bash
SESSION="--session-id login"

ironbee-ios-devtools-cli $SESSION --timeout 600000 device connect --device-name "iPhone 17"
ironbee-ios-devtools-cli $SESSION device launch-app --bundle-id com.example.app

# Type into the fields (each is tapped, replaced, and read back: check "verified")
ironbee-ios-devtools-cli $SESSION --json interaction input-text --identifier username --text "alice"
ironbee-ios-devtools-cli $SESSION --json interaction input-text --identifier password --text "secret"

# Tap "Sign in", then wait for the next screen instead of polling snapshots
ironbee-ios-devtools-cli $SESSION --json interaction tap --label "Sign in"
ironbee-ios-devtools-cli $SESSION --json sync wait-for --text "Welcome" --timeout-ms 15000

# One small screenshot to confirm the screen visually
ironbee-ios-devtools-cli $SESSION --json content take-screenshot --name after-login --scale 0.4
```

### Answer a permission prompt (or avoid it)

```bash
# A tap that seems to do nothing: is an alert covering the screen?
ironbee-ios-devtools-cli --json alert get
ironbee-ios-devtools-cli --json alert accept                       # chosen by wording; lists buttons when unsure
ironbee-ios-devtools-cli --json alert accept --button "Allow While Using App"

# Or put the permission in a known state before the flow (the app is relaunched if it was running)
ironbee-ios-devtools-cli --json settings set-permission --action grant --permission location
ironbee-ios-devtools-cli --json settings set-location --latitude 41.0082 --longitude 28.9784
```

### Correlate a UI action with the app's log

```bash
SESSION="--session-id logs"

# Follow the current app's unified log (Logger / os_log / NSLog; a Swift print is not in it)
ironbee-ios-devtools-cli $SESSION --json o11y log-follow

# Trigger the action
ironbee-ios-devtools-cli $SESSION --json interaction tap --label "Checkout" --settle

# Drain the buffered lines, filtered to errors (--follow-id may be left out while one follower runs)
ironbee-ios-devtools-cli $SESSION --json o11y log-get-followed --level ERROR
ironbee-ios-devtools-cli $SESSION --json o11y log-stop-follow
```

### Record a flow with the touches drawn in

```bash
ironbee-ios-devtools-cli --json content start-recording --show-touches
ironbee-ios-devtools-cli --json interaction scroll --until '{"label":"Settings"}'
ironbee-ios-devtools-cli --json interaction tap --label "Settings" --settle
# Drawing the touches re-encodes the video at the stop: give the CLI time to wait for it
ironbee-ios-devtools-cli --timeout 300000 --json content stop-recording --name settings-flow

# One picture of the frames where the screen changed (defaults to the last stopped recording)
ironbee-ios-devtools-cli --json content make-contact-sheet
```

### Dark mode, large text and the accessibility audit

```bash
ironbee-ios-devtools-cli --json settings set-appearance --appearance dark
ironbee-ios-devtools-cli --json settings set-text-size --size accessibility-large
ironbee-ios-devtools-cli --json content take-screenshot --name dark-large --scale 0.4
ironbee-ios-devtools-cli --json a11y audit --types contrast dynamicType textClipped

# Put both back when done
ironbee-ios-devtools-cli settings set-appearance --appearance light
ironbee-ios-devtools-cli settings set-text-size --size large
```

### Batch with execute

```bash
# Run multiple tool calls in one request — iOS exposes only callTool (no `page`)
ironbee-ios-devtools-cli run execute --code "await callTool('device_status', {}, true); await callTool('a11y_take-ui-snapshot', { interactiveOnly: true }, true);"
```

## Interactive Mode

```bash
ironbee-ios-devtools-cli interactive
```

| Command | Description |
|---------|-------------|
| `help` | Show commands |
| `exit`, `quit` | Exit |
| `device connect` | Connect to a simulator |
| `device status` | Connection status |
| `<domain> <tool>` | Execute tool |

## Shell Completions

```bash
eval "$(ironbee-ios-devtools-cli completion bash)"
eval "$(ironbee-ios-devtools-cli completion zsh)"
```
