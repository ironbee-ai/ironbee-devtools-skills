# Settings Domain

Simulator settings: appearance, Dynamic Type, an app's permissions, the simulated location, Face ID / Touch ID, and the keychain. Most of these apply to the **whole simulator** and stay until changed again: put them back when done (appearance `light`, text size `large`).

## settings set-appearance

Switch the simulator between light and dark appearance. A running app redraws at once, so take a `content take-screenshot` afterwards to check the other theme.

```bash
ironbee-ios-devtools-cli --json settings set-appearance --appearance dark
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--appearance` | enum | Yes | — | `light` or `dark`. |

**Output:** `appearance`, `previous` (the appearance before the change).

## settings set-text-size

Set the system text size (Dynamic Type), the setting people change under Display & Brightness or Accessibility > Larger Text. Use it to see whether a screen survives large text: set a size, take a `content take-screenshot` and an `a11y take-ui-snapshot` (or run `a11y audit --types dynamicType textClipped`), look for clipped or overlapping text. Set it back to `large` when done.

```bash
ironbee-ios-devtools-cli --json settings set-text-size --size accessibility-extra-large
ironbee-ios-devtools-cli --json settings set-text-size --size large
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--size` | enum | Yes | — | Smallest first: `extra-small`, `small`, `medium`, `large` (the system default), `extra-large`, `extra-extra-large`, `extra-extra-extra-large`, `accessibility-medium`, `accessibility-large`, `accessibility-extra-large`, `accessibility-extra-extra-large`, `accessibility-extra-extra-extra-large`. |

**Output:** `size`.

## settings set-permission

Grant, revoke or reset one of an app's permissions without going through the prompt: `grant` = allowed, `revoke` = denied, `reset` = not asked yet (the app prompts again on next use). Use it to put the app in a known state before a flow, or to test the denied path.

- Camera and notifications are **not** settable this way: answer their prompt with `alert accept` / `alert dismiss`.
- Photos (`photos`, `photos-add`) is only partly settable: an app that has already asked once can still be told it has no full access after a grant (`note` says so). To give an app working Photos access, `reset` the permission and answer the app's own prompt with `alert accept`.
- iOS ends the app when one of its permissions changes; when it was running, the tool launches it again (`relaunched: true`), and its screen starts over from the launch screen.

```bash
ironbee-ios-devtools-cli --json settings set-permission --action grant --permission location
ironbee-ios-devtools-cli --json settings set-permission --action revoke --permission microphone
ironbee-ios-devtools-cli --json settings set-permission --action reset --permission all --bundle-id com.example.app
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--action` | enum | Yes | — | `grant`, `revoke` or `reset`. |
| `--permission` | enum | Yes | — | `all`, `calendar`, `contacts`, `contacts-limited`, `location`, `location-always`, `photos`, `photos-add`, `media-library`, `microphone`, `motion`, `reminders`, `siri`. |
| `--bundle-id` | string | No | the current app | App to change. |

**Output:** `action`, `permission`, `bundleId`, `relaunched`, `note` (what this change cannot guarantee, and what to do instead).

## settings set-location

Set the simulator's location to a latitude and longitude, or clear it with `--clear`. An app sees the location only when it has the location permission (`settings set-permission --permission location`). The location stays until it is changed or cleared. Give both coordinates, or `--clear`.

```bash
ironbee-ios-devtools-cli --json settings set-location --latitude 37.3349 --longitude -122.0090
ironbee-ios-devtools-cli --json settings set-location --clear
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--latitude` | number | Conditional¹ | — | Latitude in degrees, -90–90. |
| `--longitude` | number | Conditional¹ | — | Longitude in degrees, -180–180. |
| `--clear` | boolean | Conditional¹ | — | Remove the simulated location instead of setting one. Switch only. |

¹ `--latitude` + `--longitude`, or `--clear`.

**Output:** `cleared`, `latitude`, `longitude`.

## settings biometric

Drive Face ID / Touch ID on the simulator:

- `enroll` / `unenroll`: whether a face (finger) is enrolled. An app only offers biometric login while one is.
- `match` / `nonmatch`: answer the biometric prompt that is on screen now with a recognized or an unrecognized face (finger). Trigger the app's prompt first, then call this.

```bash
ironbee-ios-devtools-cli --json settings biometric --action enroll
ironbee-ios-devtools-cli --json interaction tap --label "Sign in with Face ID"
ironbee-ios-devtools-cli --json settings biometric --action match

# Touch ID devices (e.g. iPhone SE)
ironbee-ios-devtools-cli --json settings biometric --kind touch --action nonmatch
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--kind` | enum | No | `face` | `face` (iPhones with Face ID) or `touch` (Touch ID devices). |
| `--action` | enum | Yes | — | `match`, `nonmatch`, `enroll` or `unenroll`. |

**Output:** `kind`, `action`, `enrolled` (after `enroll` / `unenroll`: the state read back).

## settings reset-keychain

Empty the simulator's keychain, for **every** app on this simulator, not one. Use with `app clear-data` to test a first launch of an app that keeps its login in the keychain (such a login survives a data clear).

```bash
ironbee-ios-devtools-cli --json settings reset-keychain
```

No arguments.

**Output:** `reset`.
