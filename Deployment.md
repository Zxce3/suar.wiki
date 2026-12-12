# Deployment

Two things run: `suar serve` on the dashboard host, and `suar agent` on each monitored server.

## Dashboard as a service

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin suar
sudo install -d -o suar -g suar -m 0700 /var/lib/suar
sudo -u suar env SUAR_DATA_DIR=/var/lib/suar suar install
```

`/etc/systemd/system/suar.service`:

```ini
[Unit]
Description=Suar dashboard
After=network-online.target
Wants=network-online.target

[Service]
User=suar
Environment=SUAR_DATA_DIR=/var/lib/suar
# Behind nginx on the same machine:
Environment=SUAR_TRUSTED_PROXIES=127.0.0.1
ExecStart=/usr/local/bin/suar serve
Restart=always
RestartSec=5
StateDirectory=suar
StateDirectoryMode=0700
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
# Ping monitors need ICMP:
AmbientCapabilities=CAP_NET_RAW

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now suar
```

## HTTPS with nginx

Suar speaks plain HTTP on localhost; the proxy terminates TLS.

```nginx
server {
    listen 443 ssl;
    server_name status.example.com;
    ssl_certificate     /etc/letsencrypt/live/status.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/status.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host              $http_host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

`X-Forwarded-For` is only believed from addresses in `SUAR_TRUSTED_PROXIES`. Leave it unset behind a proxy and every visitor shares the proxy's address for the login limit. `X-Forwarded-Proto: https` is what marks the session cookie `Secure`.

## Upgrading

1. Replace `/usr/local/bin/suar` with the new binary.
2. `sudo systemctl restart suar` (pending database changes are applied at start).
3. Update agents: `curl -fsSL https://status.example.com/install/agent.sh | sudo bash -s -- --update`.

## Backups

Everything is in `SUAR_DATA_DIR`. Stop the service and copy the folder, or take a live copy:

```bash
sqlite3 /var/lib/suar/suar.db ".backup /root/suar-backup.db"
```

## Sizing

One history row per server per minute (about 1,440 a day), kept 7 days by default. Ten servers is roughly 100,000 rows. Old rows are pruned hourly.

## Checklist

- [ ] HTTPS on, port 8000 not exposed
- [ ] `SUAR_TRUSTED_PROXIES` set if behind a proxy
- [ ] agents installed with the installer
- [ ] a notification channel configured and tested
- [ ] backups scheduled
