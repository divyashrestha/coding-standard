# PHP and Laravel Examples

This folder contains curated, language-specific implementation examples for repositories governed by `.agent/php/standard.md`.

Examples demonstrate preferred patterns for common PHP and Laravel engineering situations. They are **illustrative references**, not templates to copy without adaptation.

## Purpose

Use these examples to:

- Understand the preferred structure for common Laravel components.
- See how validation, authorization, security, error handling, and testing fit together.
- Maintain consistent implementation patterns across PHP projects.
- Give AI coding agents a concise reference before implementing similar code.

## How to use

1. Identify the type of change required.
2. Read the relevant example before writing or modifying similar code.
3. Adapt the example to the project's PHP version, Laravel version, existing architecture, naming conventions, and approved project overrides.
4. Do not introduce a new architectural layer solely because an example uses
   one.
5. Follow `.agent/php/overrides.md` and repository-specific instructions when they differ from an example.
6. Add or update relevant tests and run the project's available validation commands.

## Rule precedence

When an example conflicts with another source, apply this precedence:

1. Security, privacy, correctness, and explicit task requirements.
2. Repository-specific instructions and `.agent/php/overrides.md`.
3. `.agent/php/standard.md`.
4. `.agent/basic-standard.md`.
5. The example in this folder.

An example MUST NOT be used to weaken security, validation, authorization, testing, or data-integrity requirements.

## Available examples

| Example | File | Use when |
|---|---|---|
| Controller | [`controller.md`](controller.md) | Implementing or modifying an HTTP endpoint |
| Form Request | [`form-request.md`](form-request.md) | Validating or authorizing incoming request data |
| Action | [`action.md`](action.md) | Implementing a multi-step application workflow |
| Model | [`model.md`](model.md) | Creating or modifying an Eloquent model |
| Service | [`service.md`](service.md) | Creating or modifying service |
| Testing | [`testing.md`](testing.md) | Adding feature, integration, or security tests |

## Example format

Each example SHOULD follow this structure:

```markdown
# Pattern: <Name>

## Purpose

Explain when to use the pattern.

## Applies to

List the relevant PHP or Laravel situations.

## Rules demonstrated

List the standard rules demonstrated by the example.

## Preferred implementation

Provide a concise, compliant code example.

## Anti-patterns

List common mistakes that the pattern prevents.

## Test focus

List the important behaviour that should be tested.
```

## Content rules

- Keep each example focused on one pattern.
- Keep examples short enough for an AI coding agent to read quickly.
- Use synthetic names, values, and data; never include real credentials or personal data.
- Use syntax and APIs compatible with the project's supported PHP and Laravel versions.
- Prefer existing Laravel conventions over custom abstractions.
- Show the preferred implementation and important anti-patterns.
- Avoid duplicating rules already stated in `.agent/php/standard.md`.
- Update an example when the corresponding standard, Laravel version, or project convention changes.

## Maintenance

- Add a new example only when a recurring pattern is likely to be reused.
- Remove examples that duplicate the standard or no longer reflect current practice.
- Review examples when PHP, Laravel, security requirements, or project conventions materially change.
- Treat examples as non-normative guidance; `.agent/php/standard.md` remains the authoritative language standard.
