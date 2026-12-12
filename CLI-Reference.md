# CLI Reference

Exit code is 0 on success, non-zero on error. `suar --help` and `suar --version` work too.

| Command | Purpose |
| --- | --- |
| `suar install [--email=EMAIL]` | Create the database and the administrator |
| `suar serve [--listen=ADDR]` | Dashboard, API and worker |
| `suar passwd` | Reset the admin password and sign out every session |
| `suar migrate` | Apply database changes (`serve` also does this) |
| `suar agent` | Report this machine to a dashboard |

## install

Asks for the email and the password (hidden, twice). When input is piped it reads one line:

```bash
printf '%s\n' "$PASSWORD" | suar install --email=you@example.com
```

The password is never a command line argument. It refuses to run if an admin already exists.

## serve

Applies pending migrations, then serves HTTP and runs the worker: monitors every 2 s when due, alerts every 10 s, pruning hourly. SIGINT and SIGTERM stop it.

## passwd

Prompts for a new password, ends every session and clears the failed-login counters.

## agent

```bash
suar agent --url=URL --token=TOKEN [--interval=5] [--once]
```

`--url`, `--token` and `--interval` can come from `SUAR_URL`, `SUAR_AGENT_TOKEN` and `SUAR_INTERVAL`. `--once` sends one report and prints `Reported OK`.
