---
applies_to:
  - Rust
audience:
  - developers
  - reviewers
  - AI coding assistants
document_id: rust-engineering-standard
document_title: Rust Engineering Standard
language: en
normative_keywords:
  MAY: optional practice
  MUST: mandatory requirement
  MUST_NOT: prohibited practice
  SHOULD: recommended practice; deviations require justification
  SHOULD_NOT: discouraged practice; deviations require justification
status: baseline
version: 1.0.0
---

# Rust Engineering Standard

## 1. Scope and precedence

This standard applies to Rust code in repositories governed by
`.agent/agent.md`.

It is a language-specific implementation of `.agent/basic-standard.md`.

Rust-language rules in section 3 apply to **all Rust code**. No specific
framework, async runtime, or database/ORM is assumed; project sections are
conditional and MUST NOT introduce a framework or crate unless already present
or explicitly approved. Rust is a systems language; **no undefined behaviour
(UB) is acceptable**; `unsafe` is minimized (section 17).

When rules conflict, apply this precedence:

1. Security, privacy, correctness, and explicit task requirements.
2. Repository-specific instructions and `.agent/rust/overrides.md`.
3. This Rust standard.
4. `.agent/basic-standard.md`.

Do not change an established project convention merely to satisfy this
standard. If a deviation is necessary, explain it in the completion report.

## 2. Project discovery

Before changing Rust code, inspect:

1. `Cargo.toml` / `Cargo.lock`: package name, `version`, `edition`, `rust-version`
   (MSRV), `[workspace]`, `members`, `[features]`, `[dependencies]` /
   `[dev-dependencies]` / `[build-dependencies]`, `[lints]`, `[[bin]]`, `[lib]`,
   `[profile]`, `targets`, `[package.metadata]`.
2. Toolchain: `rust-toolchain.toml`, `.rust-version`, installed `rustc`/`cargo`
   (`rustc -V`, `cargo -V`); stable vs. nightly; `rustup`.
3. `.cargo/config.toml`, `build.rs`, `build/`, `src/`, `tests/`, `examples/`,
   `benches/`, `target/`.
4. Existing architecture, modules, naming conventions, public API shape,
   `pub`/`pub(crate)`, `clippy`/`rustfmt` config (`clippy.toml`, `rustfmt.toml`,
   `.rustfmt.toml`), `deny`/`warn` lints, `#![forbid(unsafe_code)]`.
5. Existing test framework and commands: `cargo test`, `cargo nextest`,
   `cargo test --doc`, `cargo test --all-features`, `cargo bench`; unit +
   integration + doc tests; `proptest`/`quickcheck` **if configured**.
6. Formatter/linter/static analysis/security/CI: `cargo fmt`, `cargo clippy`,
   `cargo check`, `cargo build`, `cargo doc`, `cargo audit`, `cargo deny`,
   `cargo vet`, `cargo about`, `cargo deny check`, CI; `Miri`; `cargo udeps`;
   `cargo outdated`; `cargo llvm-cov`; `cargo tarpaulin`; **not assumed**.
7. `unsafe` usage; FFI; `no_std`; `alloc`; targets; `Send`/`Sync`.
8. Supported `cargo` features; `rust-version`; `edition`; `keywords`/`categories`
   for published crates; `license`; `repository`; `readme`.

Do not upgrade Rust, MSRV, edition, crates, or infrastructure as part of an
unrelated task.

Do not assume a crate, `cargo` feature, `rustc` feature, environment variable,
OS, or API is available without evidence from the repository. Prefer `std`;
adding a dependency requires task requirement + approval (`.agent/git.md`).

## 3. Rust language standards

### 3.1 Version compatibility, edition, MSRV

- MUST use syntax supported by project's minimum Rust (`rust-version` MSRV,
  `rust-toolchain.toml`, `.rust-version`, `edition`).
- MUST NOT use nightly-only features, `RUSTC_BOOTSTRAP`, or unstable APIs
  unless project explicitly uses nightly.
- SHOULD use modern, clear features supported by MSRV; choose `edition`
  `2021`/`2024` per project; `cargo fix --edition`.
- MUST avoid deprecated language/std items; check `cargo check` warnings;
  `#[deprecated]`.
- MUST NOT rely on `std`/crate APIs without evidence in locked versions.
- `no_std` only if project; `core`/`alloc`; `#[cfg(feature = "std")]`.

### 3.2 Files, modules, crates

- MUST use snake_case file names + module names; `.rs`.
- `src/`, `src/lib.rs`, `src/main.rs`, `src/bin/`, `mod`, `pub`, `pub(crate)`,
  `pub(super)`, `pub(in path)`, `use`, `crate`, `self`, `super`, `extern crate`.
- Crate package name hyphenated + lib name underscore; one primary type per
  module where practical; `mod.rs` vs `name.rs` per project convention.
- 2018+ module system; no manual `include!`; `build.rs` reviewed; generated
  code in `OUT_DIR`, not committed unless project requires.
- `#[cfg(test)]`, `#[cfg(feature=...)]`, `#[cfg(target_os=...)]`, `#[cfg(doc)]`
  reviewed; no `#[allow]` without justification.

### 3.3 Naming

- **snake_case**: functions, methods, variables, modules, files, crates (lib),
  lifetimes `'a`, macro names; type parameters single `T`/`E`... conventional.
- **CamelCase**: types, traits, structs, enums, enum variants `Variant`,
  `Self`, `Type`, `Item`, `Error`, `Ok`/`Err`... constructors.
