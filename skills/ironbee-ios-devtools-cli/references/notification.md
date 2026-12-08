# Notification Domain

Simulated push notifications, delivered through `simctl push` as if they came from APNs.

## notification push

Deliver a push notification to an app on the simulator. `--payload` is the APNs JSON object (it must have an `"aps"` key), plus any custom keys the app reads. The app must have notification permission for a banner to show (answer its prompt with `alert accept`; notifications cannot be granted with `settings set-permission`); the app receives the payload either way when it is in front.

```bash
ironbee-ios-devtools-cli --json notification push \
  --payload '{"aps":{"alert":{"title":"Order shipped","body":"Your order is on its way"},"badge":1},"orderId":"42"}'
```

| Argument | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `--payload` | object | Yes | — | JSON: the APNs payload object, with an `aps` key. Single JSON flag. |
| `--bundle-id` | string | No | the current app | App to deliver to. |

**Output:** `delivered`, `bundleId`.
