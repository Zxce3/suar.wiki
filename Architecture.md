# Architecture

## Pieces

```mermaid
flowchart LR
    subgraph servers["Your servers"]
        A1["suar agent"]
        A2["suar agent"]
    end
    subgraph host["Dashboard host: one process"]
        WEB["axum<br/>pages + JSON API"]
        W["worker task"]
        DB[("SQLite, WAL")]
    end
    U(["admin browser"])
    V(["visitors"])
    A1 & A2 -- "POST /api/agent/report" --> WEB
    U --> WEB
    V -. "/status" .-> WEB
    WEB <--> DB
    W <--> DB
    W -- "HTTP / TCP / ping" --> T["websites, ports, hosts"]
    W -- "alerts" --> N["Discord / Telegram / webhook"]
```

Built with [axum](https://github.com/tokio-rs/axum) and tokio, [sqlx](https://github.com/launchbadge/sqlx) with SQLite, [askama](https://github.com/askama-rs/askama) templates, rust-embed for CSS and JS, and reqwest with rustls.

## Request flow

1. Every response gets a CSP with a fresh nonce and the other security headers.
2. `/api/*` goes to the API; other paths go to pages, downloads and the installer.
3. Pages are shells. Browser JavaScript fetches `/api/*` and draws the UI; charts are inline SVG.

## Data flow

- **Metrics:** report, token hash lookup, update the live values; at most once a minute also insert a history row.
- **Monitors:** run the due ones side by side, store each result, update the fail streak.
- **Alerts:** compare state with the rules; open an event and notify, later resolve it and notify again.
- **Pruning:** hourly, in batches of 500 within a 30 s budget. Only resolved alerts are pruned.

## Data model

SQLite tables: `admin` (exactly one row), `secrets`, `sessions`, `login_failures`, `servers`, `metrics`, `monitors`, `monitor_results`, `alert_events`, `settings`. Deleting a server or monitor cascades to its history. The pool has one connection, so writes are serialised instead of failing on SQLite's single writer.

## Source layout

```
src/main.rs        CLI
src/web/           router, pages, API, downloads
src/agent/         /proc sampling and the report loop
src/worker.rs      monitors, alerts, pruning
src/auth.rs session.rs ratelimit.rs client_ip.rs
src/db.rs store.rs input.rs ingest.rs history.rs views.rs
src/notify.rs      Discord, Telegram, webhook
assets/            CSS, JavaScript, agent-install.sh
templates/         askama pages
migrations/        SQL
tests/             integration and end-to-end tests
```
