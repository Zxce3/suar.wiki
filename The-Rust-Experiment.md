# The Rust Experiment

## Why this project exists

We wanted to experiment with Rust, and to document what came of it. Rewriting [SIMPEDA](https://github.com/Zxce3/simpeda) was a good subject: it is small, we already knew how it should behave, and it has a bit of everything (HTTP server, database, background worker, Linux system metrics, security, a web UI).

Suar is **vibecoded**: written with an AI coding agent from our goals and requirements. Read this page as notes from that experiment, not as advice from Rust experts.

## The rules of the experiment

- One static binary with everything in it.
- Keep SIMPEDA's behaviour: where the spec is silent, the PHP behaviour is the specification.
- Same API, so existing agents keep working.
- Secure by default: no web installer, hidden password prompt, CSRF, strict CSP, login rate limit.
- No Node build step and no CDN.
- Monitoring only, no remote shell.

The full text is in [docs/spec.md](https://github.com/Zxce3/suar/blob/master/docs/spec.md) and the task breakdown in [docs/plan.md](https://github.com/Zxce3/suar/blob/master/docs/plan.md).

## What changed from PHP to Rust

| Topic | SIMPEDA (PHP) | Suar (Rust) |
| --- | --- | --- |
| Shipping | `index.php` + PHP + downloaded PocketBase | one static musl binary |
| Database | PocketBase process over HTTP | SQLite inside the process (sqlx) |
| Background work | separate `worker` command | a tokio task inside `serve` |
| Agent machine needs | PHP 8.2+ | curl and CA certificates, only for installing |
| Password reset | PocketBase CLI | `suar passwd` |
| Login rate limit | left to the web server | built in |

## Things we ran into

- **PHP's loose typing is part of the API.** To accept what the old app accepted (numeric strings, `"0"` as false, whole numbers without a fraction) Suar needed its own module, `loose.rs`.
- **Differences found by porting.** A failed notification with no HTTP response was counted as delivered in PHP; unknown ids on delete answered 500. Suar changes these on purpose and lists them in the spec.
- **TLS providers.** The first choice, rustls with `ring`, was marked deprecated; we switched to the default `aws-lc-rs`.
- **Static cross builds.** `cargo-zigbuild` builds all three musl targets from one machine.
- **SQLite has one writer.** A pool of one connection serialises writes instead of returning "database is locked".
- **Argon2 uses memory on purpose.** Login checks run one at a time, which bounds it and stops races around the rate limit.
- **Redesigns drop features.** The UI rework silently lost the monitor response time chart; it was restored afterwards.
- **Brittle tests rot quietly.** A page test recognised the server page by a function name that later appeared on two pages, and it failed until noticed.

## Where it ended up

- v0.1.0: about 6.1 MB (x86_64), 5.5 MB (aarch64), 5.2 MB (armv7).
- Roughly 5,400 lines of Rust in `src/` and `tests/`, plus CSS and JavaScript.
- CI runs rustfmt, clippy with warnings denied, the tests and static builds.

## What is not proven

- ARM binaries have not been run on ARM hardware.
- The UI was checked in Chrome only, and without a screen reader.
- No performance comparison with SIMPEDA was measured.
- No outside security review.

## Ideas for next experiments

These are open ideas, not promises: run the ARM builds on real hardware, measure memory and CPU against SIMPEDA, and flag over-limit servers on the public page without revealing thresholds.
