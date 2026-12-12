# Alerts and Notifications

The worker inside `suar serve` evaluates alerts every 10 seconds.

## Rules

| Alert | Fires when | Recovers when |
| --- | --- | --- |
| Server offline | no report for longer than **Offline after** | reports resume |
| High CPU | CPU at or above the limit for **Sustained for** | below the limit |
| High memory | memory at or above the limit for **Sustained for** | below the limit |
| High disk | disk at or above the limit (immediately) | below the limit |
| Monitor down | that many failed checks in a row | one check passes |

Servers that never reported are ignored.

## Thresholds (Settings)

| Setting | Default |
| --- | --- |
| Offline after | 60 s |
| CPU % / Memory % / Disk % | 90 (0 turns it off) |
| Sustained for | 120 s (CPU and memory) |
| Monitor failures | 3 |

Each problem alerts **once** and sends **one** recovery message. State is in the database, so a restart does not repeat alerts. The last 50 are listed in Settings.

## Channels

Pick one in **Settings**, save, then **Send test**.

- **Discord**: create a webhook in the channel settings and paste its URL.
- **Telegram**: create a bot with [@BotFather](https://t.me/BotFather), message it, and enter the token and chat ID.
- **Generic webhook**: Suar POSTs JSON:

```json
{"title": "[ALERT] frankfurt-db", "text": "frankfurt-db has not reported for 75s",
 "message": "[ALERT] frankfurt-db\nfrankfurt-db has not reported for 75s",
 "time": "2026-12-12T11:30:00+00:00"}
```

Titles start with `[ALERT]` or `[OK]`. Any 2xx response counts as delivered; redirects are not followed. Stored secrets are shown as `********`; leave the stars to keep them.
