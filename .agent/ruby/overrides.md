# Ruby Project Overrides

Template for a Ruby / Ruby on Rails repository. Copy this file into
`.agent/ruby/overrides.md` in the consuming repository, replace every
`<placeholder>`, and delete rows that do not apply.

These rules take precedence over `.agent/ruby/standard.md` for this repository,
provided they do not weaken security, correctness, or validation requirements.
Security, privacy, correctness, and explicit task requirements still come
first; see `.agent/agent.md` precedence.

> Note: in this kit repository there is no Ruby project, so nothing here is
> active until it is filled in inside a Ruby repository.

## Runtime and dependencies

- Ruby version: <version> (`.ruby-version`, `Gemfile` `ruby`, `Gemfile.lock`, CI)
- Rails version: <version> (or "not Rails / plain Ruby")
- Package manager: Bundler
- Database: <database and version>
- Queue adapter: <adapter> (or "none")
- Cache store: <store> (or "none")
- Background jobs: <adapter / built-in / none>
- Test framework: <Minitest or RSpec> (project choice; do not assume)
- Type checking: <none / Sorbet / RBS+Steep> (if any)

## Commands

Fill in only commands that exist in this repository; report actual results;
never claim a command ran or passed unless it did.

```bash
bundle install
bundle exec rubocop            # or: bundle exec standardrb   (if configured)
bundle exec brakeman           # if configured
bin/rails test                 # or: bundle exec rspec        (project choice)
bundle exec bundler-audit check # or: bundle audit            (if configured)
bundle check
```

## Project conventions

- `# frozen_string_literal: true` at top of Ruby source files.
- `app/services/` for plain-Ruby service objects; `app/forms/` for form objects.
- `app/jobs/` for Active Job; `app/mailers/`; `app/policies/` if authorization objects are used.
- `strong_parameters` (`params.require(...).permit(...)`) for non-trivial HTTP input; no `params.permit!`; no mass-assigning sensitive attributes.
- Authorization enforced server-side using the project's mechanism (e.g. policy objects if present); not assuming a specific gem.
- Explicit serializers / Jbuilder / reviewed `as_json` for API responses; no exposing sensitive attributes.
- `Gemfile.lock` committed; no new gems without approval; no unpinned git gems.
- Follow existing formatter/linter (RuboCop/Standard) config; no manual style.
- Tests added/updated for changed behaviour; do not weaken tests.

## Approved exceptions

| Rule | Exception | Reason | Owner | Review date |
|---|---|---|---|---|
| <rule> | <exception> | <reason> | <owner> | <date> |
