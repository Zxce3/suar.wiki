# Security

One admin, agents that can only report for their own server, and visitors who only see the optional status page.

## Built in

| Area | Protection |
| --- | --- |
| First setup | CLI only, no web installer |
| Password | Argon2id; prompted hidden, never an argument |
| Login | Checks run one at a time; limited per address and per account |
| Sessions | Server-side; only a hash of the cookie id is stored; `HttpOnly`, `SameSite=Strict`, `Secure` behind HTTPS |
| CSRF | Per-session token; signed double-submit cookie on the login form |
| Browser | CSP with a per-request script nonce, `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy: same-origin` |
| Proxies | `X-Forwarded-For` believed only from trusted proxies |
| Agent tokens | Random; only SHA-256 stored |
| Remote control | None: no shell, no command execution |
| Files | Data folder 0700, database 0600 |
| Releases | SHA-256 checksums and build provenance attestations |

## What you must do

1. Serve it over HTTPS.
2. Set `SUAR_TRUSTED_PROXIES` to your proxy, and nothing wider.
3. Protect backups: they contain the password hash and notification secrets.
4. Rotate an agent token if that server is compromised.

## Known limits

- `curl … | sudo bash` runs a script from your dashboard as root. Read it first and only serve it over HTTPS.
- One admin, no roles.
- A compromised server can send fake numbers for itself.
- Monitors run from the dashboard host and can reach private networks.
- No outside security audit has been done. The code is vibecoded (see [The Rust Experiment](The-Rust-Experiment)); review it before trusting it with anything important.

## Reporting a vulnerability

Use the repository's Security tab (private advisory) if available; otherwise open an issue asking for a private contact, without details.
