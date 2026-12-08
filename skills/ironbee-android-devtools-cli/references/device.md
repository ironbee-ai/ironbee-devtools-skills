# Device Domain

Connection and lifecycle for a single Android emulator target per session. Connect first; every other domain needs a connected target.

**One session per emulator.** `device connect` claims the emulator for this session and `device disconnect` (or session close) gives it back. A second IronBee session that connects to a claimed emulator is refused before anything on the device is touched; the error names the holder (`process <pid>, since <time>, working in <dir>`) and the ways out: connect to another emulator (`device list-targets` marks held ones with `inUseBy`), wait for that session to end, or pass `--take-over`. A claim whose process is gone is taken over without asking. `MOBILE_DEVICE_CLAIMS_ENABLE=false` turns claims off.

## device connect

Connect this session to a single Android emulator. Attach to an already-running emulator, or boot+manage one from an AVD. Target selection: explicit serial > the single running emulator > booting `avdName`. When multiple emulators run and no serial/avd is given, fails and lists targets.

On connect the device is woken when its screen is off (`wokeUp: true`) and its screen is kept on for the session (`ANDROID_KEEP_AWAKE_ENABLE`, default on; put back at disconnect), and the IronBee on-device helper is started (`ANDROID_HELPER_ENABLE`, default on), which the UI-reading and input tools use.

```bash
# Attach to a running emulator by serial
ironbee-android-devtools-cli device connect --serial emulator-5554

# Boot and manage an AVD (shut down on disconnect), headless.
# A boot can outlast the CLI's global --timeout (default 30000 ms), so raise it
ironbee-android-devtools-cli --timeout 180000 device connect --launch-mode managed --avd-name Pixel_7_API_34 --headless --timeout-ms 170000

# The user said the other session holding this emulator is gone
ironbee-android-devtools-cli device connect --serial emulator-5554 --take-over
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--launch-mode` | enum | No | `attach` (inferred) | `attach` (use a running emulator) or `managed` (boot+manage one). |
| `--headless` | boolean | No | — | Managed mode only: boot with no visible window (`-no-window`). Switch only. |
| `--serial` | string | No | — | adb serial of a running emulator, e.g. `emulator-5554`. |
| `--avd-name` | string | No | — | AVD name to boot in managed mode. |
| `--timeout-ms` | number | No | — | Connect timeout (includes boot wait) in milliseconds. |
| `--take-over` | boolean | No | — | Connect although another live session holds this emulator. Only when the user says that session is gone or should lose it: two sessions would drive one screen. Switch only. |

Output: `connected`, `serial`, `launchMode`, `state` (adb device state), `owned` (this session booted the emulator and will shut it down), `tookOverFrom` (set when a live session's claim was taken over: says whose), `wokeUp` (the screen was off and was turned on).

## device disconnect

Disconnect this session from its target. In `managed` mode the emulator this session booted is shut down; in `attach` mode it is left running. Device settings this session changed (see [settings](./settings.md)) and the kept-awake screen are put back, and the emulator's claim is released.

```bash
ironbee-android-devtools-cli device disconnect
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| (none) | — | — | — | No arguments. |

Output: `disconnected` (true when a connection was torn down).

## device status

Return the current connection status: whether a target is connected, its adb serial, the launch mode, the live adb device state, and whether this session owns (booted) the emulator.

```bash
ironbee-android-devtools-cli --json device status
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| (none) | — | — | — | No arguments. |

## device list-targets

List connectable targets: running emulators (`adb devices`) merged with defined-but-not-running AVDs. Use the reported serial (attach) or avdName (managed boot) with `device connect`. A target another IronBee session is driving carries `inUseBy` (who holds it) — connect to another one.

```bash
ironbee-android-devtools-cli --json device list-targets
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| (none) | — | — | — | No arguments. |

Output: `targets[]` (`serial`, `avdName`, `state`, `defined`, `running`, `inUseBy`), `count`.

## device launch-app

Launch an app's main (LAUNCHER) activity by package name — no need to know the activity name. The launch waits until the activity is drawn (`am start -W`) and reports how long it took. The launched package becomes the **session app**, the default for tools that take an optional `--package-name`.

```bash
ironbee-android-devtools-cli --json device launch-app --package-name com.example.app

# Relaunch the session app
ironbee-android-devtools-cli device launch-app
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--package-name` | string | No | the app this session launched last, else the app in front | App package, e.g. `com.example.app`. |

Output: `launched`, `packageName`, `activity` (the launcher activity started), `launchTimeMs` (time to first draw), `warning`. A `warning` means the app was started but had not drawn its first screen after 10 s (a slow development build and an app stuck on its splash screen look the same), or that the launch could not be timed: wait for an element of the first screen with `sync wait-for` before going on, and treat the launch as failed only if it never appears.

## device terminate-app

Force-stop an app by package name (`am force-stop`). Useful to reset app state between trigger-and-verify cycles.

```bash
ironbee-android-devtools-cli device terminate-app --package-name com.example.app
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--package-name` | string | No | the session app, else the app in front | App package, e.g. `com.example.app`. Without it and with no session app, the app in front is stopped — never the launcher, the system UI or a permission prompt (that is an error asking for `--package-name`). |

Output: `terminated`, `packageName`.

## device set-orientation

Set screen orientation by disabling auto-rotate and pinning `user_rotation`. Apps that lock their own orientation may ignore this.

```bash
ironbee-android-devtools-cli device set-orientation --orientation landscape
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--orientation` | enum | Yes | — | One of `portrait`, `landscape`, `reverse-portrait`, `reverse-landscape`. |
