# Pattern: Git Workflow

## Purpose

Use this pattern when creating, changing, committing, or preparing code for review in any repository governed by `.agent/agent.md`.

Git instructions help AI coding agents make focused, reviewable changes, avoid unrelated modifications, protect sensitive data, and provide clear evidence of validation.

## Applies to

- Creating a new branch.
- Making a code, configuration, documentation, or test change.
- Creating commits.
- Preparing a pull request or merge request.
- Responding to review feedback.
- Resolving merge conflicts.

## Rules demonstrated

- Make one focused change per branch or commit where practical.
- Inspect the current branch and repository state before changing files.
- Avoid unrelated formatting, refactoring, dependency upgrades, and renaming.
- Never commit secrets, credentials, tokens, private keys, or real personal
  data.
- Use clear, conventional commit messages.
- Run relevant validation before committing.
- Provide a clear pull-request description and validation evidence.

## Before making changes

Before editing files, inspect the repository state:

```bash
git status
git branch --show-current
git log --oneline -5
```

Confirm:

- The correct base branch is checked out.
- There are no unrelated staged or modified files.
- The working tree is clean, or unrelated changes are understood and left
  untouched.
- The task scope is clear.

Do not switch branches, rebase, reset, stash, or discard changes without
understanding the effect on the user's work.

## Create a branch

Create a descriptive branch from the project's agreed base branch, commonly
`main` or `develop` or `master`.

```bash
git switch main
git pull --ff-only
git switch -c feature/order-confirmation-email
```

Use a consistent branch naming convention:

```text
feature/<issue-number>-<short-description>
bugfix/<issue-number>-<short-description>
hotfix/<issue-number>-<short-description>
refactor/<issue-number>-<short-description>
docs/<issue-number>-<short-description>
chore/<issue-number>-<short-description>
```

Examples:

```text
feature/xxx-order-confirmation-email
bugfix/xxx-order-total-calculation
hotfix/xxx-security-patch
refactor/xxx-payment-service
docs/xxx-api-guidelines
chore/xxx-update-dependencies
```

Do not create a branch name from a ticket number alone. Include a short, human-readable description.

## Make a focused change

- MUST make the smallest coherent change that satisfies the task.
- MUST preserve existing behaviour unless the task explicitly changes it.
- MUST NOT mix unrelated features, bug fixes, formatting, or dependency
  upgrades in one change.
- SHOULD keep generated or formatted files limited to files relevant to the
  task.
- MUST NOT commit temporary debugging code, commented-out code, or unused
  files.
- MUST NOT commit generated files unless the project explicitly requires them.

Before committing, inspect the exact changes:

```bash
git status
git diff
git diff --staged
```

## Stage files deliberately

Stage only files required for the change:

```bash
git add app/Http/Controllers/OrderController.php
git add app/Http/Requests/PlaceOrderRequest.php
git add tests/Feature/Orders/PlaceOrderTest.php
```

To stage all current changes, use:

```bash
git add .
```

Use `git add .` only after reviewing `git status` and `git diff`. Do not blindly stage files that may contain secrets, local configuration, build artifacts, or unrelated work.

Review staged changes before committing:

```bash
git diff --staged
```

## Validate before committing

Run the validation commands available and relevant to the project.

Examples:

```bash
# PHP / Laravel
./vendor/bin/pint --test
./vendor/bin/phpstan analyse
./vendor/bin/pest
composer audit

# Ruby / Rails
bundle exec rubocop
bundle exec rspec
bundle exec brakeman
```

Do not assume a command is available. Check the project's documentation, Composer scripts, Makefile, `package.json`, CI configuration, or equivalent project configuration first.

Report the exact commands run and their actual results. Do not claim that tests passed without evidence.

## Commit message format

Use a concise, imperative commit message:

```text
type(scope): short description
```

Common types:

| Type | Use |
|---|---|
| `feature` | New user-facing or application capability |
| `fix` | Bug fix |
| `refactor` | Code change that does not change behaviour |
| `test` | Test-only change |
| `docs` | Documentation-only change |
| `chore` | Maintenance, tooling, or dependency change |
| `perf` | Performance improvement |
| `security` | Security-related change |

Examples:

```text
featature(orders): add order placement endpoint
fix(orders): calculate total from server-side prices
refactor(payments): extract payment gateway client
test(orders): add order placement feature tests
docs(api): document order endpoints
chore(deps): update Composer dependencies
```

For a commit with important context, add a body after a blank line:

```text
fix(orders): calculate total from server-side prices

Client-supplied totals could previously be persisted. The order service now recalculates line totals from authoritative product prices before saving the order.
```

## Commit safety

Before committing, verify that the change does not include:

- Credentials, API keys, tokens, passwords, or private keys.
- Populated `.env`, `.env.local`, or production configuration files.
- Real personal data, customer data, or production identifiers.
- Internal URLs, private endpoints, or infrastructure details.
- Large binary files, build outputs, or generated assets unless required.
- Temporary debugging statements, breakpoints, or commented-out code.

If a secret has been committed, do not attempt to hide it with a later commit. Rotate or revoke the credential immediately and follow the project's incident and history-remediation process.

## Pull request description

Use this structure when creating a pull request or merge request:

```markdown
## Summary

- What changed and why.

## Changes

- Path or area: purpose of the change.

## Validation

- Command: passed / failed / not run.
- Command: passed / failed / not run.

## Compatibility and operations

- Language, framework, and dependency compatibility.
- Database, queue, cache, configuration, or deployment impact.

## Risks and follow-ups

- Known limitations, assumptions, or remaining work.
```

Include screenshots or recordings for user-interface changes where useful. Do not include secrets, private data, or internal system details.

## Review feedback

When addressing review feedback:

- Read every comment and understand the requested change.
- Make only the requested change unless a broader issue is clearly related.
- Explain any disagreement with a clear technical reason.
- Re-run relevant tests after changes.
- Reply to resolved comments or use the project's established review workflow.
- Avoid force-pushing to a shared branch unless the project explicitly permits it.

## Merge conflicts

When a conflict occurs:

1. Inspect both sides of the conflict.
2. Preserve intended behaviour from both changes where applicable.
3. Do not blindly accept one side.
4. Run relevant tests after resolving the conflict.
5. Commit the resolution with a clear message.

```bash
git status
# Resolve conflicted files
git add <resolved-files>
git commit
```

Do not use `git checkout --theirs`, `git checkout --ours`, or an automated conflict resolution strategy without reviewing the affected code.

## Anti-patterns

Avoid:

- Committing directly to `main` or another protected branch without approval.
- Creating a branch with an unclear name such as `test`, `fix`, or `changes`.
- Mixing unrelated work in one commit or pull request.
- Committing secrets or sensitive data.
- Committing generated files that should be ignored.
- Using vague commit messages such as `update`, `changes`, or `fix bug`.
- Force-pushing shared branches.
- Claiming validation succeeded without running the relevant commands.
- Discarding user changes without confirmation.

## Review checklist

- [ ] The branch has a clear, descriptive name.
- [ ] The change is focused and does not include unrelated work.
- [ ] Only required files are staged.
- [ ] No secrets, credentials, or sensitive data are committed.
- [ ] Commit messages are clear and follow the project convention.
- [ ] Relevant validation commands have been run.
- [ ] Validation results are reported accurately.
- [ ] The pull-request description explains the change, validation, and risks.
