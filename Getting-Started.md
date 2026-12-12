# Getting Started

Goal: a working dashboard with one server, in about five minutes.

## 1. Requirements

- Linux on x86_64, aarch64 or armv7
- `ping` installed, only if you want ping monitors

## 2. Get the binary

```bash
ARCH=x86_64        # or aarch64, armv7
BASE=https://github.com/Zxce3/suar/releases/latest/download
curl -fsSLO "$BASE/suar-$ARCH" -O "$BASE/suar-$ARCH.sha256"
sha256sum -c "suar-$ARCH.sha256"
sudo install -m 0755 "suar-$ARCH" /usr/local/bin/suar
```

Optional, check build provenance: `gh attestation verify "suar-$ARCH" --repo Zxce3/suar`.

Or build it yourself (Rust 1.94 or newer): `cargo build --release`.

## 3. Create your admin account

```bash
suar install
```

You are asked for an email and a password (typed hidden, entered twice, at least 8 characters). The database is created in `./suar-data`.

There is no web installer on purpose. Nobody can claim a fresh instance from a browser.

## 4. Start it

```bash
suar serve
```

Open `http://127.0.0.1:8000` and sign in. The worker (monitors and alerts) runs inside the same process; there is nothing else to start.

## 5. Add your first server

1. Press **Add server** on the dashboard, type a name, create it.
2. Copy the command shown. The token appears **once**.
3. Run it as root on the server you want to watch:

```bash
curl -fsSL https://dash.example.com/install/agent.sh | sudo bash -s -- --token spk_...
```

The installer requires `https://`. For a local trial over plain HTTP add `--insecure`, or run the agent by hand:

```bash
SUAR_AGENT_TOKEN=spk_... suar agent --url=http://127.0.0.1:8000
```

The dialog waits and tells you when the server is online.

## What next

- [Deployment](Deployment): systemd and HTTPS.
- [Monitors](Monitors) and [Alerts and Notifications](Alerts-and-Notifications).
- [Public Status Page](Public-Status-Page), if you want one.
