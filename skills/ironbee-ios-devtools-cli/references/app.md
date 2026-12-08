# App Domain

Install, remove and reset app bundles on the connected simulator. Launch and end apps with `device launch-app` / `device terminate-app`. The tools that delete something (`uninstall`, `clear-data`) default to the session's current app and never fall back to whatever app is in front.

## app install

Install an app bundle (a `…/Name.app` folder built for the simulator) on the connected simulator. An installed copy of the same app is replaced; its data is kept. Launch it afterwards with `device launch-app`. A path that is not an `.app` bundle fails and says to give the folder Xcode built for the simulator (`…/Debug-iphonesimulator/Name.app`).

```bash
ironbee-ios-devtools-cli --json app install --app-path ./build/Build/Products/Debug-iphonesimulator/MyApp.app
ironbee-ios-devtools-cli --json device launch-app --bundle-id com.example.myapp
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--app-path` | string | Yes | — | Host path of the `.app` bundle (a simulator build). |

**Output:** `installed`, `bundleId`.

## app uninstall

Remove an app and all its data from the simulator. Use with `app install` for a first-run test. An app that is not installed fails ("nothing was removed").

```bash
ironbee-ios-devtools-cli --json app uninstall --bundle-id com.example.myapp
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--bundle-id` | string | No | the current app | App to remove. |

**Output:** `uninstalled`, `bundleId`.

## app clear-data

Start an app from a clean state without reinstalling it: stops it and empties its data container (Documents, Library — preferences, caches, databases — and tmp). The keychain is **not** touched, so a login kept there survives; clear that with `settings reset-keychain`. When the app is still running after the stop, the call fails and the data is untouched. Launch the app again with `device launch-app`.

```bash
ironbee-ios-devtools-cli --json app clear-data
ironbee-ios-devtools-cli --json settings reset-keychain
ironbee-ios-devtools-cli --json device launch-app
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--bundle-id` | string | No | the current app | App to clear. |

**Output:** `cleared`, `bundleId`, `removed` (entries removed from the container).
