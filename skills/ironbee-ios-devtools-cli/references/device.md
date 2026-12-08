# Device Domain

Connection and app lifecycle for one iOS Simulator per session, plus rotation and folding. Connect first; every other domain needs a connected simulator, and most need an app launched with `device launch-app`.

## device connect

Connect this session to one iOS Simulator and start the UI runner on it. Simulators only; a physical iPhone or iPad cannot be targeted. Needs macOS with Xcode.

- Target selection: `--udid` > `--device-name` (booted when it is not) > the single booted simulator. With several booted and none named, it fails fast and lists them; enumerate with `device list-targets`.
- `--launch-mode` is inferred when omitted: `attach` when the target is booted, `managed` when it is not. `attach` on a simulator that is not booted fails.
- A missing simulator is created (`simulatorCreated: true`): with no simulator on the machine, the current iPhone on the newest installed runtime; with a `--device-name` that is a model no simulator has yet, that model. An iOS runtime is never installed from here: without one the error names the command the user has to run.
- The simulator window is opened in the background and never closed on disconnect; `--headless` leaves it closed (in either launch mode).
- The first connect on a machine builds the runner and caches it; later connects only start it, or reuse one an earlier session left serving (`runnerAdopted: true`). This can take minutes: raise the CLI's global `--timeout` (default 30000) for this call.
- One session per simulator: a simulator another live IronBee session holds is refused, with who holds it. `--take-over` connects anyway and reports `tookOverFrom`. Pass it **only when the user says** that session is gone or should lose the simulator.
- Already connected in this session ⇒ error ("Disconnect first"). A connect still under way in this session ⇒ error ("A connect is already under way").

```bash
# The single booted simulator (attach)
ironbee-ios-devtools-cli --timeout 600000 --json device connect

# The simulator named "iPhone 17": attached when booted, else booted (managed); created when missing
ironbee-ios-devtools-cli --timeout 600000 --json device connect --device-name "iPhone 17"

# A specific simulator, booted and shut down by this session, with no window
ironbee-ios-devtools-cli --timeout 600000 --json device connect --udid 1A2B3C4D-0000-0000-0000-000000000000 --launch-mode managed --headless

# Drive an app that is already running, without launching it
ironbee-ios-devtools-cli --timeout 600000 --json device connect --bundle-id com.example.app
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--launch-mode` | enum | No | inferred | `attach` (use a booted simulator) or `managed` (boot it on connect, shut it down on disconnect). |
| `--udid` | string | No | `IOS_DEFAULT_UDID` | Simulator UDID. |
| `--device-name` | string | No | `IOS_DEFAULT_DEVICE_NAME` | Simulator name, e.g. `iPhone 17`. A model name no simulator has yet creates one. |
| `--bundle-id` | string | No | — | Bundle id of an app that is already running, to drive without launching it. |
| `--timeout-ms` | number | No | `IOS_RUNNER_START_TIMEOUT_MS` (180000) for the runner start | Connect timeout (boot and runner start), 5000 to 1800000. |
| `--headless` | boolean | No | — | Leave the Simulator app closed. Switch only. |
| `--take-over` | boolean | No | — | Connect although another session holds this simulator. Switch only; the user's call. |

**Output:** `connected`, `owned` (this session booted it and will shut it down), `udid`, `name`, `runtime`, `launchMode`, `state`, `bundleId` (the app tools act on by default), `runnerReadyInMs`, `runnerCapabilities`, `runnerBuildReused`, `runnerAdopted`, `simulatorCreated`, `simulatorWindow` (absent with `--headless`), `tookOverFrom`. On a simulator that folds: `screens[]` (`name` `LCD` outer / `LCD-1` inner, `lit`, `width`, `height` in points).

## device disconnect

Disconnect this session from its simulator and stop the UI runner. In `managed` mode the simulator this session booted is shut down; in `attach` mode it is left running. A recording in progress is ended and its file deleted; every log follower is stopped.

```bash
ironbee-ios-devtools-cli --json device disconnect
```

No arguments.

**Output:** `disconnected` (true when a simulator was connected and is now released).

## device status