- **SCREAMING_SNAKE_CASE**: `const`, `static`.
- Crate package hyphen; library underscore; `#[cfg]`...
- Clear intention-revealing domain names; no `data`, `temp`, `foo`, `flag`,
  `manager`, `utils`, `x`, `handle`, `process`, `do_stuff`.
- Functions verbs; predicates `is_`, `has_`, `can_`, `should_`, `try_`;
  conversions `to_`, `into_`, `as_`, `from_`; constructors `new`, `with_`,
  `from_`, `default`; `From`/`TryFrom`; getters no `get_` (Rust convention:
  `name()`); setters `set_`; iterator `iter`, `iter_mut`, `into_iter`.
- `Option`/`Result` naming; `ok`,`err`; no misleading.

### 3.4 Formatting

- MUST follow repository formatter; default `cargo fmt` / `rustfmt`;
  `cargo fmt --check`; `rustfmt.toml`/`.rustfmt.toml`.
- 4-space indent; `;`; `fn` `{`; `match`, `=>`, `,`; no trailing whitespace;
  `cargo fmt`; `clippy`; `#[rustfmt::skip]` reviewed; no manual conflicting.
- `clippy::all`, `clippy::pedantic`/`nursery`/`restriction` **if configured**;
  `cargo clippy --all-targets --all-features -- -D warnings`; `#[allow(clippy::...)]
  `with justification; `#[expect]`...; no silencing real issues; `#[deny]`...
  `missing_docs`, `unsafe_code`, `unused`, `clippy`...
- Formatting changes that modify files MUST be reviewed before committing.

### 3.5 Types, data, contracts

- Strong static types; `struct`, `enum`, `Option`, `Result`, `bool`, unit `()`, never `!`, `tuple`, `array`, `slice`, `Vec`, `String`, `&str`, `Box`,
  `Rc`, `Arc`, `Cow`, `Cell`, `RefCell`, no `null`.
- `Option` for absence; `Result<T,E>` for fallible; no sentinel; no ambiguous
  empty/zero/default; `Default`, `From`, `TryFrom`, `Into`, `AsRef`, `Borrow`,
  `ToOwned`, `Clone`, `Copy`, `FromStr`, `Display`, `Debug`, `PartialEq`, `Eq`,
  `Hash`, `Ord`, `PartialOrd`, `Send`, `Sync`.
- Newtypes for invariants (`struct UserId(u64)`); `enum` state; `PhantomData`;
  sealed traits; `#[non_exhaustive]`; `#[must_use]`; `#[repr]`...
- MUST NOT trust external input; validate at boundaries; `TryFrom`, `FromStr`,
  `serde` `deny_unknown_fields` **if**, no `unsafe` cast; `char`, `String`
  UTF-8; no `unwrap`.
- Strongest practical types; no `dyn Any`/`Box<dyn Error>` overuse; no
  `mem::transmute`; `TypeId` reviewed.
- Public API semver; `pub` minimal; docs `///`, `#![deny(missing_docs)]`
  **if**.

### 3.6 Methods, functions, control flow

- `fn`, `impl`, `trait`, `where`, `impl Trait`, `dyn Trait`, `async`, `const
  fn`, `unsafe fn`, `extern fn`, `macro_rules!`, `macro` `proc_macro` reviewed.
- Small, single responsibility; avoid deep nesting; guard clauses; `if`/`else`,
  `match`, `let else`, `if let`, `while let`, `for`, `loop`, `break`, `continue`,
  `return`, `?`, `try`, `unwrap_or`, `ok_or`, `and_then`, `map`, `filter`,
  `flat_map`, `collect`, `Iterator`, `IntoIterator`, `DoubleEndedIterator`,
  `ExactSizeIterator`, `Extend`, `FromIterator`, `cloned`, `copied`.
- `&self`, `&mut self`, `self`, no hidden side effects; prefer explicit args;
  no global mutable; `static mut` **no**; `thread_local!` reviewed; `OnceLock`,
  `LazyLock`, `OnceCell`, `AtomicX`, `Mutex`, `RwLock`, `Arc`, `Rc` deliberate.
- `match` exhaustive; no `unreachable!` on reachable; `todo!`, `unimplemented!`
  not committed; `unreachable_unchecked` **unsafe** no.
- `panic!`, `unwrap`, `expect`, `assert!`, `unreachable!`, `unimplemented!`,
  `todo!` reviewed; **no exceptions for control flow**; use `Result`.
- `catch_unwind` at boundary reviewed; panic strategy `unwind`/`abort`; no
  relying on poisoned `Mutex` unchecked.
- `clippy`; no `unsafe`; no `mem::forget`, `ManuallyDrop`, `transmute`,
  `ptr::*`, `UnsafeCell`, `addr_of!`, `read`/`write` raw without proof.

### 3.7 Ownership, borrowing & lifetimes

- Rust ownership; **no UB**; safe code by default.
- Move semantics; `Copy` vs `Clone`; borrow `&T` / `&mut T`; aliasing rules:
  either many `&T` or one `&mut T`, not both; lifetime `'a`, `'static`,
  elision, `for<'a>`, `HRTB`, `where`; `Self`.
- MUST NOT `clone` blindly; MUST NOT `unsafe` to silence borrow checker; no
  `mem::forget`; `Drop`; `Cow`; `Box::leak` reviewed; `Box::pin`, `Pin`,
  `Unpin`, `PhantomPinned`; `Arc` + `Mutex`/`RwLock`; no `Rc` across threads;
  `Send` + `Sync`; no data races; `std::sync`, `std::thread`, channels
  `mpsc`, atomics `Ordering`, `crossbeam` **if**; no `Rc<RefCell>` across
  threads; `Mutex` poisoning; no `&mut` alias.
