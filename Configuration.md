# Configuration

## Environment variables

| Variable | Default | Meaning |
| --- | --- | --- |
| `SUAR_DATA_DIR` | `suar-data` | Database folder (created 0700, database 0600). Relative to the working directory. |
| `SUAR_LISTEN` | `127.0.0.1:8000` | Listen address (`serve --listen` overrides) |
| `SUAR_RETENTION_DAYS` | `7` | Days of history, 1 to 90 |
| `SUAR_STATUS_CACHE_TTL` | `10` | Public status cache in seconds, 0 off, max 300 |
| `SUAR_LOGIN_MAX` | `5` | Failed logins per address before blocking (per account 4x) |
| `SUAR_LOGIN_WINDOW` | `900` | Seconds a failed login counts |
| `SUAR_TRUSTED_PROXIES` | empty | IPs or CIDRs whose `X-Forwarded-For` is believed |
| `SUAR_URL` | | Agent: dashboard address |
| `SUAR_AGENT_TOKEN` | | Agent and installer: token |
| `SUAR_INTERVAL` | `5` | Agent: seconds between reports |
| `SUAR_VERSION` | `git describe` | Build time: version shown in the UI |

`install`, `passwd`, `migrate` and `serve` must use the same `SUAR_DATA_DIR`.

## Settings in the UI

Public status page (enable, title), alert thresholds, notification channel, and per server: name, country code, note, order, public.

## Fixed values

| What | Value |
| --- | --- |
| History sample | one per server per minute |
| Online window | 45 s |
| Request body limit | 64 KiB |
| Chart points | at most 240 |
| Session length | 24 hours, 30 days with "remember me" |
