# Figma Domain

Compare the current simulator screen against a Figma design node and get a similarity score: the iOS twin of the browser and Android design-parity checks.

This domain is registered **only when `FIGMA_ACCESS_TOKEN` is set** (both the CLI and the daemon filter on it); without it the `figma` subcommand group does not exist.

## figma compare-screen-with-design

1. Captures the simulator screen, optionally cropped to one element via `--ref` (from the last `a11y take-ui-snapshot`; its bounds in points are turned into pixels for the crop).
2. Fetches the Figma node render (cached per fileKey/nodeId/scale; `--refresh` refetches).
3. Computes MSSIM (structural; always) plus optional image/text embedding signals (skipped unless cloud embedding is configured) and combines them.

Returns a score in [0..1] and notes on which signals were used. No pass/fail is enforced: with `--threshold` it also returns `matched`, and you decide. Use `--mssim-mode semantic` (default) when the design uses sample data and the app real data; `raw` only when you expect near pixel-identical output. A Figma frame whose aspect ratio matches the device gives the most meaningful score; crop with `--ref` to compare a single component.

```bash
ironbee-ios-devtools-cli --json figma compare-screen-with-design \
  --figma-file-key abc123 \
  --figma-node-id "12:34" \
  --threshold 0.9

# One component only
ironbee-ios-devtools-cli --json figma compare-screen-with-design --figma-file-key abc123 --figma-node-id "56:78" --ref e14
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--figma-file-key` | string | Yes | — | Figma file key (from the URL, the part after `/file/`). |
| `--figma-node-id` | string | Yes | — | Figma node id (frame/component, e.g. `12:34`). |
| `--ref` | string | No | full screen | Crop the screen to this `a11y take-ui-snapshot` ref. |
| `--figma-scale` | number | No | `2` | Scale for the Figma raster (e.g. 1, 2). |
| `--mssim-mode` | enum | No | `semantic` | `raw` = near pixel-identical; `semantic` = layout-oriented. |
| `--threshold` | number | No | — | When set (0..1), also return `matched = score >= threshold`. |
| `--refresh` | boolean | No | `false` | Bypass the cached Figma render and refetch. Switch only. |
| `--bundle-id` | string | No | the current app | App whose element `--ref` names. |

**Output:** `score`, `notes[]`, `region` (`full` or the cropped ref), `matched` and `threshold` (with `--threshold`), `figmaFileKey`, `figmaNodeId`, `capturedScreenshot` (path of the captured, cropped screenshot).
