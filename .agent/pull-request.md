# Pull Request

Use this pattern when creating or updating a pull request (PR) or merge request (MR).

## Before creating

- Ensure the branch contains only task-related changes.
- Confirm the correct base branch.
- Run relevant tests, formatting, linting, static analysis, and security checks.
- Ensure no secrets, credentials, private data, or unrelated files are included.

```bash
git status
git diff origin/main...HEAD
```

## PR title

Use:

```text
type(scope): short description
```

Examples:

```text
feature(orders): add order placement endpoint
fix(orders): calculate total from server-side prices
test(orders): add order placement tests
```

## PR description

```markdown
## Summary

<!-- What changed and why. -->

## Changes

<!-- Relevant files or areas and their purpose. -->

## Validation

<!-- Exact commands and actual results. -->

- `<command>`: passed / failed / not run

## Impact

<!-- Database, dependencies, configuration, queue, cache, API, security,
deployment, or rollback impact. -->

## Risks and follow-ups

<!-- Known limitations, assumptions, or remaining work. -->
```

## Example

```markdown
## Summary

Adds an authenticated endpoint for placing an order. Input is validated and authorized by a Form Request; order creation is handled by the `PlaceOrder` action.

## Changes

- Added order placement endpoint.
- Added request validation and authorization.
- Added order creation action and API resource.
- Added feature tests.

## Validation

- `./vendor/bin/pint --test`: passed
- `./vendor/bin/phpstan analyse`: passed
- `./vendor/bin/pest`: passed

## Impact

- No database migration.
- No new dependencies.
- `ProcessOrder` is dispatched after commit; queue workers must be running.

## Risks and follow-ups

- Stock reservation and payment processing are not included.
```

## Rules

- Use a specific title; avoid `update`, `changes`, or `WIP`.
- Explain what changed and why.
- List only relevant changes.
- Report only commands that were actually run.
- State migration, dependency, configuration, queue, cache, API, security, and deployment impact when relevant.
- State risks, assumptions, and follow-up work.
- Link the related issue or ticket where applicable.
- Never include secrets, credentials, private data, internal details, or unverified claims.