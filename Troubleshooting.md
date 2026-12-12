# Troubleshooting

## Every page shows install instructions
No admin in the data folder Suar is looking at. Run `suar install` with the same `SUAR_DATA_DIR` and user as the service.

## Server shows Offline
- No report for 45 seconds. Check `systemctl status suar-agent` and `journalctl -u suar-agent`.
- Test by hand: `SUAR_AGENT_TOKEN=... suar agent --url=... --once`.
- `HTTP 401`: wrong or rotated token.
- DNS or timeout errors: the agent needs outbound HTTPS to the dashboard.

## Agent installer

| Message | Fix |
| --- | --- |
| `run this as root` | Use `sudo`, or `--no-service` |
| `a token is required` | Add `--token spk_...` |
| `the test report failed` | Read the line above; nothing was started |
| `the dashboard runs …, which is not a release` | The dashboard was built from source and has no binary for that CPU. Copy one to `/opt/suar/suar` or use a release build |
| `checksum mismatch` | Damaged or altered download; try again |
| `systemd was not found` | Use `--no-service` |

## Monitors are not checked or nothing alerts
`suar serve` is not running. For alerts also use **Send test**.

## Ping monitor says "ping is not installed"
Install `iputils-ping`. Under the hardened systemd unit keep `AmbientCapabilities=CAP_NET_RAW`.

## Login problems
- Forgot the password: `suar passwd` on the server.
- Locked out after failures: wait for the window (15 minutes), or `suar passwd`.
- Everyone gets blocked behind a proxy: set `SUAR_TRUSTED_PROXIES`.
- "Your session expired": reload and sign in again; check that cookies are allowed.

## Still stuck
Open an [issue](https://github.com/Zxce3/suar/issues) with `suar --version`, the exact message and the service log. Remove tokens and passwords first.
