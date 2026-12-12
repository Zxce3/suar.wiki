# Public Status Page

An optional read-only page at `/status`. **Off by default.**

![Status page](https://raw.githubusercontent.com/Zxce3/suar/master/docs/img/status.jpg)

## Turn it on

1. In **Settings**, enable the status page and set a title.
2. Mark each server and monitor you want shown as **public**.

## What visitors see

Which services are offline or down; for public servers the name, flag, OS and architecture, CPU, memory, disk, network speed, load, uptime and online state; for public monitors the name, up or down, 24h uptime, latency and recent results.

## What they never see

IP addresses, hostnames, monitor targets, notes, tokens, alert history, thresholds or settings.

Because thresholds are private, the public page does not flag servers that are over a limit.

The payload is cached for `SUAR_STATUS_CACHE_TTL` seconds (default 10) and dropped on any admin change. Names are public, so keep them neutral.
