# Monitors

Monitors check that things are reachable and record how long they take. They run inside `suar serve`.

![Monitors](https://raw.githubusercontent.com/Zxce3/suar/master/docs/img/monitors.jpg)

## Types

| Type | Target | Passes when |
| --- | --- | --- |
| `http` | `https://example.com/health` | Status is 200-399, or equals **Expected status** if set. Follows up to 3 redirects. |
| `tcp` | `host:port` | The connection opens within the timeout. |
| `ping` | hostname or IP | One ICMP reply. Needs the `ping` command on the dashboard host. |

## Fields

| Field | Default | Limits |
| --- | --- | --- |
| Name | | required, up to 64 characters |
| Type | | http, tcp, ping |
| Target | | must match the type; a ping target may not start with `-` |
| Check every | 60 s | 10 to 86,400 s |
| Timeout | 10 s | 1 to 60 s |
| Expected HTTP status | 0 | 0 means any 2xx/3xx |
| Enabled | on | |
| Public | off | show on the [status page](Public-Status-Page) |

## Reading a card

Status, a strip of recent check results (hover, arrow keys or tap for time, result and latency), a response time chart and 24h uptime. Down monitors are listed first.

A monitor is **down** after N failed checks in a row (default 3). One passing check recovers it. See [Alerts and Notifications](Alerts-and-Notifications).

## Notes

- Up to 10 checks run at once, so one slow target does not hold up the others.
- HTTP checks send `User-Agent: suar-monitor/<version>` and verify TLS against the system certificates.
- Private addresses are allowed. Only the signed-in admin can create monitors.
