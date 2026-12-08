# Clipboard Domain

Read and write the device clipboard — to check what a "Copy" button copied, to test a "Paste" action, or to paste a long or non-ASCII text. Both tools need the IronBee on-device helper (started at `device connect`; `ANDROID_HELPER_ENABLE`); without it they fail.

## clipboard read

The text on the device clipboard (empty when it holds none). Treat the answer as sensitive: it can hold a copied password or token.

```bash
ironbee-android-devtools-cli --json clipboard read
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| (none) | — | — | — | No arguments. |

Output: `text`.

## clipboard write

Put text on the device clipboard (an empty string clears it).

```bash
ironbee-android-devtools-cli --json clipboard write --text "Ünïcødé ✓ and a long line to paste"
ironbee-android-devtools-cli clipboard write --text ""
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--text` | string | Yes | — | Text to put on the clipboard. |

Output: `written`, `length`.
