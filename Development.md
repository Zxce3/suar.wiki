# Development

```bash
git clone https://github.com/Zxce3/suar.git
cd suar
cargo test                  # includes the end-to-end run of the real binary
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo run -- install && cargo run -- serve
```

Needs Rust 1.94 or newer.

## Static builds

`scripts/dist.sh` writes x86_64, aarch64 and armv7 binaries and checksums to `dist/`. It needs [zig](https://ziglang.org), `cargo install cargo-zigbuild` and the three musl targets (`rustup target add ...`).

## UI tools

Developer machine only (Node and Chrome); the build does not need them.

```bash
scripts/ui/run.sh shots docs/ui/after      # screenshots, console and CSP errors
scripts/ui/run.sh node scripts/ui/check.mjs   # behaviour and accessibility; COUNT=50 for many servers
```

## Code rules

- No inline event handlers; the CSP blocks them. Scripts need the nonce.
- Keep the API and agent report compatible.
- The public payload must not gain anything private.
- Never collect process lists, command lines or logs.
- Schema changes go in a new file in `migrations/`.

## Commits

Conventional commit messages (`feat:`, `fix:`, `docs:`…), one logical change each, with a body saying why, signed off (`git commit -s`).

## Releases

Pushing a `v*` tag builds the binaries with checksums and provenance attestations and opens a **draft** release. Publish it when ready. CI actions are pinned to commit hashes and Dependabot keeps them and the crates current.
