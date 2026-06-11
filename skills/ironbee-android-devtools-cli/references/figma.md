# Figma Domain

Compare the current emulator screen against a Figma design node and get a similarity score. Captures the screen (optionally cropped to a UI element), fetches the Figma node render (cached by fileKey/nodeId/scale), and computes MSSIM plus optional embedding signals.

This tool is hidden unless `FIGMA_ACCESS_TOKEN` is set in the daemon's environment.

## figma compare-screen-with-design

Returns a score in [0..1] and notes on which signals were used. Crop the screen to a single element with `--ref` (from `a11y take-ui-snapshot`); omit it for the full screen.

```bash
ironbee-android-devtools-cli --json figma compare-screen-with-design \
  --figma-file-key abc123 \
  --figma-node-id "12:34" \
  --threshold 0.9
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--figma-file-key` | string | Yes | — | Figma file key (from the URL, the part after `/file/`). |
| `--figma-node-id` | string | Yes | — | Figma node id (frame/component, e.g. `12:34`). |
| `--ref` | string | No | full screen | Crop the screen to this `a11y take-ui-snapshot` ref. |
| `--figma-scale` | number | No | `2` | Scale for the Figma raster (e.g. 1, 2). |
| `--mssim-mode` | enum | No | `semantic` | `raw` = near pixel-identical; `semantic` = layout-oriented. |
| `--threshold` | number | No | — | When set (0..1), also return `matched = score >= threshold`. |
| `--refresh` | boolean | No | `false` | Bypass the cached Figma render and refetch. |
