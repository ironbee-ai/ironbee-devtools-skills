# Settings Domain

Device state for a test: app permissions, light/dark mode, text size, GPS position, system animations, network (airplane / Wi-Fi / mobile data) and the fingerprint sensor.

**Changes are put back.** The value before this session's first change of network, animations, text size, appearance and location is noted, and the session restores it at `device disconnect` (or the next `device connect` does, when the host was killed in between). Permission changes (`set-permission`) are not among them.

**Boolean flags are switches.** `--enabled` (`set-animations`), `--airplane` / `--wifi` / `--mobile-data` (`set-network`) and `--clear` (`set-location`) have no `--no-` form: passing the flag sends `true`. To send `false` — turn animations off, turn Wi-Fi off — call the tool via `run execute`:

```bash
ironbee-android-devtools-cli run execute --code "return await callTool('settings_set-animations', { enabled: false }, true);"
ironbee-android-devtools-cli run execute --code "return await callTool('settings_set-network', { wifi: false, mobileData: false }, true);"
```

## settings set-permission

Grant, revoke or reset one of an app's runtime permissions without the prompt: `grant` = allowed, `revoke` = denied, `reset` = not asked yet (the app asks again). Only permissions the app declares can change; the answer lists what changed and what the app does not declare. A revoke stops the app (Android does that); when it was running, the tool launches it again (`relaunched: true`), from its launch screen. To answer a prompt already on screen, use [alert accept / alert dismiss](./alert.md) instead.

`--permission` is one of `camera`, `microphone`, `location`, `location-always`, `contacts`, `calendar`, `photos`, `media-library`, `notifications`, `nearby-devices`, `motion`, `phone`, `sms` (each maps to the matching Android runtime permissions — `location` is fine + coarse), or a full Android name (`android.permission.CAMERA`).

```bash
ironbee-android-devtools-cli --json settings set-permission --action grant --permission camera
ironbee-android-devtools-cli --json settings set-permission --action revoke --permission location --package-name com.example.app
ironbee-android-devtools-cli --json settings set-permission --action reset --permission android.permission.POST_NOTIFICATIONS
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--action` | enum | Yes | — | `grant`, `revoke` or `reset`. |
| `--permission` | string | Yes | — | A permission name from the list above, or `android.permission.X`. An unknown name fails. |
| `--package-name` | string | No | the session app, else the app in front | The app. Fails when it is not installed, and when (with no app named or launched) the app in front is the system's permission prompt itself. |

Output: `action`, `packageName` (the app it was done to), `changed[]`, `notDeclared[]` (not requested in the app's manifest, or not a runtime permission), `failed[]` (`{ permission, reason }` — the device's own reason), `relaunched`.

## settings set-appearance

Switch the system between light and dark mode (`cmd uimode night`). A running app follows at once when it supports both.

```bash
ironbee-android-devtools-cli --json settings set-appearance --appearance dark
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--appearance` | enum | Yes | — | `light` or `dark`. |

Output: `appearance` (read back after the change).

## settings set-text-size

Set the system text size (font scale). `--size` takes a text size category (the same names as iOS; `large` = 1.0, the default), or give `--scale` directly (0.5–2.0). A running app usually picks it up only after it is relaunched.

Categories: `extra-small` (0.85), `small` (0.9), `medium` (0.95), `large` (1.0), `extra-large` (1.15), `extra-extra-large` (1.3), `extra-extra-extra-large` (1.5), `accessibility-medium` (1.7), `accessibility-large` (1.8), `accessibility-extra-large` (1.9), `accessibility-extra-extra-large` (2.0), `accessibility-extra-extra-extra-large` (2.0).

```bash
ironbee-android-devtools-cli --json settings set-text-size --size accessibility-extra-extra-large
ironbee-android-devtools-cli --json settings set-text-size --scale 1.3
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--size` | enum | Conditional¹ | — | A text size category (see above). |
| `--scale` | number | Conditional¹ | — | Font scale, 0.5–2.0 (1.0 = default). Wins over `--size` when both are given. |

¹ Give `--size` or `--scale`.

Output: `scale` (the font scale set).

## settings set-location

Put the emulator at a GPS position (`--latitude`, `--longitude`), with location turned on; `--clear` turns location off. A GPS position needs an emulator (it goes through the emulator console).

```bash
ironbee-android-devtools-cli --json settings set-location --latitude 37.7749 --longitude -122.4194
ironbee-android-devtools-cli --json settings set-location --clear
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--latitude` | number | Conditional¹ | — | −90 to 90. |
| `--longitude` | number | Conditional¹ | — | −180 to 180. |
| `--clear` | boolean | Conditional¹ | — | Turn location off instead. Switch only. |

¹ Give both `--latitude` and `--longitude`, or `--clear`.

Output: `cleared`, `latitude`, `longitude`.

## settings set-animations

Turn the system animations off (`enabled: false`) or back on. With them off, screens settle at once: reads, waits and screenshots are faster and steadier. Turn them back on when the animation itself is what you verify.

`--enabled` is a **required switch**: from the CLI the only form is `--enabled` (animations on). Turning them off needs `enabled: false` via `run execute` (see the top of this page).

```bash
# Animations back on
ironbee-android-devtools-cli --json settings set-animations --enabled
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--enabled` | boolean | Yes | — | Animations on. Switch only (no `--no-enabled`); send `false` via `run execute` / MCP. |

Output: `enabled`.

## settings biometric

Answer the fingerprint prompt on screen with an enrolled finger (`match`) or an unknown one (`nonmatch`). Emulators only, and a fingerprint must already be enrolled in the emulator's settings (Android lets no tool enroll one).

```bash
ironbee-android-devtools-cli --json settings biometric --action match
ironbee-android-devtools-cli --json settings biometric --action nonmatch
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--action` | enum | Yes | — | `match` or `nonmatch`. |

Output: `action`.

## settings set-network

Turn airplane mode, Wi-Fi or mobile data on or off — really, not just the status bar — to test an app offline or on a lost connection. Answers the state read back after the change; with no flag it changes nothing and only reads the state.

From the CLI the flags can only send `true` (airplane mode on, Wi-Fi on, mobile data on); to turn Wi-Fi or mobile data off, or airplane mode back off, call via `run execute` with `false` (see the top of this page).

```bash
# Read the current state
ironbee-android-devtools-cli --json settings set-network

# Offline: airplane mode on
ironbee-android-devtools-cli --json settings set-network --airplane

# Back online: airplane mode off (false is not expressible as a CLI flag)
ironbee-android-devtools-cli run execute --code "return await callTool('settings_set-network', { airplane: false }, true);"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--airplane` | boolean | No | — (unchanged) | Airplane mode on. Switch only. |
| `--wifi` | boolean | No | — (unchanged) | Wi-Fi on. Switch only. |
| `--mobile-data` | boolean | No | — (unchanged) | Mobile data on. Switch only. |

Output: `airplane`, `wifi`, `mobileData` (read back).
