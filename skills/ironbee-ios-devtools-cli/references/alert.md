# Alert Domain

Alerts and action sheets: the app's own, and the system's (permission prompts such as location or notifications, "Open in <app>?"). System alerts belong to iOS and are **NOT** in the app's `a11y take-ui-snapshot`. When a tap seems to do nothing, an alert may be covering the screen: check `alert get`, then answer with `alert accept` or `alert dismiss`.

To skip a permission prompt altogether, set the permission first with `settings set-permission` (camera and notifications cannot be set that way: answer their prompts here).

**Choosing a button.** Without `--button`, the button is chosen from its wording alone (English and Turkish system wordings such as Allow / OK / Cancel / Don't Allow). The known wordings are ranked, and the first rank that names exactly one button decides ("Allow While Using App" beats "Allow Once"). There is **no guess**: when the wording is not a known one, or two buttons share a rank, nothing is pressed (`handled: false`) and the answer lists the buttons, so pass the right one as `--button`. An alert with a single button is accepted with it; `alert dismiss` presses a lone button only when it merely closes the alert (it declines or acknowledges), never a lone action.

## alert get

Say whether an alert is on screen, and what it asks: its title, message and button labels.

```bash
ironbee-ios-devtools-cli --json alert get
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--bundle-id` | string | No | the current app | App to check. |

**Output:** `present`, `source` (`app`: the app presented it; `system`: iOS did), `kind` (`alert` or `sheet`), `title`, `message`, `buttons[]` (labels, in the order they are laid out).

## alert accept

Answer the alert on screen with its confirming button (Allow, OK, Open, Continue). The answer names the button that was pressed and whether the alert went away.

```bash
# Chosen by wording
ironbee-ios-devtools-cli --json alert accept

# Named, from alert get's buttons
ironbee-ios-devtools-cli --json alert accept --button "Allow While Using App"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--button` | string | No | chosen by wording | Label of the button to press, from `alert get`. |
| `--bundle-id` | string | No | the current app | App to check. |

**Output:** `handled` (a button was pressed), `button`, `source`, `dismissed` (the alert is gone afterwards; `false` also when the read after the press failed), `reason` (why nothing was pressed), `buttons[]` (when none could be chosen).

## alert dismiss

Answer the alert on screen with its declining button (Cancel, Don't Allow, Not Now). Same choosing rules and output as `alert accept`.

```bash
ironbee-ios-devtools-cli --json alert dismiss
ironbee-ios-devtools-cli --json alert dismiss --button "Not Now"
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--button` | string | No | chosen by wording | Label of the button to press, from `alert get`. |
| `--bundle-id` | string | No | the current app | App to check. |

**Output:** `handled`, `button`, `source`, `dismissed`, `reason`, `buttons[]` (when none could be chosen).
