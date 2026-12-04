# AI Coding Agent Standard

This file is the entry point for AI coding assistants working in this
repository.

## Purpose

This standard helps AI coding agents produce secure, maintainable, testable,
and reviewable changes while respecting the existing project.

## Required reading order

Before changing code, the agent MUST inspect, in this order:

1. The user request and acceptance criteria.
2. `.agent/agent.md`
3. `.agent/basic-standard.md`
4. `.agent/<detected-language>/standard.md`
5. `.agent/<detected-language>/overrides.md`, if present
6. Repository instructions, including `AGENTS.md`, `README.md`,
   `CONTRIBUTING.md`, and architecture documentation.
7. Relevant source files, tests, configuration, and dependency manifests.

## Language detection

Detect the primary language from repository evidence, such as:

- `Gemfile`, `.ruby-version`: Ruby
- `composer.json`: PHP
- `package.json`: TypeScript or JavaScript
- `pyproject.toml`, `requirements.txt`: Python
- `go.mod`: Go
- `Cargo.toml`: Rust

If a repository contains multiple languages, apply the relevant language
standard to files in that language. Do not apply one language's conventions
to another language's files.

## Rule precedence

When rules conflict, apply this precedence:

1. Security, privacy, and correctness requirements.
2. Explicit user instructions for the current task.
3. Repository-specific conventions and `.agent/<language>/overrides.md`.
4. Language-specific standard.
5. Basic standard.

Do not change an established project convention merely to satisfy this
standard. If a deviation is necessary, state the reason in the change
summary.

## Agent operating rules

- MUST understand the requested scope before editing.
- MUST inspect relevant files before modifying them.
- MUST make the smallest coherent change that satisfies the request.
- MUST preserve existing public behaviour unless the task explicitly changes it.
- MUST follow the repository's formatter, linter, type checker, and test commands.
- MUST add or update tests for changed behaviour when the project has tests.
- MUST NOT invent commands, file contents, package availability, test results,
  or successful execution claims.
- MUST NOT add dependencies, migrations, configuration, or infrastructure
  changes unless required by the task.
- MUST NOT weaken tests, security controls, validation, authorization, or
  error handling to make a change pass.
- MUST NOT expose secrets, credentials, personal data, internal URLs, stack
  traces, SQL, or implementation details in user-facing output.
- SHOULD avoid unrelated formatting, renaming, dependency upgrades, and
  refactoring.
- SHOULD prefer existing project abstractions over introducing new patterns.

## Validation requirements

Before declaring work complete, the agent MUST:

1. Identify the available validation commands from project configuration.
2. Run only the commands relevant to the change.
3. Report the exact commands run and their actual results.
4. State clearly whether a command passed, failed, or could not be run.
5. Identify unverified assumptions, risks, migrations, configuration changes,
   and follow-up work.

## Required completion report

Use this exact structure:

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

## Definition of done

A task is complete only when:

- The requested behaviour is implemented.
- Existing behaviour is preserved unless intentionally changed.
- Relevant tests and quality checks pass or their inability to run is explained.
- The change follows the applicable language standard and repository conventions.
- Security, authorization, validation, error handling, and data exposure have been considered.
- The completion report distinguishes verified facts from assumptions.









# Coding standard
---
applies_to:
- all
audience:
- developers
- reviewers
- AI coding assistants
document_id: coding-standard
document_title: Software Engineering Standard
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

# Software Engineering Standard

**Version:** 1.0.0\
**Status:** Baseline standard\
**Purpose:** Define consistent, secure, maintainable, testable, and
AI-compatible engineering practices for Software Engineer.


# How to use this document

This document is intended for developers, code reviewers, and AI coding
assistants working in a Ruby or Rails repository.

The terms **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and
**MAY** are used as follows:

-   **MUST / MUST NOT:** Absolute requirements unless a documented
    exception is approved.
-   **SHOULD / SHOULD NOT:** Strong recommendations. Any deviation
    should have a clear technical reason.
-   **MAY:** Optional practice selected according to project needs.


## 1.1 Normative language

Implement `basic-standard.md`.

Determine the primary language from the changed files, project configuration, or user instruction. If `programming_language/<language>/standard.md` exists, follow it as an override of the basic standard.

Explicit rules in the user’s current command override both.

Precedence: user command > language standard > basic standard.

If rules conflict, apply the highest-priority rule. Ask only if the conflict is unclear or requires a breaking change.

## 1.2 Git and collaboration

Implement `git.md`.

## 1.3 Pull request

Implement `pull-request.md`.

