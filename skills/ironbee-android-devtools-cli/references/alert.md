# Alert Domain

Permission prompts and system-style dialogs. A permission prompt or a dialog blocks the app until it is answered: `alert get` names it, `alert accept` / `alert dismiss` press its button. To skip a permission prompt altogether, grant or revoke the permission up front with [settings set-permission](./settings.md).

What is detected: the system permission prompt, and dialogs built with the platform's standard buttons (`android:id/button1` / `button2` / `button3`), taken from the top window that has any. A dialog drawn with the app's own views reads as `visible: false` — drive it with `interaction tap`.

Button roles: `allow-while-using`, `allow-once`, `allow`, `allow-always`, `deny`, `deny-dont-ask`, `positive`, `negative`, `neutral`.

## alert get

Whether a permission prompt or a dialog is in front, with its message and its buttons (label and role).

```bash
ironbee-android-devtools-cli --json alert get
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| (none) | — | — | — | No arguments. |

Output: `visible`, `alert` (when visible: `kind` — `permission` \| `dialog`, `title`, `message`, `buttons[]` — `{ role, label }`).

## alert accept

Accept the permission prompt or dialog in front: "While using the app" when offered, else "Allow", else the dialog's positive button. `--button` presses the one with that label instead.

```bash
ironbee-android-devtools-cli --json alert accept
ironbee-android-devtools-cli --json alert accept --button "OK"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--button` | string | No | by role (`allow-while-using` > `allow` > `allow-always` > `allow-once` > `positive`) | Press the button with exactly this label instead (case-insensitive). |

Output: `pressed`, `role`, `label`, `alert` (what was answered). Fails when nothing is in front, or when no button fits (the error lists the labels — pass one as `--button`).

## alert dismiss

Decline the permission prompt or dialog in front: "Don't allow", else the dialog's negative button. `--button` presses the one with that label instead.

```bash
ironbee-android-devtools-cli --json alert dismiss
ironbee-android-devtools-cli --json alert dismiss --button "Cancel"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--button` | string | No | by role (`deny` > `deny-dont-ask` > `negative`) | Press the button with exactly this label instead (case-insensitive). |

Output: `pressed`, `role`, `label`, `alert`. Fails like `alert accept` when nothing is in front or no button fits.
