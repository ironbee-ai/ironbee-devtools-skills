# IronBee DevTools Skills

Skills for [IronBee DevTools](https://github.com/ironbee-ai/ironbee-devtools) — AI agent skills for browser automation, Node.js debugging, Python debugging (debugpy/DAP), backend service verification (HTTP/gRPC/GraphQL/WS + log capture + database), Android emulator and iOS Simulator testing, and driving interactive terminal programs (CLIs/REPLs/TUIs over a PTY).

## Installation

Install IronBee DevTools as a skill for AI coding agents (Claude Code, Cursor, Windsurf, etc.) using the [skills.sh](https://skills.sh) ecosystem:

```bash
npx skills add ironbee-ai/ironbee-devtools-skills
```

Then install the CLI binary itself (requires **Node.js >= 22.16.0**):

```bash
npm install -g @ironbee-ai/devtools
```

## Available Skills

### CLI Skills

| Skill | Description |
|-------|-------------|
| [ironbee-browser-devtools-cli](skills/ironbee-browser-devtools-cli/SKILL.md) | Browser platform CLI (Playwright-based; navigation, content, interaction, a11y, o11y, debug, stub, sync, react, figma, scenario, execute, jira, linear) |
| [ironbee-node-devtools-cli](skills/ironbee-node-devtools-cli/SKILL.md) | Node.js platform CLI (Inspector-protocol debugging: tracepoints, logpoints, exceptionpoints, watches; outbound HTTP capture + trace injection) |
| [ironbee-python-devtools-cli](skills/ironbee-python-devtools-cli/SKILL.md) | Python platform CLI (debugpy/DAP debugging: tracepoints, logpoints, exceptionpoints, watches, thread dump; outbound HTTP capture + trace injection) |
| [ironbee-backend-devtools-cli](skills/ironbee-backend-devtools-cli/SKILL.md) | Backend platform CLI (HTTP/gRPC/GraphQL/WS request, OpenAPI operation lookup, gRPC describe/reflection, log capture, Postgres/MySQL/SQLite verification) |
| [ironbee-android-devtools-cli](skills/ironbee-android-devtools-cli/SKILL.md) | Android emulator CLI (adb + on-device helper; device, content, a11y UI tree + audit, interaction with settle, alert, settings, app, clipboard, keyboard, o11y logcat + in-process HTTP capture + trace context, stub mocking, sync, figma) |
| [ironbee-ios-devtools-cli](skills/ironbee-ios-devtools-cli/SKILL.md) | iOS Simulator CLI (macOS + Xcode; simctl + XCUITest runner; device, content, a11y UI tree + audit, interaction with settle, alert, settings, app, clipboard, keyboard, notification push, unified log, sync, figma) |
| [ironbee-terminal-devtools-cli](skills/ironbee-terminal-devtools-cli/SKILL.md) | Terminal platform CLI (PTY-driven interactive CLIs/REPLs/TUIs: pty lifecycle, send keys/text, capture stream/screen, wait-for sync) |

All seven CLI skills also document the shared `scenario` (step-based flows with pause/resume and cached `llm-action` steps, plus `default flush`) / `execute` domains, the shared `secrets` domain (`secrets list` and `{{secret:NAME.FIELD}}` references — credentials the agent uses without seeing), the shared `o11y` read tools (`get-trace`, `get-session-traces`, `get-trace-logs`, `get-session-logs` — available even on terminal and ios), and the **creds-gated `jira` / `linear` issue-tracker domains** (fetch/search issues, download attachments, attach evidence, comment, transition/set state, report verification) — each platform's `references/` folder carries its own copy.

**ironbee-browser-devtools-cli Domain References:**
- [navigation](skills/ironbee-browser-devtools-cli/references/navigation.md) - Page navigation (go-to, go-back-or-forward, reload; tabs with `BROWSER_FOLLOW_NEW_TABS`)
- [content](skills/ironbee-browser-devtools-cli/references/content.md) - Content extraction (screenshot, PDF, HTML, text)
- [interaction](skills/ironbee-browser-devtools-cli/references/interaction.md) - User interactions (click, fill, hover, scroll; held dialogs with `BROWSER_DIALOG_MODE=hold`)
- [a11y](skills/ironbee-browser-devtools-cli/references/a11y.md) - Accessibility snapshots (ARIA, AX tree)
- [o11y](skills/ironbee-browser-devtools-cli/references/o11y.md) - Observability (Web Vitals, console, HTTP, in-page OpenTelemetry, trace pin + reading traces and logs back from the IronBee platform)
- [debug](skills/ironbee-browser-devtools-cli/references/debug.md) - Non-blocking debugging (tracepoints, logpoints, exceptions)
- [stub](skills/ironbee-browser-devtools-cli/references/stub.md) - HTTP mocking (intercept, mock, clear)
- [sync](skills/ironbee-browser-devtools-cli/references/sync.md) - Synchronization (wait for network idle)
- [react](skills/ironbee-browser-devtools-cli/references/react.md) - React DevTools integration
- [figma](skills/ironbee-browser-devtools-cli/references/figma.md) - Figma design comparison
- [scenario](skills/ironbee-browser-devtools-cli/references/scenario.md) - Reusable step-based flows (add, update, delete, list, search, recorded-actions, run)
- [execute](skills/ironbee-browser-devtools-cli/references/execute.md) - Batch JavaScript execution (run execute; CLI and MCP)
- [secrets](skills/ironbee-browser-devtools-cli/references/secrets.md) - The run's secrets: `secrets list` and `{{secret:…}}` references for `interaction fill` (shared across all seven CLIs)
- [jira](skills/ironbee-browser-devtools-cli/references/jira.md) - Jira issue tracker: intake, evidence, outcome, verification report (creds-gated; shared across all seven CLIs)
- [linear](skills/ironbee-browser-devtools-cli/references/linear.md) - Linear issue tracker: intake, evidence, outcome, verification report (creds-gated; shared across all seven CLIs)

**ironbee-node-devtools-cli References:**
- [debug](skills/ironbee-node-devtools-cli/references/debug.md) - Connection, tracepoints, logpoints, exceptionpoints, snapshots
- [o11y](skills/ironbee-node-devtools-cli/references/o11y.md) - Outbound HTTP capture (egress) + W3C trace context injection + trace and log read-back

**ironbee-python-devtools-cli References:**
- [debug](skills/ironbee-python-devtools-cli/references/debug.md) - Connection (debugpy; per-call connect timeout), tracepoints, logpoints, exceptionpoints, snapshots, thread dump
- [o11y](skills/ironbee-python-devtools-cli/references/o11y.md) - Outbound HTTP capture (egress) + W3C trace context injection + trace and log read-back

**ironbee-backend-devtools-cli References:**
- [request](skills/ironbee-backend-devtools-cli/references/request.md) - HTTP / gRPC / GraphQL / WebSocket + cookies + default headers/metadata + curl/HAR replay
- [log](skills/ironbee-backend-devtools-cli/references/log.md) - File / Docker / Kubernetes log capture (read, follow, multi-source, filter, coalesce)
- [db](skills/ironbee-backend-devtools-cli/references/db.md) - Postgres / MySQL / SQLite verification (query, snapshot/diff, watch-changes, transactions, seed, run-script)
- [o11y](skills/ironbee-backend-devtools-cli/references/o11y.md) - Session-pinned W3C trace context + trace and log read-back (get-trace, get-session-traces, get-trace-logs, get-session-logs)

**ironbee-android-devtools-cli References:**
- [device](skills/ironbee-android-devtools-cli/references/device.md) - Emulator connection and lifecycle, one session per emulator (connect, list-targets, launch-app, terminate-app, set-orientation)
- [content](skills/ironbee-android-devtools-cli/references/content.md) - Screenshot, screen recording, screenshot diff, recording contact sheet
- [a11y](skills/ironbee-android-devtools-cli/references/a11y.md) - UI/accessibility tree and audit (take-ui-snapshot, find-element, audit)
- [interaction](skills/ironbee-android-devtools-cli/references/interaction.md) - Tap, swipe, scroll (until), type, keys, back, deep links, drag, pinch, multi-finger tap; settle
- [o11y](skills/ironbee-android-devtools-cli/references/o11y.md) - Logcat capture, in-process HTTP(S) capture, app performance, W3C trace context + trace and log read-back
- [stub](skills/ironbee-android-devtools-cli/references/stub.md) - Proxy-free HTTP mocking / request interception (Frida OkHttp hook)
- [sync](skills/ironbee-android-devtools-cli/references/sync.md) - Wait for a UI element or a still screen, or for emulator network idle
- [figma](skills/ironbee-android-devtools-cli/references/figma.md) - Figma design comparison (screen vs node)
- [alert](skills/ironbee-android-devtools-cli/references/alert.md) - Permission prompts and system dialogs (get, accept, dismiss)
- [settings](skills/ironbee-android-devtools-cli/references/settings.md) - Permissions, appearance, text size, location, animations, fingerprint, network
- [app](skills/ironbee-android-devtools-cli/references/app.md) - Install, uninstall, clear data, broadcast intents
- [clipboard](skills/ironbee-android-devtools-cli/references/clipboard.md) - Read and write the device clipboard
- [keyboard](skills/ironbee-android-devtools-cli/references/keyboard.md) - Soft keyboard status and dismiss

**ironbee-ios-devtools-cli References:**
- [device](skills/ironbee-ios-devtools-cli/references/device.md) - Simulator connection and lifecycle, one session per simulator (connect, list-targets, launch-app, terminate-app, set-orientation, set-posture)
- [content](skills/ironbee-ios-devtools-cli/references/content.md) - Screenshot, screen recording, screenshot diff, recording contact sheet
- [a11y](skills/ironbee-ios-devtools-cli/references/a11y.md) - UI/accessibility tree and Apple's accessibility audit (take-ui-snapshot, find-element, audit)
- [interaction](skills/ironbee-ios-devtools-cli/references/interaction.md) - Tap, type, swipe, scroll (until), keys, back, deep links, drag, pinch, multi-finger tap; settle
- [alert](skills/ironbee-ios-devtools-cli/references/alert.md) - App and system alerts, permission prompts (get, accept, dismiss)
- [o11y](skills/ironbee-ios-devtools-cli/references/o11y.md) - Unified log, CPU and memory, trace and log read-back (no network capture, no trace-id pin)
- [settings](skills/ironbee-ios-devtools-cli/references/settings.md) - Appearance, text size, permissions, location, Face ID / Touch ID, keychain reset
- [sync](skills/ironbee-ios-devtools-cli/references/sync.md) - Wait for an element, its absence, or a still screen
- [keyboard](skills/ironbee-ios-devtools-cli/references/keyboard.md) - Software keyboard status and dismiss
- [clipboard](skills/ironbee-ios-devtools-cli/references/clipboard.md) - Read and write the simulator pasteboard
- [app](skills/ironbee-ios-devtools-cli/references/app.md) - Install, uninstall, clear data
- [notification](skills/ironbee-ios-devtools-cli/references/notification.md) - Simulated push notifications
- [figma](skills/ironbee-ios-devtools-cli/references/figma.md) - Figma design comparison (screen vs node; needs `FIGMA_ACCESS_TOKEN`)

**ironbee-terminal-devtools-cli References:**
- [pty](skills/ironbee-terminal-devtools-cli/references/pty.md) - Pane lifecycle (start, stop, run, signal, resize, list)
- [interaction](skills/ironbee-terminal-devtools-cli/references/interaction.md) - Send keystrokes / literal text (send-keys, send-text)
- [content](skills/ironbee-terminal-devtools-cli/references/content.md) - Read output: raw stream or rendered screen (capture, get-cursor)
- [sync](skills/ironbee-terminal-devtools-cli/references/sync.md) - Block until output matches or goes idle (wait-for, wait-for-idle)
- [o11y](skills/ironbee-terminal-devtools-cli/references/o11y.md) - Read traces and logs back from the IronBee platform (get-trace, get-session-traces, get-trace-logs, get-session-logs; no trace-pin tools here)

### Task-Specific Skills

| Skill | Description |
|-------|-------------|
| [browser-testing](skills/browser-testing/SKILL.md) | Browser automation, interaction, and form testing |
| [backend-testing](skills/backend-testing/SKILL.md) | Backend API testing (HTTP/gRPC/GraphQL/WS) with correlated log + db verification |
| [debugging](skills/debugging/SKILL.md) | Console, network, tracepoints, logpoints, and exception monitoring (browser, Node.js, Python) |
| [visual-testing](skills/visual-testing/SKILL.md) | Screenshots, responsive testing, and Figma comparison |
| [performance-audit](skills/performance-audit/SKILL.md) | Web Vitals and performance analysis |
| [accessibility-audit](skills/accessibility-audit/SKILL.md) | WCAG compliance and ARIA validation |
| [api-testing](skills/api-testing/SKILL.md) | Browser-side API mocking and request interception (see `backend-testing` for server-side API testing) |
| [react-debugging](skills/react-debugging/SKILL.md) | React component inspection |
| [observability](skills/observability/SKILL.md) | Distributed tracing, monitoring, and backend egress capture (Node.js/Python) |
| [mobile-testing](skills/mobile-testing/SKILL.md) | Android emulator and iOS Simulator app testing (connect, drive UI, read UI tree, alerts and settings, capture logs; on Android also HTTP traffic capture and mock/intercept; verify) |
| [terminal-testing](skills/terminal-testing/SKILL.md) | Drive interactive terminal programs over a PTY (shells, REPLs, TUIs): spawn, send keys/text, wait-for output, capture stream/screen, verify |

## Quick Start

```bash
# Install globally
npm install -g @ironbee-ai/devtools

# Browser automation
ironbee-browser-devtools-cli navigation go-to --url "https://example.com"
ironbee-browser-devtools-cli content take-screenshot --name "homepage"
ironbee-browser-devtools-cli content get-as-text

# Node.js backend debugging (requires PLATFORM=node daemon; use --port 2021 if browser daemon is on 2020)
PLATFORM=node ironbee-node-devtools-cli daemon start --port 2021
ironbee-node-devtools-cli --port 2021 debug connect --pid 12345
ironbee-node-devtools-cli --port 2021 debug put-tracepoint --url-pattern "server.js" --line-number 42

# Python debugging (requires PLATFORM=python daemon and debugpy in the target; use --port 2025 if other daemons are running)
PLATFORM=python ironbee-python-devtools-cli daemon start --port 2025
ironbee-python-devtools-cli --port 2025 debug connect --host 127.0.0.1 --debugpy-port 5678
ironbee-python-devtools-cli --port 2025 debug put-tracepoint --file "app.py" --line 42

# Backend service verification (use --port 2022 if other daemons are running)
PLATFORM=backend ironbee-backend-devtools-cli daemon start --port 2022
ironbee-backend-devtools-cli --port 2022 --json request http --method GET --url "https://api.example.com/health"
ironbee-backend-devtools-cli --port 2022 db connect --name main --type postgres --connection-string-env DATABASE_URL

# Android emulator testing (use --port 2023 if other daemons are running)
PLATFORM=android ironbee-android-devtools-cli daemon start --port 2023
ironbee-android-devtools-cli --port 2023 --json device list-targets
ironbee-android-devtools-cli --port 2023 device connect --serial emulator-5554
ironbee-android-devtools-cli --port 2023 --json a11y take-ui-snapshot

# iOS Simulator testing (macOS + Xcode; use --port 2026 if other daemons are running)
PLATFORM=ios ironbee-ios-devtools-cli daemon start --port 2026
ironbee-ios-devtools-cli --port 2026 --json device list-targets
ironbee-ios-devtools-cli --port 2026 --timeout 600000 device connect --device-name "iPhone 17"
ironbee-ios-devtools-cli --port 2026 --json a11y take-ui-snapshot

# Terminal (interactive CLIs/REPLs/TUIs over a PTY; use --port 2024 if other daemons are running)
PLATFORM=terminal ironbee-terminal-devtools-cli daemon start --port 2024
ironbee-terminal-devtools-cli --port 2024 --json pty run --command "npm test"
```

`ironbee-browser-devtools-cli` and `ironbee-devtools-cli` are aliases — same binary, browser platform.

## License

[MIT](./LICENSE)

The skill content (Markdown documentation) is MIT-licensed. Note that the upstream [IronBee DevTools](https://github.com/ironbee-ai/ironbee-devtools) project itself is distributed under Elastic License 2.0 (ELv2) — this repository's MIT license covers only the agent-facing documentation here, not the CLI binaries it documents.