- `unsafe` only section 17; no `unsafe` in safe API; no UB.

### 3.8 Error handling, `Result`, `Option`, panics

- `Result<T,E>`, `Option<T>`; `?`; no silently swallowing; `match`/`if let`;
  `map`, `and_then`, `or_else`, `map_err`, `unwrap_or`, `unwrap_or_else`,
  `unwrap_or_default`, `ok_or`, `ok_or_else`, `ok`, `err`, `flatten`,
  `transpose`, `combine`, `zip`, `inspect`, `context`.
- `unwrap`/`expect` only proven-infallible + documented or test/binary
  boundary; **no `unwrap()` on external input**; no `expect` hiding bug;
  `#[track_caller]`; no `unwrap_unchecked` (unsafe); `expect` message.
- `panic!` only truly unrecoverable/bug; no panic for normal domain; `Result`
  for expected; `Option` for absence; `panic=abort`/`unwind`; `catch_unwind`
  boundary; no exposing internals/SQL/paths to users; `Display` safe; no
  secrets in errors; `thiserror`/`anyhow` **if project** (not invented).
- Specific error types; `#[non_exhaustive]`; `From`; `Box<dyn std::error::
  Error>`; `io::Error`, `fmt::Error`, `Parse*`, `TryFrom*`; `serde` errors
  **if**; `Result` alias; `#[must_use]`.
- `Mutex::lock`, `RwLock`, `OnceLock` poisoning `Result`; `PoisonError`;
  `recv`, `try_recv`; `JoinHandle::join` `Result`.
- `Result` in `main` (`fn main() -> Result<(), E>`, `Termination`, `ExitCode`).

### 3.9 Concurrency & async

- `Send`, `Sync`, `Unpin`, `UnwindSafe`; no data races; `Arc<Mutex>`,
  `Arc<RwLock>`, `Arc<atomic>`, `Mutex`, `RwLock`, `Condvar`, `Barrier`,
  `Once`, `OnceLock`, `LazyLock`, `OnceCell`, `thread_local`, `std::sync::
  mpsc`, `crossbeam` **if**, atomics `Ordering::{Relaxed,Acquire,Release,
  AcqRel,SeqCst}` deliberate; `std::thread`, `scope`, `spawn`, `join`, `park`.
- `async`/`await`, `Future`, `Poll`, `Context`, `Waker`, `Pin`, `FusedFuture`,
  `Stream`, `Sink`, `AsyncRead`, `AsyncWrite`, `FutureExt`, `Box::pin`; **no
  async runtime assumed** (`tokio`/`async-std`/`smol`/`futures` **if
  configured**); no blocking in async; `spawn`, `select`, cancellation
  safety; no `Send` issues; no `Rc` in async across `.await`; no UB.
- No `static mut`; no `unsafe` for concurrency; `Send`/`Sync` soundness.

### 3.10 unsafe code (see §17)

- `#![forbid(unsafe_code)]` **where possible**; **no UB ever**; `unsafe`
  minimal + reviewed + documented `// SAFETY:`; soundness; no `unsafe` to
  silence safe borrow/type errors; `unsafe fn`, `unsafe trait`, `unsafe impl`,
  `unsafe {}`, `UnsafeCell`, `MaybeUninit`, `raw`, `transmute`, `ptr`, FFI,
  `extern`, `#[no_mangle]`, `#[repr(C)]`, `Miri`, `cargo audit`; see §17.

## 4. Crate, workspace & module organisation

- `cargo`; `Cargo.toml`; `[package]`, `[workspace]`, `members`, `exclude`,
  `resolver`, `[features]`, `[dependencies]`, `[dev-dependencies]`,
  `[build-dependencies]`, `[target.*]`, `[profile]`, `[lints]`, `[[bin]]`,
  `[lib]`.
- `src/`, `src/lib.rs`, `src/main.rs`, `src/bin/`, `src/module.rs` /
  `src/module/`, `tests/`, `examples/`, `benches/`, `build.rs`, `target/`.
- **No framework assumed.** `std`; no web/db framework unless present +
  project conventions; don't create layers; prefer `lib.rs` + bins; minimal
  public API; `pub(crate)`, `pub(super)`, `pub(in)`, re-export `pub use`.
- `cargo` workspace for multi-crate; shared workspace deps; no circular;
  `[workspace.dependencies]`, `[workspace.lints]`, `[workspace.package]`.
- No unrelated generated/build artifacts committed; `target/` ignored;
  `.gitignore`; `Cargo.lock` policy §12; no `*`.
- `edition`, `rust-version`, `rust-toolchain.toml`, `cargo fmt`, `clippy`,
  `cargo test`, `cargo check`, `cargo build`, `cargo doc`, `cargo run`.
- `cargo new`, `cargo init`, `cargo add` **not** used to add unapproved deps.

## 5. Public API & boundaries

- Minimal `pub`; documented `///`; `#[must_use]`, `#[non_exhaustive]`;
  `#[deprecated]`; semver; `cargo semver-checks` **if configured**; no
  breaking change incidental.
- `From`/`TryFrom`, `Into`, `AsRef`, `Borrow`, `Clone`, `Copy`, `Default`,
  `Display`, `Debug`, `PartialEq`, `Eq`, `Hash`, `Ord`, `FromStr`, `ToString`,
  `Serialize`/`Deserialize` **if**, `Send`/`Sync`.
- No `unwrap`/`panic` in library API for normal; `Result`; no `unsafe`
  required by safe API; no UB; no exposing `&mut` internals unsoundly; no
  leaking `unsafe`.
