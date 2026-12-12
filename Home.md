<p align="center">
  <img src="https://raw.githubusercontent.com/Zxce3/suar/master/docs/img/logo.svg" alt="Suar logo" width="120">
</p>

# Suar wiki

**Server Uptime, Alerts and Resources.** One binary, every server in sight.

Self-hosted server monitoring in a single static binary. Suar is a Rust rewrite of [SIMPEDA](https://github.com/Zxce3/simpeda), inspired by [Nezha](https://github.com/nezhahq/nezha). We built it to experiment with Rust, and this wiki records that too: see [The Rust Experiment](The-Rust-Experiment).

![Dashboard](https://raw.githubusercontent.com/Zxce3/suar/master/docs/img/dashboard.jpg)

## Start here

| I want to… | Read |
| --- | --- |
| Try it in five minutes | [Getting Started](Getting-Started) |
| Run it for real (systemd, nginx, HTTPS) | [Deployment](Deployment) |
| Add servers | [Agents](Agents) |
| Watch websites and ports | [Monitors](Monitors) |
| Get alerts in Discord or Telegram | [Alerts and Notifications](Alerts-and-Notifications) |
| Share a public status page | [Public Status Page](Public-Status-Page) |
| Tune settings | [Configuration](Configuration) |
| Look up a command or endpoint | [CLI Reference](CLI-Reference), [API Reference](API-Reference) |
| Understand how it works | [Architecture](Architecture), [Security](Security) |
| Fix a problem | [Troubleshooting](Troubleshooting), [FAQ](FAQ) |
| Know why it exists and what we learned | [The Rust Experiment](The-Rust-Experiment) |
| Work on the code | [Development](Development) |

## At a glance

```mermaid
flowchart LR
    A["suar agent on your servers"] -- "metrics + token" --> APP["suar serve<br/>UI + API + worker"]
    APP <--> DB[("SQLite")]
    APP -- "checks" --> T["websites, ports, hosts"]
    APP -- "alerts" --> N["Discord / Telegram / webhook"]
    U(["you"]) --> APP
```

Requirements: Linux (x86_64, aarch64 or armv7). Nothing else to install on the dashboard. License: MIT.