Return the current connection: whether a simulator is connected, its UDID, name and runtime, the launch mode, whether this session owns (booted) it, and the app the tools currently act on.

```bash
ironbee-ios-devtools-cli --json device status
```

No arguments.

**Output:** the same fields as `device connect`. On a simulator that folds it adds `posture` (`closed` | `half-open` | `open`) and `hingeDegrees` (0 shut to 180 flat).

## device list-targets

List the iOS Simulators on this Mac: booted ones first, then the newest runtime. Use the reported `udid` or `name` with `device connect`. Physical devices are never listed.

```bash
ironbee-ios-devtools-cli --json device list-targets
```

No arguments.

**Output:** `targets[]` (`udid`, `name`, `state`, `runtime`, and `inUseBy` when another IronBee session is driving it: connect to another one), `count`.

## device launch-app

Launch an app by bundle id (or bring it to the foreground when it is running) and make it the app the other tools act on. The app must already be installed on the simulator (see `app install`). With `--args` a running app is ended and started anew, since launch arguments are only read at start (`restarted: true`).

```bash
ironbee-ios-devtools-cli --json device launch-app --bundle-id com.example.app

# Launch arguments: a variadic flag. Give a token that starts with "-" its own --args
ironbee-ios-devtools-cli --json device launch-app --bundle-id com.example.app --args -AppleLanguages --args "(en)"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--bundle-id` | string | No | the app this session launched last | Bundle id, e.g. `com.example.app`. |
| `--args` | array | No | — | Launch arguments passed to the app. Variadic (repeated tokens), not JSON. |

**Output:** `launched`, `bundleId`, `pid`, `restarted` (with `--args`).

## device terminate-app

End an app by bundle id. Useful to reset app state between trigger-and-verify cycles. An app that is not running is not an error.

```bash
ironbee-ios-devtools-cli --json device terminate-app
ironbee-ios-devtools-cli --json device terminate-app --bundle-id com.apple.mobilesafari
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--bundle-id` | string | No | the current app | Bundle id. |

**Output:** `terminated`, `bundleId`.

## device set-orientation

Rotate the simulator. `applied` is the orientation the device reports afterwards; when the device does not turn, the call fails and says what it reports. An app that supports only some orientations keeps its own layout when the device turns to one it does not support. Bounds and refs change with the layout: take a new `a11y take-ui-snapshot` after rotating. During a screen recording the turn is noted, so `content stop-recording` says where the video has to be turned to be seen upright. A simulator that folds turns only while it is open.

```bash
ironbee-ios-devtools-cli --json device set-orientation --orientation landscape
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--orientation` | enum | Yes | — | `portrait`, `landscape`, `reverse-portrait`, `reverse-landscape`. |

**Output:** `orientation` (asked for), `applied` (reported afterwards).

## device set-posture

Fold or unfold a foldable simulator (iPhone Duo): `closed` shows the app on the small outer screen, `open` on the large inner one, `half-open` holds the hinge at 130°; `--angle` sets any hinge angle instead. Give exactly one of `--posture` / `--angle`. On a simulator with one screen the call fails and says so.

Folding moves the app to another screen, size and layout, so every ref from before is gone: take a new `a11y take-ui-snapshot`. A recording is of one screen from start to stop: fold first, then `content start-recording`, or the answer carries a `warning` that the recording stayed on the screen that went dark. To check an app on a foldable, read the screen in both postures.

```bash
ironbee-ios-devtools-cli --json device set-posture --posture open
ironbee-ios-devtools-cli --json device set-posture --angle 90
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--posture` | enum | Conditional¹ | — | `closed`, `half-open`, `open`. |
| `--angle` | number | Conditional¹ | — | Hinge angle in degrees, 0 (shut) to 180 (flat). |

¹ Exactly one of `--posture` / `--angle`.

**Output:** `posture` (from the angle reported), `angleDegrees` (reported afterwards), `litScreen` (`LCD` outer / `LCD-1` inner; absent when the simulator did not settle on one), `screen` (`{width, height}` of the lit screen in points), `warning` (a recording is running on the screen the app just left).
