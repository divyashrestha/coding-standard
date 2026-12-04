# Coding Standard Kit

A reusable, documentation-only engineering standard for **AI coding agents** (and
human developers). It ships a single `.agent/` directory of Markdown files that
tell an agent how to inspect a repository, what rules to follow, which security
and testing requirements apply, and exactly what to report when done.

There is **no runtime, no package, no build, no test suite**. The only payload is
Markdown; MIT licensed (see [`LICENSE`](LICENSE), © 2026 Divya Shrestha).

## Purpose

Help AI coding agents produce **secure, maintainable, testable, and reviewable**
changes while respecting the existing project, without inventing commands,
dependencies, APIs, or test results.

Core principles encoded in the kit: smallest coherent change; preserve existing
public behaviour; respect repository conventions; never weaken tests or security;
validate external input; no secrets in output or version control; honest reporting
(verified facts vs. assumptions; never claim a check ran that didn't).

## Repository layout

```text
.
├── LICENSE                                   # MIT
├── README.md                                 # this file
└── .agent/
    ├── agent.md                              # ENTRY POINT: reading order, language
    │                                         # detection, precedence, operating rules,
    │                                         # validation, completion report, definition of done
    ├── basic-standard.md                     # all-language baseline (MUST/MUST NOT/SHOULD/SHOULD NOT/MAY rules)
    ├── language/                             # generic per-language fallback slots (currently EMPTY)
    │   ├── standard.md                       #   0 bytes
    │   ├── overrides.md                      #   0 bytes
    │   └── examples/{controller,service}.md  #   0 bytes
    ├── php/                                  # FULLY POPULATED: PHP + Laravel
    │   ├── standard.md                       #   "PHP and Laravel Engineering Standard" v1.0.0, §1–18
    │   ├── overrides.md                      #   project-override TEMPLATE (unfilled <placeholders>)
    │   └── examples/                         #   controller, form-request, action, model,
    │       │                                 #   service, testing + readme.md (pattern format, ~1,800 lines)
    │       └── ...
    ├── ruby/                                 # FULLY POPULATED: Ruby + Rails
    │   ├── standard.md                       #   "Ruby and Rails Engineering Standard" v1.0.0, §1–18
    │   ├── overrides.md                      #   project-override TEMPLATE (unfilled <placeholders>)
    │   └── examples/                         #   controller, service + readme.md (pattern format)
    ├── rust/                                 # FULLY POPULATED: Rust
    │   ├── standard.md                       #   "Rust Engineering Standard" v1.0.0, §1–18
    │   ├── overrides.md                      #   project-override TEMPLATE (unfilled <placeholders>)
    │   └── examples/                         #   controller (no framework assumed), service + readme.md
    └── typescript/standard.md                # minimal placeholder (title + 1 rule); empty overrides + examples
```

## Usage

This kit has no installer; wire it in manually:

1. **Copy `.agent/` into the target project's root.**
2. **Point your agent at it.** Add or update `AGENTS.md` at the target project's
   root with a short instruction such as:
   *"Before changing code, read `.agent/agent.md` and `.agent/basic-standard.md`
   and follow them."* (`.agent/agent.md` itself prescribes the full reading order
   and says agents MUST also inspect `AGENTS.md`, `README.md`, `CONTRIBUTING.md`,
   architecture docs, source, tests, and manifests.)
3. **Fill in project specifics.** For PHP/Laravel repos, replace the
   `<placeholders>` in `.agent/php/overrides.md` (PHP/Laravel versions, database,
   queue/cache drivers, test framework, owner/review date, approved exceptions)
   and verify versions from `composer.json` / `composer.lock`. Put other
   repo-specific deviations in `.agent/<language>/overrides.md` or ordinary repo
   instructions; **repository conventions beat this kit.**
4. **Keep project commands in the project.** The kit's example commands
   (e.g. `./vendor/bin/pint --test`, `./vendor/bin/phpstan analyse`,
   `./vendor/bin/pest`, `composer audit`, `./vendor/bin/phpunit`) are *illustrative*;
   agents must confirm tooling exists in the target repo before running anything.

## Required reading order (from `.agent/agent.md`)

Before changing code, an agent MUST inspect, in order:

1. The user request and acceptance criteria.
2. `.agent/agent.md`
3. `.agent/basic-standard.md`
4. `.agent/<detected-language>/standard.md`
5. `.agent/<detected-language>/overrides.md`, if present
6. Repository instructions: `AGENTS.md`, `README.md`, `CONTRIBUTING.md`,
   architecture documentation.
7. Relevant source files, tests, configuration, and dependency manifests.

## Language detection

The primary language is detected from repository evidence
(`.agent/agent.md`, "Language detection"):

