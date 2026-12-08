# Clipboard Domain

The simulator's pasteboard (text only).

## clipboard read

The text on the simulator's pasteboard (empty when it holds none): to check what a "Copy" button copied. Treat the answer as sensitive: it can hold a copied password or token.

```bash
ironbee-ios-devtools-cli --json clipboard read
```

No arguments.

**Output:** `text`.

## clipboard write

Put text on the simulator's pasteboard (an empty string clears it): to test a "Paste" action, or to paste a long or non-ASCII text faster than typing it.

```bash
ironbee-ios-devtools-cli --json clipboard write --text "Grüße aus İstanbul"
ironbee-ios-devtools-cli --json clipboard write --text ""
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--text` | string | Yes | — | Text to put on the pasteboard. Empty clears it. |

**Output:** `written`, `length`. A runner build that cannot write the pasteboard fails with "This runner build cannot write the pasteboard."
