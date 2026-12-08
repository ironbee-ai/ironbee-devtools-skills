---
name: mobile-testing
description: Automated mobile app testing on an Android emulator or an iOS Simulator — connect (one session per device), launch the app, read the UI/accessibility tree, drive it (tap/type/swipe/scroll-until/drag/pinch/back/deep links, with settle to get what changed), wait for an element instead of polling, answer permission prompts and system alerts, set device state (permissions, appearance, text size, location), capture screenshots/recordings and app logs (logcat / unified log), run an accessibility audit, and verify app state. On Android also capture/mock/intercept the app's HTTP(S) traffic in-process (Frida OkHttp hook — no proxy/CA) and pin a W3C trace id. Use for testing Android or iOS apps, mobile UI flows, login/checkout on a phone. Emulators and simulators only (no physical devices); iOS needs macOS with Xcode. For web pages use browser-testing; for server APIs use backend-testing.
allowed-tools: Bash(ironbee-android-devtools-cli:*), Bash(ironbee-ios-devtools-cli:*)
---

# Mobile Testing Skill

Automated mobile app testing using the [Android DevTools CLI](../ironbee-android-devtools-cli/SKILL.md) (an AVD over `adb`, with an on-device helper for fast UI reads and input) and the [iOS DevTools CLI](../ironbee-ios-devtools-cli/SKILL.md) (an iOS Simulator over `simctl` and an XCUITest runner). Both follow the same model: connect, act on the UI, read the UI tree, capture screenshots/recordings/logs, and verify.

## When to Use

This skill activates when:
- User asks to test an Android or iOS app or a mobile UI flow
- User wants to automate taps/swipes/typing on an emulator or simulator
- User needs to verify app behavior (navigation, forms, login/checkout, permissions, dark mode, large text)
- User wants to capture app logs (logcat / the unified log) or app performance during a flow
- User wants to inspect, mock, or intercept an Android app's HTTP(S) requests, or correlate them to a backend by trace id
- User mentions an AVD, emulator, simulator, Xcode, deep link, `adb` or `simctl`

Emulators and simulators only — no physical devices. For web pages use [browser-testing](../browser-testing/SKILL.md); for server APIs use [backend-testing](../backend-testing/SKILL.md).

## Verification model

There is no assert tool. Trigger an action, then read raw observations and judge for yourself. Default to the UI tree (`a11y take-ui-snapshot`): it is structured, gives `ref`s that stay with their element while it is on screen, and is the cheap way to confirm state. Use `--settle` on an interaction to get what changed (lines that appeared, with refs, and lines that disappeared) without a separate snapshot, and `sync wait-for` to wait for an element (or its absence) instead of a snapshot loop. Screenshot only for visual-only state, and read it back scaled (`--scale 0.4`).

## Platform differences at a glance

| | Android (`ironbee-android-devtools-cli`) | iOS (`ironbee-ios-devtools-cli`) |
|---|---|---|
| Target | `device connect --serial` (attach) or `--launch-mode managed --avd-name` | `device connect --device-name` / `--udid` (attaches, boots, or creates the simulator) |
| App id | `--package-name` | `--bundle-id` |
| Selectors | `--ref`, `--resource-id`, `--text`, `--content-desc` | `--ref`, `--identifier`, `--label`, `--text` |
| Coordinates | pixels | points (a screenshot's `pointScale` converts) |
| Go back | `interaction back` (or `press-key --key BACK`) | `interaction back` |
| App log | logcat (`o11y log-*`, `--package-name`) | unified log (`o11y log-*`, `--bundle-id`; Swift `print` is not in it) |
| Network | `o11y get-http-requests`, `stub`, trace-id pin, `sync wait-for-network-idle` | none: no capture, no stubs, no trace-id pin |
| Device-only tools | `settings set-network` / `set-animations`, `app broadcast` | `device set-posture`, `notification push`, `settings reset-keychain` |

One session per device on both: a second IronBee session is refused (`device list-targets` shows `inUseBy`); `device connect --take-over` is only for when the user says the other session is gone. An Android `managed` connect boots the AVD and the first iOS connect builds and starts the XCUITest runner: both can outlast the CLI's default 30 s `--timeout`, so pass a larger global `--timeout` on `device connect` (above the tool's own `--timeout-ms`).

## Capabilities

### Connect & app lifecycle
```bash
# Android
ironbee-android-devtools-cli --json device list-targets
ironbee-android-devtools-cli device connect --serial emulator-5554
ironbee-android-devtools-cli --timeout 180000 device connect --launch-mode managed --avd-name Pixel_7_API_34 --timeout-ms 170000
ironbee-android-devtools-cli device launch-app --package-name com.example.app
ironbee-android-devtools-cli device terminate-app            # the app this session launched
ironbee-android-devtools-cli device disconnect

# iOS
ironbee-ios-devtools-cli --json device list-targets
ironbee-ios-devtools-cli --timeout 600000 device connect --device-name "iPhone 17"
ironbee-ios-devtools-cli device launch-app --bundle-id com.example.app
ironbee-ios-devtools-cli device terminate-app
ironbee-ios-devtools-cli device disconnect
```

