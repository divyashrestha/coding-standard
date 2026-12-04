# Ruby and Rails Examples

This folder contains curated, language-specific implementation examples for repositories governed by `.agent/ruby/standard.md`.

Examples demonstrate preferred patterns for common Ruby and Ruby on Rails engineering situations. They are **illustrative references**, not templates to copy without adaptation.

## Purpose

Use these examples to:

- Understand the preferred structure for common Rails components.
- See how validation, authorization, security, error handling, and testing fit together.
- Maintain consistent implementation patterns across Ruby / Rails projects.
- Give AI coding agents a concise reference before implementing similar code.

## How to use

1. Identify the type of change required.
2. Read the relevant example before writing or modifying similar code.
3. Adapt the example to the project's Ruby version, Rails version (if Rails), existing architecture, naming conventions, test framework, and approved project overrides.
4. Do not introduce a new architectural layer solely because an example uses one; don't introduce a gem solely because an example mentions it.
5. Follow `.agent/ruby/overrides.md` and repository-specific instructions when they differ from an example.
6. Add or update relevant tests and run the project's available validation commands; report actual results only.

## Rule precedence

When an example conflicts with another source, apply this precedence:

1. Security, privacy, correctness, and explicit task requirements.
2. Repository-specific instructions and `.agent/ruby/overrides.md`.
3. `.agent/ruby/standard.md`.
4. `.agent/basic-standard.md`.
5. The example in this folder.

An example MUST NOT be used to weaken security, validation, authorization, testing, or data-integrity requirements.

## Available examples

| Example | File | Use when |
|---|---|---|
| Controller | [`controller.md`](controller.md) | Implementing or modifying an HTTP endpoint |
| Service | [`service.md`](service.md) | Creating or modifying a service object / workflow |

## Example format

Each example SHOULD follow this structure:

```markdown
# Pattern: <Name>

## Purpose

Explain when to use the pattern.

## Applies to

List the relevant Ruby or Rails situations.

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
- Use syntax and APIs compatible with the project's supported Ruby and Rails versions; prefer constructs valid across commonly supported Ruby versions; flag version-specific features.
- Prefer existing Ruby / Rails conventions over custom abstractions; do not assume a gem is present unless evidenced; no inventing gem APIs.
- Show the preferred implementation and important anti-patterns.
- Avoid duplicating rules already stated in `.agent/ruby/standard.md`.
- No secrets; no raw `params` mass assignment; no SQL interpolation; no untrusted `raw`/`html_safe`; no `YAML.load`/`Marshal.load` on untrusted.
- Update an example when the corresponding standard, Ruby/Rails version, or project convention changes.

## Maintenance

- Add a new example only when a recurring pattern is likely to be reused.
- Remove examples that duplicate the standard or no longer reflect current practice.
- Review examples when Ruby, Rails, security requirements, or project conventions materially change.
- Treat examples as non-normative guidance; `.agent/ruby/standard.md` remains the authoritative language standard.