- **FFI**: `extern "C"`, `#[repr(C)]`, `#[no_mangle]`, `c"..."`, `c_void`,
  `c_int`, `CString`, `CStr`, `OsStr`, `Path`, null checks, no UB, panic across
  FFI `catch_unwind`, safe wrapper around unsafe core; `cbindgen`/`bindgen`
  **if configured**; `unsafe` minimal §17. No invented ABI; no secrets.
- `no_std`, `alloc`, `core`, `extern crate`, `#[cfg]`, `crate-type`, `cdylib`,
  `staticlib`, `rlib`, `proc-macro`, `build.rs` reviewed.
- Boundary validation + `TryFrom`; no trusting `pub` input; `#[serde]`
  `deny_unknown_fields`; no secrets; no `Debug` leaking secrets (redact);
  no exposing internals in `Display`/`Debug` user output.

## 6. Types, data & serialization

- `struct`, `enum`, `Option`, `Result`, `Box`, `Vec`, `String`, `HashMap`,
  `BTreeMap`, `HashSet`, `BTreeSet`, `VecDeque`, `BinaryHeap`, `LinkedList`,
  `slice`, `array`, `Range`, `char`, `bool`, numeric; `From`/`TryFrom`;
  newtypes; `#[derive]`; `#[repr]`.
- `serde` **only if project** (`Serialize`, `Deserialize`, `rename`, `default`,
  `skip`, `deny_unknown_fields`, `alias`, `flatten`, `tag`, `untagged`,
  `borrow`, `transparent`, `with`, `deserialize_with`, `serialize_with`);
  `serde_json`, `toml`, `csv`, `bincode`, `postcard`, `rmp` **if**; not
  invented; no `unsafe`.
- Validate external data; `TryFrom`; `FromStr`; no trusting; no `unwrap`;
  `serde(deny_unknown_fields)`; no secrets serialized; `#[serde(skip)]`
  secrets; no exposing `Debug` secrets; `redact`.
- `Display`, `Debug`, `PartialEq`, `Eq`, `Hash`, `Ord`, `Copy`, `Clone`,
  `Default`, `Send`, `Sync`, `PhantomData`, `Cow`, `MaybeUninit`, `Cell`,
  `RefCell`, `OnceCell`, `OnceLock`, `AtomicX` deliberate; no UB; no
  `unsafe` casts; no `mem::transmute`.
- `str` UTF-8; `String::from_utf8` `Result`; `char`; `OsString`; `Path`;
  `PathBuf`; `Cow`; `Arc<str>`, `Rc<str>`, `Box<str>`; no `unsafe`.
- No persistence/DB assumed; `sqlx`, `diesel`, `sea-orm`, `rusqlite`, `tokio
  -postgres`, `mongodb`, `redis`, `sqlx::query!`, `sqlx::query_as!`,
  `sqlx::migrate!`, `diesel_migrations`, `refinery`, `sqlx::PgPool` **if
  project** (§8/§12 not invented). No SQL injection; parameterized queries
  **if** DB; no raw SQL interpolation; no secrets; no `unwrap`.

## 7. Error handling & panic policy

- `Result`, `Option`, `?`; no silent; no `unwrap` prod; no panic normal;
  `expect` doc; `thiserror`/`anyhow` **if**; custom error; `Display` safe;
  no internals; no secrets; `#[non_exhaustive]`; `From`; `Result` in `main`.
- `PanicInfo`, `set_hook`, `catch_unwind`, `panic::AssertUnwindSafe`, panic
  across FFI `catch_unwind`, `panic=abort`, `panic=unwind`, `UnwindSafe`;
  `Mutex` poisoning; `mpsc` `SendError`, `RecvError`, `JoinError`, `try_lock`.
- Distinguish validation vs domain vs system; boundary; no exposing;
  `std::io::Error`, `io::ErrorKind`, `Parse*`, `TryFrom*`, `FromUtf8Error`,
  `FromUtf16Error`, `TryReserveError`, `LockResult`, `PoisonError`, `fmt::Error`.
- No `panic!`, `todo!`, `unimplemented!`, `unreachable!`, `unreachable_unchecked`
  committed unless invariant proven + documented; no UB.

## 8. Domain logic & services

- Small structs + `impl`; clear `Result`; no business in `main`/CLI/FFI;
  separation `core` domain vs I/O; pure functions where possible; no hidden
  side effects; no globals; no `unsafe`.
- **No framework assumed.** Service = plain `struct` + method(s) or `fn`;
  `new`, `from_*`, `with_*`; `&self`, `&mut self`, `self`; `Result`; `Arc`
  shared; no `unwrap`; no raw external; validate; no secrets; no invented gems.
- Transactions/partial failure if DB **if project**; idempotent where relevant;
  no external side effects hidden; no invented DB APIs; no raw SQL; parameterized.
- No `unsafe`; no UB; no panic normal; `Result`; no duplicated business rules.

## 9. FFI & interoperability

- `extern "C"`, `extern "system"`, `c"..."`, `CString`, `CStr`, `c_void`,
  `c_int`, `c_char`, `c_uchar`, `c_long`, `NonNull`, `*const T`, `*mut T`;
  `#[repr(C)]`, `#[repr(transparent)]`, `#[no_mangle]`, `#[link]`, `#[link_name]`,
  `extern fn`, `unsafe extern`, `catch_unwind`, `AbortUnwindSafe`; **no UB**;
  no panic across FFI; no `unwind` into C; `catch_unwind`; no secrets; no
  assuming ABI; no `transmute`; `bindgen`/`cbindgen` **if**; safe wrapper;
  `unsafe` minimal + `// SAFETY:` §17; `no_std`; not invented.
