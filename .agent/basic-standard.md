# Basic Engineering Standard

This standard applies to every programming language in every project unless
a more specific repository or language rule takes precedence.

## Normative language

- **MUST / MUST NOT:** mandatory requirement.
- **SHOULD / SHOULD NOT:** strong recommendation; deviations require justification.
- **MAY:** optional practice.

## 1. Change discipline

- MUST understand the task before editing.
- MUST make the smallest coherent change that satisfies the requirement.
- MUST preserve existing public behaviour unless the task explicitly changes it.
- MUST avoid unrelated refactoring, formatting, renaming, and dependency changes.
- MUST keep changes easy to review.
- SHOULD prefer modifying existing patterns over introducing new abstractions.
- MUST NOT introduce speculative features, unused code, or unnecessary dependencies.

## 2. Repository awareness

Before changing code, an agent MUST inspect:

- Project instructions and contribution documentation.
- Dependency manifests and lock files.
- Language and runtime version constraints.
- Existing source structure and naming conventions.
- Existing tests, fixtures, mocks, and test commands.
- Formatter, linter, type checker, static analysis, and CI configuration.
- Database, queue, cache, authentication, authorization, and deployment configuration.

MUST NOT assume a library, framework feature, environment variable, command,
database feature, or API is available without evidence from the repository.

## 3. Naming and readability

- MUST use clear, intention-revealing names.
- MUST avoid misleading, vague, or unnecessary abbreviations.
- MUST follow the language's conventional casing rules.
- MUST use singular names for one entity and plural names for collections.
- SHOULD use domain vocabulary rather than generic technical names.
- SHOULD prefer explicit code over clever code.
- MUST avoid dead code, commented-out code, and unused imports or variables.

## 4. Functions, methods, and modules

- MUST give each function, method, class, or module one clear responsibility.
- SHOULD keep units small enough to understand without extensive scrolling.
- MUST avoid deep nesting; use early returns or guard clauses where clearer.
- MUST avoid hidden side effects.
- SHOULD make dependencies explicit and injectable where appropriate.
- MUST avoid duplicated business rules.
- SHOULD use explicit parameters, typed values, or data objects when a function
  accepts several related values.
- MUST avoid unnecessary abstraction and over-engineering.

## 5. Types, data, and boundaries

- SHOULD use the strongest practical type guarantees supported by the language
  and project tooling.
- MUST validate external input at the appropriate boundary.
- MUST NOT trust user input, third-party responses, file contents, queue
  messages, or environment configuration without validation.
- MUST use precise domain types or value objects when primitive types fail to
  express important constraints.
- MUST document complex data contracts when the language cannot express them.
- MUST avoid ambiguous null, empty, zero, and default-value behaviour.

## 6. Errors and failures

- MUST distinguish validation failures, expected domain failures, and
  unexpected system failures.
- MUST handle errors at an appropriate boundary.
- MUST NOT silently swallow errors.
- MUST NOT use broad exception catching unless operating at a deliberate
  application boundary with a defined recovery strategy.
- MUST preserve useful error context when rethrowing or wrapping errors.
- MUST NOT expose stack traces, SQL, credentials, internal paths, or sensitive
  exception details to end users.
- SHOULD log actionable, non-sensitive context for handled failures.
- MUST NOT use exceptions for ordinary control flow.

## 7. Security

- MUST NOT commit secrets, credentials, tokens, private keys, or real personal
  data.
- MUST load secrets from the approved secret-management mechanism.
- MUST validate and authorize every privileged operation.
- MUST scope data access to the permitted user, tenant, organization, or role.
- MUST prevent injection in SQL, shell commands, templates, URLs, and file paths.
- MUST use approved cryptographic and authentication libraries.
- MUST NOT disable security headers, CSRF protection, authentication,
  authorization, encryption, or security scanning to make a task easier.
- MUST consider data exposure in logs, error messages, API responses, and
  generated files.

## 8. Testing

- MUST add or update tests for changed behaviour when the project has tests.
- MUST test observable behaviour, not implementation details.
- MUST cover normal paths, boundary conditions, invalid input, authorization
  failures, and relevant error paths.
- SHOULD use deterministic tests; avoid reliance on current time, network
  access, random values, or external services unless properly controlled.
- MUST NOT weaken, delete, skip, or modify tests merely to make a change pass.
- MUST report test evidence rather than claiming tests passed without running them.

## 9. Performance and operations

- SHOULD consider algorithmic complexity, memory use, query count, and
  concurrency for changes that may affect production scale.
- MUST avoid N+1 queries, unbounded queries, and accidental full-table scans
  where relevant.
- MUST consider idempotency, retries, timeouts, cancellation, and partial
  failure for network, queue, and background operations.
- MUST identify migrations, configuration changes, background jobs, cache
  invalidation, and deployment implications.

## 10. Documentation and reporting

- MUST update relevant documentation when behaviour, configuration, commands,
  or interfaces change.
- SHOULD explain non-obvious decisions in code only when the reason is not
  apparent from the code.
- MUST provide a concise completion report containing:
  - What changed and why.
  - Files changed.
  - Exact validation commands and results.
  - Compatibility and operational impact.
  - Risks, assumptions, and follow-up work.

## 11. Git and collaboration

- MUST follow `.agent/git.md` when preparing or executing git command.
- MUST inspect `git status`, the current branch, and relevant diffs before changing or committing files.
- MUST make focused, reviewable changes.
- MUST NOT mix unrelated features, fixes, formatting, refactoring, or   dependency upgrades in one change.
- MUST NOT commit secrets, credentials, tokens, private keys, or real personal data.
- MUST use clear, conventional commit messages.
- MUST run relevant validation before committing.
- MUST report exact validation commands and their actual results.
- SHOULD use a descriptive branch name.
- SHOULD stage files deliberately after reviewing the diff.
- SHOULD provide a pull-request description with summary, validation evidence, operational impact, nd remaining risks.
- MUST NOT force-push, reset, rebase, stash, or discard user changes without understanding the impact and obtaining appropriate approval.

## 12. Pull requests

- MUST follow `.agent/pull-request.md` when creating or updating a PR.
- MUST provide a specific title, summary, relevant changes, actual validation evidence, impact, and risks or follow-up work.
- MUST NOT include secrets, credentials, private data, unrelated changes, or unverified claims.
- SHOULD link the related issue, ticket, or task.
