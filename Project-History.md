# Project History

## Before Suar

[SIMPEDA](https://github.com/Zxce3/simpeda) began in 2023 as a single PHP status page and grew into a multi-server monitor on PocketBase. Its story is in [its wiki](https://github.com/Zxce3/simpeda/wiki/Project-History). Suar starts from SIMPEDA 3.2.0.

## December 2026: the rewrite

```mermaid
flowchart LR
    A["spec and plan"] --> B["core: config, SQLite, auth"]
    B --> C["web UI and API"]
    C --> D["agent, worker, installer"]
    D --> E["tests, CI, releases"]
    E --> F["own identity and UX pass"]
    F --> G["public repo and v0.1.0"]
```

| Stage | What happened |
| --- | --- |
| Spec | Behaviour, security rules and deliberate differences from PHP written down first |
| Core | Config, loose typing, schema, `install`, sessions, CSRF, rate limit |
| Port | Pages, API, notifications, agent, worker, installer |
| Proof | End-to-end test of the real binary, CI, static builds, attested releases |
| Look | [UI audit](https://github.com/Zxce3/suar/blob/master/docs/ui-audit.md), new identity, problems first, `suar passwd`, browser checks |
| Publish | Repository made public, v0.1.0 released |

Before and after screenshots are in [docs/ui](https://github.com/Zxce3/suar/tree/master/docs/ui). The details are in the [commit history](https://github.com/Zxce3/suar/commits/master), where each commit says why it was made.