- Rust-to-Rust `extern "Rust"`, `abi`, `link`, `crate-type`, `cdylib`,
  `staticlib`, `proc-macro`, `build.rs`, `links`; `cargo`; no UB.

## 10. Concurrency & async (details)

- `std::thread`, `std::sync`, `Arc`, `Mutex`, `RwLock`, `Condvar`, `OnceLock`,
  `LazyLock`, `Once`, `Barrier`, `mpsc`, `crossbeam` **if**, atomics
  `Ordering`; `Send`, `Sync`, `UnwindSafe`; no data races; no `static mut`;
  no `Rc`/`RefCell` across threads; no `unsafe`.
- `async`, `await`, `Future`, `Stream`, `Pin`, `Send`, `FutureExt`, `Sink`,
  `select`, `join`, `spawn`, `cancellation`, `Send`, no blocking, no
  assumed runtime; `futures`, `tokio`, `async-std` **if**; `#![forbid(unsafe_code)]`;
  no UB; no `Rc` across `.await`.
- **No invented crates**; check `Cargo.toml`.

## 11. Security

### 11.1 Input & output safety

- Validate all external input; `TryFrom`, `FromStr`, no `unwrap`; no trusting;
  bound; no injection; Rust memory safety reduces UB but **not** logic/secret/
  DoS; no `unsafe`.
- **SQL injection** if DB: parameterized (`sqlx`, `diesel`, etc. **if**), no
  string interpolation; no `format!` into SQL; `query!`; no raw `execute`
  untrusted; no `unwrap`. Not assume DB.
- No secrets; no exposing in `Display`/`Debug`/error/log; no `Debug` secrets;
  redact; no `.env` committed; `dotenvy` **if** + no committed real; `std::env`
  validated; `RUST_LOG` safe.
- No `unsafe`; **no UB**; no `transmute`, `mem::forget`, `ManuallyDrop`,
  `read`/`write` raw unproven, `addr_of!` unproven, `UnsafeCell` misuse,
  `unsafe` to bypass borrowck/type checks; no `eval` (n/a); no `panic` UB;
  no `unreachable_unchecked`; no `Box::leak` UB.
- FFI no UB; `catch_unwind`; no panic across `extern "C"`; `CString` valid;
  no `CStr::from_ptr` invalid; no `from_utf8_unchecked`; `String::from_utf8`
  `Result`.
- `Display`, error safe; no internal; no `SQL`/paths; no `unwrap` user; no
  `expect` hiding; no `panic!` user-controlled.

### 11.2 Authentication & authorization

- Project mechanism; **not assumed**; no custom broken crypto; `BCrypt`/`Argon2`
  **if**; no `unsafe`; no plaintext; `subtle::ConstantTimeEq`/`ring`/`rustls`
  **if**; no invented; `RUSTSEC`.
- Authn + authz server-side; least privilege; scope; no trusting client; no
  hardcoded secrets; `RUSTSEC`; `cargo audit`; `cargo deny`; `cargo vet`;
  `RUSTC_BOOTSTRAP` no; no `unsafe`.
- `rustls`, `openssl`, `ring`, `sodiumoxide`, `RustCrypto` **if**; approved
  crypto; TLS; no disabling; no `dangerous` without review; `RUSTFLAGS`; no
  secrets in binary/config; `RUSTSEC`.

### 11.3 Secrets & sensitive data

- **MUST NOT commit** secrets, `.env`, keys, `target/`, `Cargo.lock` secrets,
  `config` secrets, `RUST_LOG` secrets; `RUSTSEC`; `cargo audit`; `cargo deny`;
  `.gitignore`; `config` env; `std::env` no logging secrets; `RUSTFLAGS`; no
  `unsafe`; synthetic test data; no `Debug` secrets; redact; no real PII.
- `RUSTSEC`, `cargo audit`, `cargo deny check`, `cargo vet`, `cargo about`,
  `cargo crev`, `cargo supply-chain` **if**; no unpinned `git` deps; `Cargo.
  lock` §12; `cargo install --locked`, `--frozen`, `--offline`, `CARGO_HOME`
  secure; `RUSTUP_HOME`; no secrets in `build.rs`, `build.rs` env, `CARGO_*`
  logs, `cargo` output.

### 11.4 Dependencies

- `cargo audit`, `RUSTSEC`, `cargo deny`, `cargo vet`, `cargo outdated`,
  `cargo udeps`, `cargo about`, `cargo crev`, `cargo supply-chain`,
  `cargo install --locked`; no unreviewed; `Gemfile`...no; `Cargo.lock` §12;
  `#![forbid(unsafe_code)]`; no `unsafe`; `cargo clippy`; `cargo fmt`.
- No inventing crates; check `Cargo.toml`; `cargo` features; `default-features
  =false`, `optional`, no `*`, `git`+`branch` reviewed + locked, `rev`, `tag`,
  `path`, `[patch]`, `[replace]`, `[source]`; `vendor`; `--offline`,`--frozen`;
  `RUSTFLAGS`, `CARGO_*`, `RUSTC_*`, `RUSTUP_*`; no secrets.