### Read the UI
```bash
ironbee-android-devtools-cli --json a11y take-ui-snapshot
ironbee-android-devtools-cli --json a11y find-element --text "Sign in"
ironbee-ios-devtools-cli --json a11y take-ui-snapshot
ironbee-ios-devtools-cli --json a11y find-element --label "Sign in"
```

### Interact (prefer ref/selector over coordinates)
```bash
# Android
ironbee-android-devtools-cli interaction tap --ref e5
ironbee-android-devtools-cli --json interaction tap --text "Sign in" --settle
ironbee-android-devtools-cli --json interaction tap --content-desc "Increase quantity" --count 3 --settle
ironbee-android-devtools-cli --json interaction input-text --resource-id "com.example.app:id/email" --text "a@b.com"
ironbee-android-devtools-cli --json interaction scroll --until '{"text":"Terms of service"}'
ironbee-android-devtools-cli interaction back
ironbee-android-devtools-cli interaction deep-link --uri "myapp://product/42"

# iOS
ironbee-ios-devtools-cli --json interaction tap --label "Sign in" --settle
ironbee-ios-devtools-cli --json interaction input-text --identifier email --text "a@b.com"
ironbee-ios-devtools-cli --json interaction scroll --until '{"label":"Settings"}'
ironbee-ios-devtools-cli interaction back
ironbee-ios-devtools-cli interaction deep-link --uri "myapp://product/42"
```

`input-text` replaces the field's text by default and reads it back (`verified`); `--append` inserts at the cursor instead. On iOS that holds only when the field is given as `--ref` / `--identifier` / `--label`: with no target, or with `--x` / `--y`, the text is added to what the field holds and not read back. Gestures: `interaction drag`, `pinch`, `multi-finger-tap` on both platforms.

### Synchronize
```bash
ironbee-android-devtools-cli --json sync wait-for --text "Welcome back" --timeout-ms 15000
ironbee-android-devtools-cli --json sync wait-for --state absent --resource-id "com.example.app:id/progress"
ironbee-android-devtools-cli sync wait-for-network-idle        # Android only
ironbee-ios-devtools-cli --json sync wait-for --text "Welcome" --timeout-ms 15000
```

### Alerts, permissions and device state
```bash
# A tap that seems to do nothing: is a permission prompt or system dialog covering the app?
ironbee-android-devtools-cli --json alert get
ironbee-android-devtools-cli --json alert accept
ironbee-ios-devtools-cli --json alert get
ironbee-ios-devtools-cli --json alert accept --button "Allow While Using App"

# Or put the permission in a known state before the flow
ironbee-android-devtools-cli --json settings set-permission --action grant --permission location --package-name com.example.app
ironbee-ios-devtools-cli --json settings set-permission --action grant --permission location

# Appearance and text size (put them back when done)
ironbee-ios-devtools-cli --json settings set-appearance --appearance dark
ironbee-ios-devtools-cli --json settings set-text-size --size accessibility-large
```

### Capture & observe
```bash
ironbee-android-devtools-cli --json content take-screenshot --name after-login --scale 0.4
ironbee-android-devtools-cli content start-recording --show-touches
ironbee-android-devtools-cli --json content stop-recording --name checkout-flow
ironbee-android-devtools-cli --json o11y log-read --package-name com.example.app --tail 200 --level ERROR
ironbee-android-devtools-cli --json o11y get-perf-metrics
ironbee-android-devtools-cli --json a11y audit

ironbee-ios-devtools-cli --json content take-screenshot --name after-login --scale 0.4
ironbee-ios-devtools-cli --json content start-recording --show-touches
ironbee-ios-devtools-cli --timeout 300000 --json content stop-recording --name settings-flow   # the re-encode can outlast 30 s
ironbee-ios-devtools-cli --json content make-contact-sheet
ironbee-ios-devtools-cli --json a11y audit --types contrast dynamicType textClipped
```

### Capture / mock app HTTP traffic (Android only; Frida OkHttp hook; rootable emulator)
Network capture is **forward-looking** — start it, trigger traffic, then read. The first `get-http-requests` call starts capture; OkHttp-based stacks only (React Native/Expo, Retrofit, `HttpURLConnection`); native/Flutter/Cronet are not covered.
```bash
ironbee-android-devtools-cli --json o11y new-trace-id                 # pin a trace id for backend correlation
ironbee-android-devtools-cli --json o11y get-http-requests            # first call starts capture
ironbee-android-devtools-cli --json o11y get-http-requests --url-pattern "*/api/*" --include-headers --include-bodies
ironbee-android-devtools-cli --json stub mock-http-response --url-glob "https://api.example.com/me" --status 200 --body '{"name":"Alice"}'
ironbee-android-devtools-cli --json stub intercept-http-request --url-glob "https://api.example.com/*" --set-headers '{"X-Test":"1"}'
ironbee-android-devtools-cli --json stub list
ironbee-android-devtools-cli stub clear
```

