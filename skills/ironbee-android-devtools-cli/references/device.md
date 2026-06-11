# Device Domain

Connection and lifecycle for a single Android emulator target per session. Connect first; every other domain needs a connected target.

## device connect

Connect this session to a single Android emulator. Attach to an already-running emulator, or boot+manage one from an AVD. Target selection: explicit serial > the single running emulator > booting `avdName`. When multiple emulators run and no serial/avd is given, fails and lists targets.

```bash
# Attach to a running emulator by serial
ironbee-android-devtools-cli device connect --serial emulator-5554

# Boot and manage an AVD (shut down on disconnect), headless
ironbee-android-devtools-cli device connect --launch-mode managed --avd-name Pixel_7_API_34 --headless
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--launch-mode` | enum | No | `attach` (inferred) | `attach` (use a running emulator) or `managed` (boot+manage one). |
| `--headless` | boolean | No | — | Managed mode only: boot with no visible window (`-no-window`). |
| `--serial` | string | No | — | adb serial of a running emulator, e.g. `emulator-5554`. |
| `--avd-name` | string | No | — | AVD name to boot in managed mode. |
| `--timeout-ms` | number | No | — | Connect timeout (includes boot wait) in milliseconds. |

## device disconnect

Disconnect this session from its target. In `managed` mode the emulator this session booted is shut down; in `attach` mode it is left running.

```bash
ironbee-android-devtools-cli device disconnect
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| (none) | — | — | — | No arguments. |

## device status

Return the current connection status: whether a target is connected, its adb serial, the launch mode, the live adb device state, and whether this session owns (booted) the emulator.

```bash
ironbee-android-devtools-cli --json device status
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| (none) | — | — | — | No arguments. |

## device list-targets

List connectable targets: running emulators (`adb devices`) merged with defined-but-not-running AVDs. Use the reported serial (attach) or avdName (managed boot) with `device connect`.

```bash
ironbee-android-devtools-cli --json device list-targets
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| (none) | — | — | — | No arguments. |

## device launch-app

Launch an app's main (LAUNCHER) activity by package name via `monkey` — no need to know the activity name.

```bash
ironbee-android-devtools-cli device launch-app --package-name com.example.app
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--package-name` | string | Yes | — | App package, e.g. `com.example.app`. |

## device terminate-app

Force-stop an app by package name (`am force-stop`). Useful to reset app state between trigger-and-verify cycles.

```bash
ironbee-android-devtools-cli device terminate-app --package-name com.example.app
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--package-name` | string | Yes | — | App package, e.g. `com.example.app`. |

## device set-orientation

Set screen orientation by disabling auto-rotate and pinning `user_rotation`. Apps that lock their own orientation may ignore this.

```bash
ironbee-android-devtools-cli device set-orientation --orientation landscape
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--orientation` | enum | Yes | — | One of `portrait`, `landscape`, `reverse-portrait`, `reverse-landscape`. |