- `unsafe` crates reviewed; `cargo audit` `unsafe`...; `RustCrypto`, `rustls`,
  `ring`, `aws-lc-rs`, `subtle`, `zeroize`, `secrecy`, `hmac`, `sha2`,
  `blake3`, `argon2`, `bcrypt`, `pbkdf2`, `aes`, `chacha20poly1305`, `rsa`,
  `ed25519`, `x25519`, `rand` secure RNG (`rng`/`thread_rng` per version; `OsRng`/`SysRng`), `getrandom`
  **if** + project + approved; no invented; no hand-rolled crypto; `RUSTSEC`;
  `zeroize` secrets; no `unsafe`; `rand` secure `OsRng`/`SysRng` **if** + project + approved; no invented; no hand-rolled crypto.

## 12. Dependencies & Cargo

- **Cargo.** `Cargo.toml`, `Cargo.lock`, `[dependencies]`, `[dev-
  dependencies]`, `[build-dependencies]`, `[workspace.dependencies]`, `[patch]`,
  `[replace]`, `[source]`, `[target]`, `optional`, `default-features`, `features`,
  `version`, `=`, `~`, `^`, `*`, no `*`, `path`, `git`, `rev`, `tag`, `branch`,
  `registry`, `vendor`.
- **Commit `Cargo.lock` for applications/binaries**; reproducible `cargo build
  --locked`, `--frozen`, `cargo install --locked`, `CARGO_NET_OFFLINE`, `--offline`.
- `cargo update` reviewed; no blanket; `cargo outdated`; `cargo audit`;
  `cargo deny`; `cargo vet`; `cargo udeps`; no unreviewed/unpinned `git`;
  no secrets; `cargo install`, `cargo add`, `cargo remove`, `cargo update` not
  for unapproved; no new dependency without task + approval (`.agent/git.md`).
- `cargo check`, `cargo build`, `cargo test`, `cargo fmt`, `cargo clippy`,
  `cargo doc`, `cargo run`, `cargo bench`, `cargo publish`, `cargo package`,
  `cargo yank`; `cargo test --all-features`, `--no-default-features`,
  `--all-targets`, `--doc`, `cargo nextest` **if**; `cargo metadata`.
- `rust-version`, `edition`, `rust-toolchain.toml`, `.cargo/config.toml`,
  `CARGO_HOME`, `RUSTUP_HOME`, `CARGO_TARGET_DIR`, `RUSTFLAGS`, `RUSTDOCFLAGS`,
  `CARGO_*`, `RUSTC_*`, `RUSTUP_*`, `RUST_BACKTRACE`, `RUST_LOG`; no secrets
  committed; `RUST_BACKTRACE=1`; `panic=abort`, `panic=unwind`;
  `RUSTC_BOOTSTRAP` no; `nightly` no unless project.
- No generated `target/` committed; no `Cargo.lock`... (apps commit; libs
  project policy); no `path` local in committed lock unintended; `cargo verify-project`.
- `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`, `cargo
  audit`, `cargo deny check`, `cargo build --locked` before commit (`.agent/git.md`).

## 13. Performance & memory

- `Vec`, slice, `Box`, no unnecessary `clone`; `&`, `&mut`; `Cow`; `Arc`;
  `Rc`; `Cell`/`RefCell`; `Mutex`; `RwLock`; `Rayon` **if**; no global
  allocator unless project; `#[global_allocator]` reviewed.
- Iterators; `collect`; no quadratic; no `unwrap` perf; no `clone` hot; no
  `format!` hot; `SmallVec`, `arrayvec`, `bytes`, `bstr`, `CompactString`,
  `memchr`, `regex`, `regex::Regex::new` cache (not re-create) **if**;
  not invented; `cargo bench`, `criterion` **if**; `hyperfine`; profile before
  optimize; no speculative; no `unsafe` for perf without proof + `Miri`;
  `#[inline]`, `#[cold]`, `#[repr]`, `#[target_feature]` **unsafe reviewed**;
  `PGO`, `LTO`, `codegen-units`, `opt-level`, `panic`, `strip` profile
  **if**; no invented; memory leaks; `Drop`; `mem::forget` no; no `Box::leak`.
- No `unsafe`; no UB; no `transmute`; no `unwrap`; `alloc`; `no_std`;
  `Rc` vs `Arc`; `Mutex` vs `RwLock`; `AtomicX`; `Ordering`; `Send`/`Sync`.
- `async` performance; no blocking; no `Send` bottleneck; no `clone` Future;
  `Pin`; `FusedFuture`; no `unsafe`; `memory profiler`, `valgrind`, `heaptrack`
  **if**; `cargo flamegraph` **if**; not invented.

## 14. Testing

- `#[cfg(test)]`, `#[test]`, `cargo test`, `cargo test --doc`, `tests/`
  integration, `examples/`, `benches/`, `cargo nextest` **if**; no weakening/
  deleting/skipping; `#[ignore]` reviewed; no `unwrap` in test panic hiding
  real (ok in test but meaningful asserts); `assert!`, `assert_eq!`,
  `assert_ne!`, `assert!(matches!(...))`, `matches!`, `#[should_panic]`,
  `#[should_panic(expected=...)]`, `matches!` + `assert!` (no `assert_matches!`; it is unstable), `panic`; `Debug`, `PartialEq`.
- Unit + integration + **doc tests**; `///`-doc examples (`rust` fenced blocks)
  are compiled + run by `cargo test --doc`; `no_run`, `ignore`, `text`; doc test
  no invented API.
- MUST add/update tests for changed behaviour; observable; not internals;
  boundary + invalid + error + `None`/`Some`, `Ok`/`Err`, `panic`, `unsafe`
  soundness; no UB; no `Miri` UB; deterministic; no network unless controlled;
  `RUST_TEST_THREADS`, `--test-threads`, no `sleep`; `OnceLock`, `Once`; no global
  mutation `set_var` (`std::env::set_var` is `unsafe` in edition 2024); no `env`
  mutation in parallel tests.