| Evidence | Language | Standard shipped in this kit |
|---|---|---|
| `composer.json` | PHP | **Full**: `.agent/php/standard.md` (+ Laravel rules) |
| `Gemfile`, `.ruby-version` | Ruby | **Full**: `.agent/ruby/standard.md` (Ruby + Rails; Rails sections apply in Rails apps) |
| `Cargo.toml` | Rust | **Full**: `.agent/rust/standard.md` (Rust; no framework assumed; `unsafe` review) |
| `package.json` | TypeScript or JavaScript | minimal placeholder `.agent/typescript/standard.md` (title + 1 rule) |
| `pyproject.toml`, `requirements.txt` | Python | None shipped; `.agent/basic-standard.md` applies |
| `go.mod` | Go | None shipped; `.agent/basic-standard.md` applies |

Multi-language repositories apply the relevant language standard **per file**;
never apply one language's conventions to another language's files.
`.agent/language/` is a reserved generic slot (currently empty). Where no
language standard exists, the basic standard still applies, plus any repo rules.

## Rule precedence

When rules conflict, apply this precedence (`.agent/agent.md`, first half;
consistent with `.agent/php/standard.md` §1 and `.agent/php/examples/readme.md`):

1. **Security, privacy, and correctness requirements.**
2. **Explicit user instructions** for the current task.
3. **Repository-specific conventions and `.agent/<language>/overrides.md`.**
4. **Language-specific standard.**
5. **Basic standard.**

Do **not** change an established project convention merely to satisfy this
standard; if a deviation is necessary, state the reason in the change summary.
PHP examples rank *below* everything above and can never weaken security,
validation, authorization, testing, or data integrity. See
**Known rough edges** below regarding a conflicting appended precedence block in
`.agent/agent.md`. The appended tail also states that explicit rules in the
user's current command override both, and asks agents to ask only if a conflict
is unclear or requires a breaking change.

## Normative keywords

- **MUST / MUST NOT:** mandatory unless a documented exception is approved.
- **SHOULD / SHOULD NOT:** strong recommendation; deviations require justification.
- **MAY:** optional.

(Some front matter lists `MUST_NOT`; body text uses `MUST NOT`. Treat them as
equivalent; see rough edges.)

## What the kit enforces

- **Change discipline:** understand scope; inspect before editing; smallest
  coherent change; preserve public behaviour; no unrelated
  refactoring/renaming/formatting/dependency changes; no speculative features,
  dead code, or unnecessary abstractions; update tests and docs for changed
  behaviour; never weaken, delete, or skip tests to make a change pass; no
  invented commands, file contents, package availability, or success claims.
- **Repository awareness:** inspect project instructions, manifests/lockfiles,
  runtime versions, structure/conventions, tests/fixtures, formatter/linter/
  type-checker/static-analysis/CI config, DB/queue/cache/auth/deployment config;
  never assume a tool, API, env var, or feature exists without evidence.
- **Naming & structure:** intention-revealing names, domain vocabulary, language
  casing, singular/plural; single responsibility; small units; no deep nesting
  (early returns); no hidden side effects; no duplicated business rules; explicit
  dependencies; no global mutable state.
- **Types & boundaries:** strongest practical types; validate/authorize external
  input; precise domain types; explicit null/empty/default semantics.
- **Errors:** distinguish validation vs. domain vs. system failures; handle at a
  boundary; never silently swallow; preserve context; no broad catching; no
  exceptions for normal control flow; no stack traces/SQL/credentials/internal
  paths to end users; log actionable non-sensitive context.
- **Security:** no secrets/credentials/private keys/real PII in code or version
  control; secrets from approved management; authn + authz on every privileged
  operation; tenant/owner scoping; injection prevention (SQL/shell/template/URL/
  path); approved crypto; never disable security controls; consider data exposure
  in logs/errors/responses; deny by default.
- **Testing:** tests for changed behaviour; observable behaviour not internals;
  normal + boundary + invalid + authz + error paths; deterministic/isolated;
  existing framework; report real evidence, never claim unrun tests passed.
- **Performance & operations:** consider complexity/memory/query counts; no N+1
  or unbounded queries; idempotency/retries/timeouts/cancellation/partial
  failure; identify migrations, config, cache invalidation, deployment impact.
- **Documentation:** update docs when behaviour/config/commands/interfaces
  change; explain only non-obvious decisions.
- **PHP/Laravel specifics** (`.agent/php/standard.md`, §1–18): version
  compatibility; `<?php` + `declare(strict_types=1);`; PSR-4/PSR-12;
  PascalCase/camelCase; strict `===`; Form Requests (`authorize()` + `rules()`,
  use validated data); policies/gates; Eloquent mass-assignment protection,
  casts, scopes, eager loading, pagination, transactions, DB constraints;
  safe reversible migrations (no editing applied migrations, expand-and-contract,
  batch backfills, no destructive prod changes without approval + backup); thin
  controllers; services/actions with transactions + idempotency + after-commit;
  Blade escaping; API Resources; authn/authz + CORS + no IDOR + rate limiting;
  queues (idempotent, retry/backoff, timeouts, serializable payloads); caching
  rules; production pipeline + rollback; Composer hygiene + `composer audit`;
  §18 review checklist. Six worked examples under `.agent/php/examples/`
  (**Pattern → Purpose → Applies to → Rules demonstrated → Preferred
  implementation → Anti-patterns → Test focus**; illustrative, not templates).

## Agent output contract

### Validation requirements (before declaring done)

