# API Reference

JSON under `/api/`. The routes and payloads match SIMPEDA's. Errors look like `{"error": "message"}`.

## Authentication

| Who | How |
| --- | --- |
| Agents | `Authorization: Bearer <token>` (or `X-Agent-Token`) on `POST /api/agent/report` |
| Anyone | `GET /api/public`, only while the status page is on |
| Admin | Session cookie; writes also need `X-CSRF-Token` from `GET /api/session` |

| Status | Meaning |
| --- | --- |
| 400 | Invalid input |
| 401 | Not signed in, or missing or unknown agent token |
| 403 | Missing or wrong CSRF token |
| 404 | Not found, or status page disabled |
| 503 | Not installed (run `suar install`) |

## Agent report

`POST /api/agent/report`

```json
{
  "metrics": {"cpu": 12.5, "mem": 40.2, "mem_used": 6500000000, "mem_total": 16000000000,
    "swap": 0, "swap_used": 0, "swap_total": 2000000000,
    "disk": 55.1, "disk_used": 80000000000, "disk_total": 146000000000,
    "load1": 0.3, "load5": 0.4, "load15": 0.3,
    "rx_speed": 120000, "tx_speed": 45000, "rx_total": 1398025659, "tx_total": 495576605,
    "uptime": 86400, "procs": 210},
  "host": {"hostname": "web-1", "platform": "Ubuntu 24.04 LTS", "kernel": "6.8.0", "arch": "x86_64",
    "cpu_model": "AMD EPYC", "cores": 4}
}
```

`host` is optional. Response `{"ok": true}`. Percentages are clamped to 0-100; missing numbers count as 0.

## Servers

| Method and path | Notes |
| --- | --- |
| `GET /api/servers` | `{"servers": [...], "time": ...}` |
| `GET /api/servers/{id}` | one server |
| `GET /api/servers/{id}/history?range=1h` | `1h`, `6h`, `24h`, `7d` |
| `POST /api/servers` | `name`, `country_code`, `note`, `public`, `sort`; returns `201 {"id","token"}` |
| `PATCH /api/servers/{id}` | any of those fields |
| `POST /api/servers/{id}/token` | new token; the old one stops working |
| `DELETE /api/servers/{id}` | history is deleted too |

## Monitors

| Method and path | Notes |
| --- | --- |
| `GET /api/monitors` | with uptime and recent results |
| `GET /api/monitors/{id}/results?range=1h` | last 500 results |
| `POST /api/monitors` | `name`, `type`, `target`, `interval`, `timeout`, `expect_status`, `enabled`, `public` |
| `PATCH /api/monitors/{id}` | any of those fields |
| `DELETE /api/monitors/{id}` | |

## Settings and alerts

| Method and path | Notes |
| --- | --- |
| `GET /api/settings` | secrets shown as `********` |
| `PUT` or `PATCH /api/settings` | `site_title`, `public_status`, `alerts`, `notify` |
| `POST /api/settings/test` | `{"sent": true}`, or 502 |
| `GET /api/alerts` | newest 50 |

## Other

| Path | Purpose |
| --- | --- |
| `GET /download/agent?arch=` | The running binary; 404 for another architecture |
| `GET /install/agent.sh` | Agent installer with the dashboard address filled in |