- **Property testing** `proptest`, `quickcheck` **if**; `arbitrary`; **no
  invented**. **No `unsafe` test** unless proving soundness; `Miri`
  `cargo miri test` **if**; `cargo test --release`, `--all-features`,
  `--no-default-features`, `cargo test --workspace`, `cargo test --doc`.
- Synthetic data; no secrets; no real PII; `RUST_BACKTRACE=1`; `RUST_LOG`;
  no `unwrap`; `assert` result; `cargo tarpaulin`, `cargo llvm-cov` **if**;
  coverage not assertion-free; `clippy`; `fmt`.
- No claiming unrun tests; report `cargo test` actual; no `#[cfg(test)]`
  weakening; no `unimplemented!`/`todo!`; no `assert!(true)`.

## 15. Tooling

Use project tools; don't install every; **if configured**:

| Tool | Purpose |
|---|---|
| `cargo fmt` / `rustfmt` | Formatting (`rustfmt.toml`) |
| `cargo clippy` (`clippy-driver`) | Linting (`-D warnings`, `clippy::*`) |
| `cargo check`, `cargo build` | Type check + build |
| `cargo test`, `cargo nextest`, `cargo test --doc` | Tests |
| `cargo doc` | Docs (`missing_docs`, intra-doc) |
| `cargo audit`, `cargo deny`, `cargo vet`, `cargo outdated`, `cargo udeps`, `cargo about`, `cargo crev` | Dependency + `unsafe` + license checks |
| `cargo bench`, `criterion`, `cargo flamegraph`, `cargo llvm-cov`, `cargo tarpaulin` | Performance + coverage |
| `Miri`, `cargo miri` | UB/aliasing checks **if**; no `unsafe` claim |
| `rustup`, `rust-toolchain.toml`, `.rust-version`, `cargo fmt --check`, `cargo clippy`, `cargo test`, `cargo build --locked`, `cargo audit`, `cargo deny check` | Toolchain + CI |
| `cargo run`, `cargo package`, `cargo publish`, `cargo install`, `cargo add`, `cargo update`, `cargo tree`, `cargo metadata`, `cargo verify-project` | App + publish + inspect |

Example commands, **if configured**:

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo check --all-targets --all-features
cargo build --locked
cargo test --all-targets --all-features
cargo test --doc
cargo doc --no-deps
cargo audit
cargo deny check
cargo build --release
rustc -V
cargo -V
```

Per `.agent/git.md`, run relevant validation before committing; report exact
commands + actual results; MUST NOT assume a command/tool exists; no invented
`cargo` alias; `cargo fmt` that modifies files MUST be reviewed; no unrun
claims. `cargo test` etc. not run in docs-only kit repo (no Cargo.toml); run in
consuming crate.

## 16. Build, configuration & release

- `cargo build`, `cargo build --release`, `cargo check`, `cargo run`, `cargo
  run --release`, `cargo build --locked`, `--frozen`, `--offline`, `cargo
  build --target`, `target/`, `CARGO_TARGET_DIR`, `RUSTFLAGS`, `RUSTDOCFLAGS`,
  `CARGO_PROFILE_*`, `panic`, `opt-level`, `debug`, `lto`, `codegen-units`,
  `strip`, `overflow-checks`, `debug-assertions`, `incremental`, `rpath`.
- `Cargo.toml`, `[profile.*]`, `[lints]`, `[features]`, `default`, `optional`,
  `RUST_VERSION`, `rust-version`, `edition`, `rust-toolchain.toml`, `.rust-version`;
  no secrets; no `RUSTC_BOOTSTRAP`, no `nightly` unless project; no `unsafe`.
- `.cargo/config.toml`, `CARGO_HOME`, `CARGO_REGISTRIES`, `CARGO_REGISTRY_*`,
  `CARGO_NET_*`, `CARGO_HTTP_*`, `CARGO_BUILD_*`, `CARGO_INCREMENTAL`,
  `CARGO_TARGET_DIR`, `RUST_BACKTRACE`, `RUST_LOG`, `RUST_TEST_THREADS`,
  `RUST_MIN_STACK`, `RUST_RECURSION_LIMIT`...; `config` no secrets committed;
  env no secrets; `dotenvy` if + no real `.env`.
- No committed secrets, `.env`, keys, `target/`, generated built artifacts;
  `.gitignore`; `RUSTSEC`; `RUST_BACKTRACE`; `RUSTFLAGS`; `CARGO_*` no secrets.
- CI: `cargo fmt --check`; `cargo clippy -- -D warnings`; `cargo check`;
  `cargo build --locked`; `cargo test --all-targets --all-features`; `cargo
  test --doc`; `cargo audit`; `cargo deny check`; `cargo build --release`;
  `cargo doc`; `cargo test --release`; no `RUSTC_BOOTSTRAP`, no `unsafe` bypass;
  `rustup toolchain install`, `rustup component add rustfmt clippy`, `Miri`
  **if**; `cargo install`, `cargo nextest`, `cargo llvm-cov`, `sccache` **if**;
  no invented.
- Release `cargo publish`, `cargo package`, `cargo publish --dry-run`, `cargo
  yank`, `cargo semver-checks` **if**, `cargo about`, `CHANGELOG`, `LICENSE`,
  `keywords`, `categories`, `readme`, `documentation`, `homepage`, `repository`;
  `#![forbid(unsafe_code)]`, `#![deny(missing_docs)]`; no `unsafe`; no UB;
  no secrets; `cargo clean`, `cargo install --locked`; rollback; `cargo update -p` reviewed; no force; not destructive.
