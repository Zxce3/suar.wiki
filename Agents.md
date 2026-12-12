# Agents

An agent is a small loop that reads `/proc` and posts the numbers to your dashboard. It is the same `suar` binary, run as `suar agent`.

## Add a server

1. **Add server**. Give it a name. Optional: country code (shows a flag), note, public.
2. The token is shown **once**, with this command. Run it as root on the server:

```bash
curl -fsSL https://dash.example.com/install/agent.sh | sudo bash -s -- --token spk_...
```

### What the installer does

1. Makes sure `curl` and CA certificates are there.
2. Downloads the agent from your dashboard. If the dashboard has a different CPU architecture, it downloads the same version from GitHub Releases and checks its SHA-256.
3. **Sends one test report.** If that fails it stops and starts nothing.
4. Saves the settings in `/etc/suar-agent.env` (mode 0600), so the token never appears in the process list.
5. Creates a `suar` system user and a hardened `suar-agent` systemd service (`NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`).

Read the script first if you like: `curl -fsSL https://dash.example.com/install/agent.sh | less`

### Installer options

| Option | Meaning |
| --- | --- |
| `--token TOKEN` | Server token (or `SUAR_AGENT_TOKEN`) |
| `--url URL` | Dashboard address (default: where the script came from) |
| `--interval N` | Seconds between reports (default 5) |
| `--dir PATH` | Install folder (default `/opt/suar`) |
| `--user NAME` | Service user (default `suar`) |
| `--insecure` | Allow plain `http://`; the token is then sent in clear text |
| `--no-service` | Install and test only; settings go to `agent.env` in the install folder |
| `--no-deps` | Do not install curl or CA certificates |
| `--update` | Download the latest agent and restart the service |
| `--uninstall` | Remove the service and files |

```bash
systemctl status suar-agent
journalctl -u suar-agent -f
```

## Running it by hand

```bash
SUAR_AGENT_TOKEN=spk_... suar agent --url=https://dash.example.com --once   # test
SUAR_AGENT_TOKEN=spk_... suar agent --url=https://dash.example.com
```

The environment variable keeps the token out of the process list; `--token` also works.

## What it sends

CPU, memory, swap and root disk (percent and bytes), load 1/5/15, network speed and totals, uptime and process count. Virtual interfaces (`lo`, `veth*`, `docker*`, `br-*`, `virbr*`, `cni*`, `flannel*`, `tun*`, `tap*`) are ignored. Every 10 minutes also host facts: hostname, OS, kernel, architecture, CPU model, cores, totals, boot time, agent version.

It does **not** send process lists, command lines, logs, users or IP addresses, and it runs no commands from the dashboard.

## Behaviour

- A server is **online** if it reported within the last 45 seconds.
- On network or server errors the agent retries with backoff up to 60 seconds.
- On HTTP 401 (wrong or rotated token) it exits with code 1.

## Rotate or revoke a token

A new token (server menu) stops the old one immediately; re-run the installer with it. Deleting a server removes its history. Only a SHA-256 hash of each token is stored.

## Coming from SIMPEDA

Existing PHP agents keep working: point `SIMPEDA_URL` at Suar and set `SIMPEDA_AGENT_TOKEN` to a token from Suar. PocketBase data is not imported.

## Writing your own agent

```bash
curl -s -X POST https://dash.example.com/api/agent/report \
  -H "Authorization: Bearer spk_..." -H "Content-Type: application/json" \
  -d '{"metrics":{"cpu":12.5,"mem":40,"disk":55,"load1":0.3,"uptime":86400}}'
```

See the [API Reference](API-Reference#agent-report).
