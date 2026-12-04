# Rust Examples

This folder contains curated, language-specific implementation examples for
repositories governed by `.agent/rust/standard.md`.

Examples demonstrate preferred patterns for common Rust engineering situations.
They are **illustrative references**, not templates to copy without adaptation.

## Purpose

Use these examples to:

- Understand the preferred structure for common Rust components.
- See how validation, error handling, `Result`/`Option`, ownership, `unsafe`
  avoidance, security, and testing fit together.
- Maintain consistent implementation patterns across Rust projects.
- Give AI coding agents a concise reference before implementing similar code.

## How to use

1. Identify the type of change required.
2. Read the relevant example before writing or modifying similar code.
3. Adapt the example to the project's Rust version (MSRV), `edition`, targets,
   existing architecture, naming conventions, `unsafe` policy, test framework,
   framework (if any; **not assumed**), and approved project overrides.
4. Do not introduce a new architectural layer solely because an example uses
   one; don't introduce a crate solely because an example mentions it.
5. Follow `.agent/rust/overrides.md` and repository-specific instructions when
   they differ from an example.
6. Add or update relevant tests (`cargo test`, `cargo test --doc`, project
   conventions) and run the project's available validation commands; report
   actual results only; no invented commands.

## Rule precedence

When an example conflicts with another source, apply this precedence:

1. Security, privacy, correctness, **no undefined behaviour**, `unsafe`
   soundness, and explicit task requirements.
2. Repository-specific instructions and `.agent/rust/overrides.md`.
3. `.agent/rust/standard.md`.
4. `.agent/basic-standard.md`.
5. The example in this folder.

An example MUST NOT be used to weaken security, validation, error handling,
`unsafe` rules, `unsafe` review, or data-integrity requirements.

## Available examples

| Example | File | Use when |
|---|---|---|
| Controller / HTTP Handler | [`controller.md`](controller.md) | Implementing or modifying an HTTP endpoint (**no framework assumed**; adapt) |
| Service | [`service.md`](service.md) | Creating or modifying a service object / workflow |

## Example format

Each example SHOULD follow this structure:

```markdown
# Pattern: <Name>

## Purpose

Explain when to use the pattern.

## Applies to

List the relevant Rust situations.

## Rules demonstrated

List the standard rules demonstrated by the example.

## Preferred implementation

Provide a concise, compliant Rust example.

## Anti-patterns

List common mistakes that the pattern prevents.

## Test focus

List the important behaviour that should be tested.
```

## Content rules

- Keep each example focused on one pattern.
- Keep examples short enough for an AI coding agent to read quickly.
- Use synthetic names, values, and data; never include real credentials,
  secrets, or personal data.
- Use syntax and APIs compatible with the project's supported Rust version
  (MSRV), `edition`, and targets; prefer `std` + constructs valid across
  commonly supported Rust; flag version-specific features; **no invented
  `std`/crate APIs**; no invented crate names/versions/features.
- Prefer existing Rust conventions + `cargo fmt`/`clippy`; no framework assumed
  unless evidenced; no inventing framework; no `unsafe`; `#![forbid(
  unsafe_code)]`; no `unwrap`/`expect` prod; `Result`/`Option`; no panic normal;
  no UB; no secrets; no raw untrusted; no SQL injection; no `mem::transmute`.
- Show preferred implementation + important anti-patterns.
- Avoid duplicating rules already stated in `.agent/rust/standard.md`.
- No claiming unrun `cargo` commands; no `RUSTC_BOOTSTRAP`, no `nightly` unless
  project; no `unsafe`; `cargo test` real.
- Update an example when corresponding standard, Rust version, `edition`,
  targets, `unsafe` policy, or project convention changes.

## Maintenance

- Add a new example only when a recurring pattern is likely to be reused.
- Remove examples that duplicate the standard or no longer reflect practice.
- Review examples when Rust, MSRV, `edition`, security requirements, `unsafe`
  policy, or project conventions materially change.
- Treat examples as non-normative guidance; `.agent/rust/standard.md` remains
  the authoritative language standard.