## Basic Testing Workflow

1. **Connect**: `device list-targets`, then `device connect` (a free device; never `--take-over` on your own).
2. **Launch**: `device launch-app --package-name` (Android) / `--bundle-id` (iOS). Later calls default to this app.
3. **Snapshot**: `a11y take-ui-snapshot` to get refs (e1, e2) for stable targeting.
4. **Interact**: tap / input-text / scroll using `--ref` or a selector, with `--settle` to see what changed.
5. **Sync**: `sync wait-for` for the element the action should produce (Android: also `sync wait-for-network-idle` after data fetches).
6. **Verify**: re-read the UI tree (or one scaled screenshot for visual-only state); check the app log for errors.
7. **Document**: report results.

## End-to-End: login flow with log correlation (Android)

```bash
SESSION="--session-id login"

ironbee-android-devtools-cli $SESSION device connect --serial emulator-5554
ironbee-android-devtools-cli $SESSION device launch-app --package-name com.example.app

# Stream logcat from now on (--follow-id may be left out while one follower runs)
ironbee-android-devtools-cli $SESSION --json o11y log-follow --package-name com.example.app

# Find fields, type, submit
ironbee-android-devtools-cli $SESSION --json a11y take-ui-snapshot
ironbee-android-devtools-cli $SESSION --json interaction input-text --resource-id "com.example.app:id/username" --text "alice"
ironbee-android-devtools-cli $SESSION --json interaction input-text --resource-id "com.example.app:id/password" --text "secret"
ironbee-android-devtools-cli $SESSION --json interaction tap --text "Sign in"

# Wait for the next screen, then check for errors in the buffered logs
ironbee-android-devtools-cli $SESSION --json sync wait-for --text "Welcome back" --timeout-ms 15000
ironbee-android-devtools-cli $SESSION --json o11y log-get-followed --level ERROR

# Cleanup
ironbee-android-devtools-cli $SESSION o11y log-stop-follow
ironbee-android-devtools-cli session delete login
```

## End-to-End: login flow (iOS)

```bash
SESSION="--session-id ios-login"

ironbee-ios-devtools-cli $SESSION --timeout 600000 device connect --device-name "iPhone 17"
ironbee-ios-devtools-cli $SESSION device launch-app --bundle-id com.example.app
ironbee-ios-devtools-cli $SESSION --json o11y log-follow

ironbee-ios-devtools-cli $SESSION --json interaction input-text --identifier username --text "alice"
ironbee-ios-devtools-cli $SESSION --json interaction input-text --identifier password --text "secret"
ironbee-ios-devtools-cli $SESSION --json interaction tap --label "Sign in"
ironbee-ios-devtools-cli $SESSION --json sync wait-for --text "Welcome" --timeout-ms 15000

ironbee-ios-devtools-cli $SESSION --json o11y log-get-followed --level ERROR
ironbee-ios-devtools-cli $SESSION o11y log-stop-follow
ironbee-ios-devtools-cli $SESSION --json content take-screenshot --name after-login --scale 0.4
```

## End-to-End: deep link into a screen and verify (Android)

```bash
SESSION="--session-id deeplink"

ironbee-android-devtools-cli $SESSION device connect --serial emulator-5554
ironbee-android-devtools-cli $SESSION --json interaction deep-link --uri "myapp://product/42" --package-name com.example.app --settle
ironbee-android-devtools-cli $SESSION --json sync wait-for --text "Add to cart"
```

## Best Practices

1. **Use sessions** (`--session-id`) for multi-step flows — the device connection is pinned to the session, and one session holds a device at a time.
2. **Prefer the UI tree over screenshots** — it is structured, cheaper, and gives refs. Read screenshots back scaled.
3. **Target by ref or selector**, not coordinates — they break across screen sizes and layout changes (and iOS coordinates are points, not pixels).
4. **Use `--settle` and `sync wait-for`** instead of snapshot loops and sleeps.
5. **Check for alerts** (`alert get`) when an action seems to have no effect: a permission prompt blocks the app.
6. **Terminate the app** (`device terminate-app`) to reset state between trigger-and-verify cycles; `app clear-data` resets it fully.
7. **Treat emulator/simulator perf as comparative only** — `o11y get-perf-metrics` numbers are not real-device representative.
8. **Disconnect** when done: on Android `managed` mode shuts the AVD down and `attach` leaves it running, and the settings the session changed are put back. iOS puts no setting back: reset appearance (`light`), text size (`large`) and the simulated location (`settings set-location --clear`) yourself.
9. **Batch long flows** with `run execute --code "..."` and `callTool()` to cut round-trips (only `callTool` is available — no `page`).
10. **Credentials:** no mobile tool accepts a `{{secret:…}}` reference (no mobile tool is a secret sink), so text typed into a field is sent as given; `secrets list` still shows what the run carries.
