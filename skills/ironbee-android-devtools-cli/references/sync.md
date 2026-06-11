# Sync Domain

Wait for the emulator's network to go quiet before reading state (screenshots, UI dumps). Works by sampling byte counters from `/proc/net/dev` over adb — no MITM proxy or trusted CA required, so it sees all traffic including HTTPS and QUIC/HTTP3.

## sync wait-for-network-idle

Wait until the emulator's network stays quiet for `idle-time-ms`, or fail after `timeout-ms`.

```bash
ironbee-android-devtools-cli sync wait-for-network-idle
ironbee-android-devtools-cli sync wait-for-network-idle --timeout-ms 15000 --idle-time-ms 750
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--timeout-ms` | number | No | `30000` | Max wait in ms before failing. |
| `--idle-time-ms` | number | No | `500` | Network must stay quiet this many ms to resolve. |
| `--idle-threshold-bytes` | number | No | `4096` | Idle when bytes transferred within one poll interval (rx+tx, all non-loopback interfaces) is ≤ this. |
| `--poll-interval-ms` | number | No | `250` | Polling interval in ms (each poll reads `/proc/net/dev`). Min 50. |