1. Identify available validation commands **from project configuration**.
2. Run only commands relevant to the change; run formatter/linter/type-check/
   build/test where available.
3. Report **exact commands run and actual results**.
4. State clearly **passed / failed / not run** for each; explain inability to run.
5. Identify unverified assumptions, risks, migrations, configuration changes,
   and follow-up work; distinguish verified facts from assumptions.

### Required completion report (exact structure)

```text
Summary
- What changed and why.

Files changed
- Path: purpose of the change.

Validation
- Command: passed / failed / not run.
- Command: passed / failed / not run.

Compatibility and operations
- Language/runtime compatibility.
- Database, queue, cache, configuration, or deployment impact.

Risks and follow-ups
- Known limitations, assumptions, or remaining work.
```

### Definition of done

A task is complete only when: requested behaviour implemented; existing behaviour
preserved unless intentionally changed; relevant tests/quality checks pass or
inability to run is explained; change follows applicable language standard and
repo conventions; security, authorization, validation, error handling, and data
exposure considered; completion report distinguishes verified facts from
assumptions.

## Known rough edges in this checkout

This kit is documentation; the following are verified inconsistencies/placeholders
in the current files (not fixed by this README; listed for honesty and follow-up):

- **`.agent/agent.md` contains an appended second document** (after 8 blank
  lines at line 126: `# Coding standard`, YAML front matter,
  `document_id: coding-standard`, "Software Engineering Standard" v1.0.0,
  `## 1.1 Normative language`, "Implement `basic-standard.md`. …"). Its tail:
  - states a **different precedence** (`user command > language standard >
    basic standard`, no security-first, no repo-overrides layer);
  - says the doc targets **"a Ruby or Rails repository"** despite multi-language scope;
  - references **`programming_language/<language>/standard.md`** — actual path is
    `.agent/<language>/standard.md`; no `programming_language/` directory exists.
  The precedence listed above follows the first half of `agent.md` plus
  `.agent/php/standard.md` §1 and `.agent/php/examples/readme.md`.
- **`.agent/basic-standard.md` is two concatenated documents** ("Basic
  Engineering Standard" §1–10 + appended `# Basic coding standard` with
  overlapping Principles/Naming/Structure/Changes/Input and errors/Security/
  Testing/Delivery), plus trailing blank lines.
- **Normative-keyword spelling differs**: front matter `MUST_NOT`, body `MUST NOT`.
- **`.agent/typescript/` standard is a placeholder**: `# Ruby standard` +
  `- use snake case` (copy-paste) titled `# Ruby standard`, which contradicts
  TypeScript naming conventions and the basic rule "follow language casing".
  No examples shipped. (`.agent/php/`, `.agent/ruby/`, `.agent/rust/` are full.)
- **`.agent/language/` fallback is empty**; **Python and Go** are listed in
  language detection but ship no `.agent/python` / `.agent/go`; no
  `.agent/javascript`.
- **`.agent/php/overrides.md` is an unfilled template** (`<version>`, `<database
  and version>`, `<driver>`, `<owner>`, `<date>`, `PHPUnit or Pest`, sample
  exception row) yet says it takes precedence "for this repository"; this kit
  repo itself contains no PHP/Laravel project. PHP versions must be confirmed
  from the consuming repo's `composer.json`/`composer.lock`.
- **Zero-byte skeletons** tracked in git: `.agent/language/{standard,overrides}`,
  `.agent/language/examples/*`, `.agent/typescript/{overrides,examples/*}`.
  Empty `overrides.md` is harmless; empty standards/examples are not content.
- **Minor typos/formatting** in `.agent/php/standard.md` (e.g. `Eve nt::fake()`
  for `Event::fake()`, stray double spaces at lines 270/402/502/536,
  `MUST_NOT` vs `MUST NOT`) and in `php/examples/readme.md`.
- **No root README before this file**, no `AGENTS.md`, no `CONTRIBUTING.md`, no
  `.gitignore`, no CI or Markdown/link/front-matter checks for the kit itself.
- `.agent/agent.md` expects repo docs (`AGENTS.md`, `README.md`,
  `CONTRIBUTING.md`) in *consuming* repos; this kit repo did not ship its own.

## Contributing

- Keep changes minimal, reviewable, and consistent with existing Markdown style;
  preserve normative keywords (`MUST`/`MUST NOT`/`SHOULD`/`SHOULD NOT`/`MAY`).
- Do not invent commands, APIs, or tooling; every claim must be checkable in the
  repo. No secrets, credentials, real personal data, or internal URLs.
- Keep examples synthetic, concise, version-accurate, and conformant to the
  documented example format; rank examples below overrides and standards; update
  examples when the standard, language version, or project convention changes.
- When editing this kit, apply the kit's own rules in `.agent/`.
- (Suggested follow-ups, not done here: unify precedence and split appended
  documents; complete or remove placeholder stubs; fix copy-paste titles; fill
  or unhook `php/overrides.md`; add root `AGENTS.md`; add link/front-matter CI.)

## License

[MIT](LICENSE) — © 2026 Divya Shrestha.
