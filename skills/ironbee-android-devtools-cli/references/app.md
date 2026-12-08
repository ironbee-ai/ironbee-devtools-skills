# App Domain

Install, remove and reset apps on the emulator, and drive an app's broadcast receivers. Launch and stop apps with [device launch-app / terminate-app](./device.md). `--package-name` defaults to the app this session launched (`device launch-app`); a tool that deletes something (`uninstall`, `clear-data`) never falls back to whatever app is in front — with no session app it fails asking for `--package-name`. Object params (`--extras`) are single JSON-valued flags — do NOT split them.

## app install

Install an APK on the device. An installed copy of the same app is replaced; its data is kept. Launch it with `device launch-app`.

```bash
ironbee-android-devtools-cli --json app install --apk-path ./build/outputs/apk/debug/app-debug.apk
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--apk-path` | string | Yes | — | Host path of the `.apk` (fails when it is not an existing `.apk` file). |

Output: `installed`.

## app uninstall

Remove an app and all its data from the device. Use with `app install` for a first-run test.

```bash
ironbee-android-devtools-cli --json app uninstall --package-name com.example.app
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--package-name` | string | No | the session app | The app. |

Output: `uninstalled`, `packageName`.

## app clear-data

Start an app from a clean state without reinstalling it: stops it and deletes its data (preferences, databases, files, caches) and its granted permissions (`pm clear`). Launch it again with `device launch-app`.

```bash
ironbee-android-devtools-cli --json app clear-data --package-name com.example.app
ironbee-android-devtools-cli device launch-app --package-name com.example.app
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--package-name` | string | No | the session app | The app. |

Output: `cleared`, `packageName`. Fails when `pm clear` does not report success.

## app broadcast

Send an app a broadcast intent (`am broadcast`): `--action`, optionally limited to `--package-name` or one `--receiver` component, with `--extras` (strings, numbers, booleans). This is how an app's push or deep-integration handler is driven in a test when it listens for a broadcast. It is NOT a push notification through Firebase: that cannot be faked from outside the app.

```bash
ironbee-android-devtools-cli --json app broadcast --action com.example.app.ACTION_SYNC --package-name com.example.app \
  --extras '{"orderId":"A-42","count":3,"ratio":0.5,"silent":true}'

ironbee-android-devtools-cli --json app broadcast --action com.example.app.PUSH --receiver 'com.example.app/.push.PushReceiver'
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--action` | string | Yes | — | Intent action. |
| `--package-name` | string | No | — | Deliver only to this app. Ignored when `--receiver` is given. |
| `--receiver` | string | No | — | Deliver to this component (`pkg/.Receiver`). |
| `--extras` | object | No | — | JSON map of intent extras: a string is sent as a string extra, an integer as an int, another number as a float, a boolean as a boolean. |

Output: `sent`, `result` (the last line `am` printed). Fails when `am` prints an error; a receiver that does not exist is NOT an error (`am` reports that broadcast as completed) — check the app's reaction.
