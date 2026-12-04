# Rust Project Overrides

Template for a Rust repository. Copy this file into `.agent/rust/overrides.md`
in the consuming repository, replace every `<placeholder>`, and delete rows
that do not apply.

These rules take precedence over `.agent/rust/standard.md` for this repository,
provided they do not weaken security, correctness, or safety requirements
(including no-undefined-behaviour and `unsafe` review). Security, privacy,
correctness, and explicit task requirements still come first; see
`.agent/agent.md` precedence.

> Note: in this kit repository there is no Rust project, so nothing here is
> active until it is filled in inside a Rust repository.

## Runtime and dependencies

- Rust version (MSRV): <version> (`rust-version`, `rust-toolchain.toml`,
  `.rust-version`, CI; `rustc -V`)
- Edition: <2021 / 2024> (`Cargo.toml` `edition`)
- Toolchain: <stable / pinned; nightly only if project> (`rust-toolchain.toml`)
- Package manager: Cargo
- Targets: <target triples / host only>
- Workspace: <single crate / workspace members>
- Framework: <none / project framework + version> (not assumed; no new)
- Async runtime: <none / configured; not assumed>
- Database / ORM: <none / project + version; not assumed>
- Test framework: `cargo test` (+ <nextest / proptest> if configured)
- `unsafe` policy: <forbid / reviewed allowed> (no undefined behaviour always)
- `Cargo.lock`: <committed for applications / project policy>
- `no_std`: <no / core+alloc; targets>

## Commands

Fill in only commands that exist in this repository; report actual results;
never claim a command ran or passed unless it did. No invented `cargo` alias.

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo check --all-targets --all-features
cargo build --locked
cargo test --all-targets --all-features
cargo test --doc
cargo doc --no-deps
cargo audit
cargo deny check        # if configured
cargo build --release
rustc -V
cargo -V
```

## Project conventions

- `#![forbid(unsafe_code)]` where possible; `unsafe` minimal + `// SAFETY:`;
  **no undefined behaviour**; `unsafe` review; no `unsafe` to silence borrowck.
- `Result`/`Option`; `?`; no `unwrap()`/`expect()` on production/external
  input (proven-infallible + documented, or test/binary boundary, only);
  no panic for normal flow; `thiserror`/`anyhow` **if configured** (not invented).
- snake_case fns/vars/mods/files; CamelCase types/traits; SCREAMING_SNAKE
  consts; `cargo fmt` (rustfmt) + `cargo clippy`; no manual style.
- `std` preferred; no new crate/dependency without task + approval; no `*`;
  no unpinned `git`; `[patch]` reviewed; `Cargo.lock`; `cargo build --locked`.
- Secrets from environment/secret manager; nothing secret committed; no `.env`;
  `target/` ignored; no secrets in `Display`/`Debug`/logs; no `unsafe`.
- No framework/convention overrides unless listed; follow project; no invented
  crates/features/APIs; `cargo test` real; tests not weakened.

## Approved exceptions

| Rule | Exception | Reason | Owner | Review date |
|---|---|---|---|---|
| <rule> | <exception> | <reason> | <owner> | <date> |