- No assuming tool availability; check `Cargo.toml`, `rust-toolchain.toml`,
  CI; no `nightly`-only; MSRV tested `cargo test` MSRV; `RUSTFLAGS`; not invented.

## 17. unsafe code

- `#![forbid(unsafe_code)]` **where possible**. **No undefined behaviour ever.**
- `unsafe` minimal, last resort, reviewed; document invariants in `// SAFETY:`
  comment; soundness; no `unsafe` to silence borrow checker or type checker;
  no `unsafe` for convenience/perf w/o proof + `Miri` + review.
- `unsafe fn`, `unsafe trait`, `unsafe impl`, `unsafe {}`, `unsafe extern`,
  `unsafe_op_in_unsafe_fn`, `UnsafeCell`, `MaybeUninit`, `NonNull`, `*const T`,
  `*mut T`, raw pointers, `ptr`, `read`, `write`, `copy`, `drop_in_place`,
  `transmute`, `mem::forget`, `ManuallyDrop`, `Box::leak`, `from_raw_parts`,
  `CStr::from_ptr`, `from_utf8_unchecked`, `String::from_raw_parts`,
  `Vec::from_raw_parts`, `unreachable_unchecked`, `unwrap_unchecked`,
  `#[target_feature]`, `addr_of!`, `offset`, `set_len`, `as_ptr`, `as_mut_ptr`;
  `UnsafeCell`, `Cell`, `RefCell` reviewed; `#[no_mangle]`, `extern`, FFI §9.
- **Miri** `cargo miri test` **if**; `cargo audit`; `RUSTSEC`; no `unsafe`
  crates unreviewed; safe wrapper around unsafe core; `unsafe` soundness;
  no UB; no panic across FFI; `catch_unwind`; no secrets; no invented;
  `unsafe_code` lint; `clippy::undocumented_unsafe_blocks`; `clippy::unsafe_*`.
- **No UB.** Safe Rust soundness; `unsafe` must not violate; `unsafe` code
  MUST uphold safe API contract; no `&mut` alias; no invalid refs/values; no
  uninitialized read; no data race; no `Send`/`Sync` unsound `unsafe impl`.
- `no_std`, `alloc`, `core`, `nightly`, `RUSTC_BOOTSTRAP`; `RUSTFLAGS`; no.
- FFI no UB; `CStr` valid; `CString` valid; `repr(C)`; no `transmute`.

## 18. Rust-specific review checklist

Reviewers and AI agents MUST evaluate:

- [ ] MSRV + `edition` + `rust-version` + `rust-toolchain.toml`; no nightly
      unless project; no unstable; no inventing `std`/crate APIs; `cargo check`.
- [ ] `cargo fmt --check`; `cargo clippy -- -D warnings`; `cargo test`;
      `cargo test --doc`; `cargo audit`; `cargo deny`; **if configured**; results
      reported; no unrun claims.
- [ ] Correct types; `Option`/`Result`; no `null`; `?`; no `unwrap`/`expect`
      prod; no panic normal; `unwrap`/`expect` only proven + documented;
      `#[must_use]`; `#[non_exhaustive]`; `From`/`TryFrom`; no sentinel.
- [ ] No UB; `#![forbid(unsafe_code)]`; `unsafe` minimal + `// SAFETY:`; no
      `transmute`, `mem::forget`, raw unproven, `unreachable_unchecked`,
      `unwrap_unchecked`, `from_utf8_unchecked`, `CStr::from_ptr` invalid; Miri.
- [ ] Ownership/borrowing/lifetimes sound; no `unsafe` to silence; no `&mut`
      alias; `Arc`/`Rc`; `Send`/`Sync`; no data races; `Mutex` poison; no
      `static mut`; `thread_local`; `OnceLock`.
- [ ] No secrets committed; no `.env`; no secrets in `Display`/`Debug`/logs/
      `Cargo.*`/`target`; no `unsafe`; `RUSTSEC`; `.gitignore`.
- [ ] No invented crates/features; `Cargo.toml`; `Cargo.lock` §12; no `*`;
      no unpinned `git`; no `RUSTC_BOOTSTRAP`; no `nightly`; `[patch]` reviewed;
      `cargo` commands real; `[lints]`, `[features]`.
- [ ] `Cargo.lock` policy; `cargo build --locked`, `--frozen`, `--offline`;
      `cargo update` reviewed; `cargo install --locked`; apps commit lock.
- [ ] Public API minimal `pub`, documented, semver; no panic/UB/`unsafe`
      exposed; `Display`/`Debug` safe; `#[must_use]`, `#[non_exhaustive]`;
      `From`/`TryFrom`; no secrets in `Debug`.
- [ ] FFI no UB; `extern`, `repr(C)`, `CStr`/`CString`, no panic across,
      `catch_unwind`, `#[no_mangle]`, safe wrapper; `unsafe` minimal.
- [ ] Concurrency/async sound; `Send`/`Sync`; no blocking; no assumed runtime;
      no `unsafe`; no `Rc` across `.await`/threads; cancellation; no data race.
- [ ] Errors specific; `Result`; no silent swallowing; `match`/`?`; no
      exposing internals; `Display` safe; no secrets; `main` `Result`.
- [ ] No `unsafe`, UB; no weakened tests; `cargo test` real; no `#[ignore]`
      hiding; doc tests; synthetic data; no secrets in tests; `cargo fmt`.
- [ ] No invented tooling; `.agent/rust/overrides.md` + repo conventions;
      deviations explained; `.agent/git.md`/`.agent/pull-request.md`; PR accurate.
