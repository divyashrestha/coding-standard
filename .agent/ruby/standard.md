---
applies_to:
  - Ruby
  - Ruby on Rails
  - Rails applications
audience:
  - developers
  - reviewers
  - AI coding assistants
document_id: ruby-rails-engineering-standard
document_title: Ruby and Rails Engineering Standard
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

# Ruby and Rails Engineering Standard

## 1. Scope and precedence

This standard applies to Ruby code in repositories governed by `.agent/agent.md`.

It is a language-specific implementation of `.agent/basic-standard.md`.

Ruby-language rules in section 3 apply to **all Ruby code**. Sections 4 onward describe **Ruby on Rails** conventions and apply when the project uses Rails; plain-Ruby projects apply sections 1–3 plus the cross-cutting security, testing, tooling, and dependency rules. Do not apply Rails conventions to non-Rails Ruby, or Ruby conventions to another language's files.

When rules conflict, apply this precedence:

1. Security, privacy, correctness, and explicit task requirements.
2. Repository-specific instructions and `.agent/ruby/overrides.md`.
3. This Ruby and Rails standard.
4. `.agent/basic-standard.md`.

Do not change an established project convention merely to satisfy this standard. If a deviation is necessary, explain it in the completion report.

## 2. Project discovery

Before changing Ruby code, inspect:

1. Ruby version from `.ruby-version`, `.tool-versions`, `Gemfile` `ruby` directive, `Gemfile.lock`, and CI configuration; confirm `ruby -v`.
2. Framework version from `Gemfile` / `Gemfile.lock` (Rails version, if Rails).
3. Existing architecture, namespaces, directory structure, and naming conventions.
4. Existing test framework and test commands (Minitest or RSpec; project choice); fixtures vs. factories.
5. Formatter, linter, static-analysis, security, and CI configuration (`.rubocop.yml`, `.standard.yml`, `Gemfile`, `bin/`, `.github/`, `Rakefile`, `Gemfile.lock`, `.rspec`, `spec/spec_helper.rb`, `test/test_helper.rb`).
6. Supported databases, cache stores, queue adapters, background-job backend, and deployment targets.
7. `Gemfile` contents, pinned versions, platforms, `bundle check`, and whether `Gemfile.lock` is committed.

Do not upgrade Ruby, Rails, gems, or infrastructure as part of an unrelated task.

Do not assume a gem, Rails feature, `Gemfile` entry, environment variable, database feature, or API is available without evidence from the repository.
Use `bundle exec` for project tools. Prefer core Ruby/Rails over adding a gem.

## 3. Ruby language standards

### 3.1 Version compatibility

- MUST use syntax supported by the project's minimum Ruby version.
- MUST NOT use version-specific features (e.g. `Data.define`, pattern matching, `Hash#except`, endless methods, `Comparable` changes) unless the supported Ruby version permits them; verify against `.ruby-version` / `Gemfile`.
- SHOULD use modern, clear Ruby features when supported.
- MUST avoid deprecated language features and APIs; check `ruby -W` / deprecation output.
- MUST NOT rely on gem APIs without evidence they exist in the locked version.

### 3.2 Files

- MUST use snake_case file names matching the class/module defined (`my_class.rb` → `MyClass`); one class or module per file where practical.
- MUST match directory structure to `$LOAD_PATH` / `require_relative` / Zeitwerk autoloading conventions; Rails `app/` directories map to constants.
- SHOULD start Ruby source files with `# frozen_string_literal: true`.
- SHOULD keep source files UTF-8.
- MUST `require` / `require_relative` explicitly; rely on Rails autoloading (Zeitwerk) inside Rails apps rather than manual `require` of app constants.

### 3.3 Naming

- MUST use `snake_case` for methods, variables, symbols, file names, and directory names.
- MUST use `CamelCase` for classes and modules.
- MUST use `SCREAMING_SNAKE_CASE` for constants.
- MUST use `snake_case` instance variables (`@user_name`) and class variables (`@@count`); SHOULD avoid `@@class_variables` and global `$variables`.
- SHOULD use `?` suffix for predicate methods returning truthy/falsey (`valid?`, `empty?`); `!` suffix for methods that mutate the receiver or are "dangerous" (`save!`, `map!`, `gsub!`); MUST NOT misuse `!`.
- MUST use clear, intention-revealing, domain-oriented names; MUST NOT use vague names (`data`, `temp`, `foo`, `flag`, `manager`, `utils`, `helper` without meaning).
- MUST use singular names for one entity and plural for collections (`user` / `users`); model class singular, DB table plural.
- SHOULD name verb methods with verbs; predicates with `is_`-style question form via `?`.

### 3.4 Formatting

- MUST follow the repository's configured formatter; default Ruby style is **RuboCop** (or `standardrb`); run `bundle exec rubocop` / `standardrb`.
- MUST use **two-space indentation**; no tabs; no trailing whitespace; single final newline.
- MUST use one statement per line; no semicolons; `end` on its own line.
- SHOULD keep lines within the repository's configured line length.
- SHOULD prefer `&&` / `||` over `and` / `or`; `!` over `not`; `unless` for simple negation; avoid `unless ... else`.
- MUST NOT manually introduce conflicting formatting; formatting changes that modify files MUST be reviewed before committing.

### 3.5 Types, data, and contracts

- Ruby is duck-typed; SHOULD use clear contracts, keyword arguments, explicit returns, value objects, `Struct` / `Data.define`, and `# frozen_string_literal`.
- SHOULD use the project's type checker if configured (**Sorbet** `sig` + `sorbet-runtime` + `.rbi`, or **RBS** + Steep/rbs); MUST NOT assume it.
- SHOULD validate external input at boundaries; MUST NOT trust request params, env, file contents, or third-party responses.
- MUST avoid ambiguous `nil`, empty, zero, and default semantics; prefer `nil?`, `empty?`, `blank?`/`present?` (Rails) deliberately; `Hash#fetch` with explicit default; `dig` with checks; `Array()`, `compact`, `to_a`.
- SHOULD use precise domain types/value objects when primitive values cannot express important invariants; document complex contracts when types cannot.
- MUST NOT return ambiguous "success/failure" mixed shapes; use a result object, explicit `nil` + documented meaning, or a raised domain error.

### 3.6 Methods and control flow

- MUST keep methods focused on one responsibility; SHOULD keep them short.
- MUST avoid deep nesting; use guard clauses / early return.
- MUST avoid hidden side effects; prefer explicit arguments; no global mutable state; `@` state minimal; `freeze` shared objects.
- SHOULD prefer explicit `if`/`case` over clever metaprogramming; no `eval`, `instance_eval`, `class_eval`, `define_method`, `method_missing`, or `send`/`public_send` on untrusted input. If `method_missing` is truly needed, MUST also define `respond_to_missing?`.
- SHOULD use `&.` (safe navigation), `then`, `yield_self`, `tap` sparingly when clearer; `Enumerable` (`map`, `select`, `reject`, `reduce`, `flat_map`, `group_by`, `find`, `any?`, `all?`, `none?`, `one?`, `partition`, `sort_by`, `each_with_object`, `lazy`) over manual loops when clearer.
- MUST use strict equality intentionally; `==`, `eql?`, `equal?`, `===`, `=~` chosen deliberately; `.to_s`, `.to_i`, `.to_f`, `.to_sym`, `.to_a`, `.to_h` explicitly; no loose accidental coercion.
- MUST NOT use exceptions for ordinary control flow; use `nil` + documented contract or a result object for expected absence/failure.

### 3.7 Classes, modules, and object design

- MUST give each class/module one cohesive responsibility; avoid god objects.
- SHOULD favour composition over inheritance; shallow inheritance; call `super` deliberately; no deep `<` chains.
- `attr_reader` / `attr_writer` / `attr_accessor`; expose minimal public API; `private`, `protected`; `public_send`/`send` reviewed.
- Rails `Concern` (`ActiveSupport::Concern`) / `Module#include` / `prepend` / `extend` used sparingly; no unnecessary trait-like sharing; no global mutable state; no `Class` mutable shared state.
- SHOULD use `Comparable`, `Enumerable`, `#<=>` where appropriate; no unnecessary `method_missing`; no `Marshal` on untrusted data.
- MUST avoid unnecessary abstraction, layers, and metaprogramming; prefer plain Ruby objects ("POROs") and service objects with a small public interface.
- MUST inject dependencies (constructor args) where appropriate; avoid hidden globals / `Rails.application` reach-through in domain logic.

### 3.8 Exceptions

- MUST raise specific `StandardError` subclasses; MUST NOT raise `Exception` subclasses for app errors; MUST NOT rescue `Exception` broadly; rescue `StandardError` or specific classes at a deliberate boundary with recovery.
- MUST NOT silently swallow errors; no empty `rescue`; `rescue nil` no; no `rescue => e; end`. Log actionable, non-sensitive context if handled.
- MUST preserve context when re-raising (`raise`, `raise e`, chained `cause`); add message context; MUST NOT expose stack traces, SQL, credentials, internal paths, or sensitive messages to end users.
- MUST distinguish validation failures, expected domain failures, and unexpected system failures; handle at an appropriate boundary; `ensure` for cleanup; `retry` only with a bound + backoff; `throw`/`catch` only for control flow in well-defined local scopes.

## 4. Rails architecture

### 4.1 Component responsibilities

| Component | Primary responsibility |
|---|---|
| Route | Map HTTP method + URI to controller action |
| Middleware | Cross-cutting HTTP request/response concerns (Rack) |
| Controller | Coordinate request/response; thin; authorize; delegate |
| Strong parameters | Safely filter/permit untrusted request params |
| Form object | Non-persisted, non-model input validation for complex forms |
| Concern (`ActiveSupport::Concern`) | Shared, cohesive behaviour across classes (sparingly) |
| Model (Active Record) | Persistence, associations, validations, scopes, cohesive domain behaviour |
| Policy / authorization | Authorization decisions (project's mechanism; e.g. Pundit-style if present) |
| Service object | A meaningful application operation or workflow (plain Ruby) |
| Job (Active Job) | Asynchronous/deferred work; idempotent; retry-safe |
| Event / notification | Decoupled reaction; `ActiveSupport::Notifications`; Action Mailer / Action Cable hooks |
| Mailer | User email; `ActionMailer`; `deliver_later` |
| Channel | Realtime (Action Cable) if used |
| Serializer | Explicit API response shape (Jbuilder / established serializer / `as_json` review) |
| Rake task / `rails` command | Maintenance or scheduled operation; safe re-run |
| Background adapter | Queue backend configured in project (not assumed) |

These are guidelines, not a requirement to create every component type.
Introduce a layer only when it improves clarity, reuse, testability, or separation of concerns. MUST NOT create a class for every trivial one-liner.

### 4.2 Application design

- MUST keep controllers thin: request coordination, authn/authz, strong params, delegate, render/redirect; no complex business rules, no raw SQL, no external orchestration in controllers.
- MUST keep business logic out of views; no DB queries in views; no unsafe output.
- MUST keep models cohesive; no god objects; avoid complex workflows in `before_*`/`after_*` callbacks; avoid unexpected side effects in callbacks; validate before persistence; prefer explicit methods.
- SHOULD extract meaningful multi-step workflows into service objects; shared business rules MUST NOT be duplicated across controllers, jobs, commands, and API endpoints.
- SHOULD prefer Rails conventions before custom frameworks/abstractions; `ApplicationController`, `ApplicationRecord`, `ApplicationJob`, `ApplicationMailer`.
- MUST avoid circular dependencies between layers.

### 4.3 Directory organisation

Use the standard Rails structure; add directories only when needed.

```text
app/
  assets/
  channels/
  controllers/
  helpers/
  javascript/
  jobs/
  mailers/
  models/
  policies/         # when authorization objects are used
  services/         # when service objects are used
  forms/            # when form objects are used
  serializers/      # when explicit serializers are used
  views/
bin/
config/
  environments/
  initializers/
  locales/
  routes.rb
  database.yml
  credentials.yml.enc
db/
  migrate/
  schema.rb         # or structure.sql
lib/
test/               # Minitest
spec/               # RSpec (project choice; not both for same code)
```

Do not restructure conventional Rails apps merely to match this example.

## 5. HTTP layer

### 5.1 Routing

- SHOULD use RESTful `resources` / `resource`.
- MUST use correct HTTP semantics (`GET`, `POST`, `PATCH/PUT`, `DELETE`).
- MUST use named routes; `*_path` / `*_url` helpers; no hard-coded URLs.
- SHOULD use `only:` / `except:` to expose required actions; no unused routes.
- SHOULD limit nesting; shallow nesting; `member`, `collection`, `scope`, `namespace`.
- MUST NOT place business logic in route definitions; no complex route closures with persistence.
- SHOULD organize routes by area; `draw`.
- MUST apply authentication/authorization middleware and `before_action` appropriately; `authenticate`; rate limiting where relevant.

### 5.2 Controllers

- MUST keep actions small and focused.
- MUST authenticate and authorize protected actions/resources on the server.
- MUST scope record lookup to permitted user/tenant/owner (`current_user.users.find(...)`, scoped `where`, etc.); no unscoped access when ownership/tenancy applies; authorization MUST NOT rely only on hidden fields.
- MUST return appropriate HTTP status codes; `render`, `redirect_to`, `head`; no rendering untrusted.
- SHOULD delegate complex workflows to services; keep transactions out of controllers where practical.
- MUST NOT trust client-supplied `user_id`, `tenant_id`, `role`, `admin`, `owner_id`, price, total, or status fields; set authoritative server-side.
- MUST NOT expose internal exception details; rescue only expected domain exceptions at boundary; no `rescue Exception`.
- `protect_from_forgery` / CSRF retained for session-authenticated browser apps; `with: :exception`; no disabling to make tasks pass.
- `before_action`, `after_action`, `around_action` used sparingly; `skip_before_action` reviewed.

### 5.3 Strong parameters and input

- MUST use `strong_parameters`; `params.require(...).permit(...)`; explicit permitted attributes; no `params.permit!`; no passing `params` wholesale to `update` / `create`.
- MUST validate all untrusted input (presence, type, range, format, length, allowlist); model `validates` + explicit boundary checks; no trusting client.
- MUST authorize separately from validation; validation is not authorization.
- MUST NOT mass-assign sensitive attributes; protect `role`, `admin`, `user_id`, `tenant_id`, ownership, `confirmed`, `locked`, etc.
- Use `params.expect` (Rails 8) where supported; keep compatibility with the  project's Rails version.

## 6. Active Record and database

### 6.1 Models

- MUST define associations accurately (`has_many`, `belongs_to`, `has_one`,  `has_and_belongs_to_many`, `through`, `dependent`, `inverse_of`, `optional`, `counter_cache` as appropriate; `class_name`, `foreign_key`).
- MUST use `validates` for data integrity at model layer **and** DB constraints; validation alone is insufficient (race conditions).
- `scope` for reusable conditions; `enum`; `has_secure_password`; attribute `serialize` / `store_accessor` reviewed; `normalizes` (Rails) if supported; `encrypts` (Rails Active Record Encryption) for sensitive fields if used.
- MUST protect mass assignment (strong params + not exposing sensitive attrs); MUST NOT expose secrets in `as_json` / serialization; `attribute ... ` / `secure_password`; `filter_parameters`.
- SHOULD keep model methods cohesive with domain responsibility; avoid callbacks for complex side effects (emails, jobs, external APIs); no hidden side effects in accessors (`def name; ... end`) or callbacks.
- MUST consider race conditions for uniqueness + state transitions; DB unique constraints + `find_or_create_by` care + `with_lock`.
- `unscoped`, `default_scope`, `with_deleted` reviewed; soft-delete patterns deliberate; `belongs_to` `optional` semantics per Rails version.
- MUST NOT put SQL string interpolation in queries.

### 6.2 Query efficiency

- MUST avoid N+1 queries; SHOULD use `includes`, `preload`, `eager_load`, `joins`, `left_outer_joins`, `references` appropriately; project's `bullet`/instrumentation if present.
- SHOULD use `exists?` for existence; `count`/`size`/`length` deliberately; `pluck`, `pick`, `ids`, `select` to reduce hydration; `find_each`, `find_in_batches`, `in_batches`, `lazy`, `find_by_sql` reviewed.
- MUST paginate potentially large user-facing collections; chunk large datasets (`find_each`, `in_batches`); MUST NOT load unbounded datasets.
- MUST avoid queries inside loops when consolidatable; avoid queries in views.
- SHOULD inspect query plans (`explain`) for slow/high-volume queries; add indexes based on actual query needs; `STRAIGHT_JOIN`/hints reviewed.
- `select` only required columns when safe; avoid `SELECT *` in hot paths.

### 6.3 Integrity and concurrency

- MUST add indexes for important lookup, join, uniqueness, ordering patterns.
- MUST add `foreign_key` where relational integrity requires; `references foreign_key: true`.
- MUST use DB `unique` constraints for uniqueness that must hold under concurrency; `NOT NULL`, `CHECK`, `default`, `precision`, domain constraints.
- MUST use transactions for writes that must commit/roll back together; `ActiveRecord::Base.transaction`; `requires_new`; `isolation`; rollback on raise; no external API calls inside transaction without considering partial failure; `after_commit`.
- MUST consider row locking / optimistic concurrency (`lock_version`, `with_lock`, DB advisory locks) for contested updates; `find_or_create_by` races handled.
- MUST NOT assume app validation alone guarantees DB integrity; `rescue  ActiveRecord::RecordNotUnique` where appropriate.

## 7. Migrations

- MUST use descriptive migration names; generated `rails g migration`.
- MUST NOT edit migrations already applied in shared/production; create a new migration; `db/schema.rb` / `structure.sql` regenerated; `bin/rails db:migrate`, `db:rollback`.
- SHOULD make migrations reversible; `change` + reversible helpers; `up`/`down`; `reversible`; no irreversible without justification.
- MUST review generated SQL and operational impact for important changes.
- MUST plan large-table changes to avoid long locks / downtime; `strong_migrations` *if configured* (not assumed); `disable_ddl_transaction` reviewed; `algorithm`, `lock` options for supported adapters.
- MUST use expand-and-contract for changes requiring compatibility across app versions; add-then-use; remove later.
- MUST backfill large datasets in controlled batches, not unbounded in schema migration; separate schema from lengthy data migrations; rake task for data.
- MUST consider rollback/recovery; MUST NOT drop or rewrite production data without explicit approval + verified backup; no destructive `remove_column`/ `drop_table` in prod without approval.
- `references`, `belongs_to`, `add_index`, `add_foreign_key`, `change_column`, `rename_column`, `remove_column`, `change_column_null`, `change_column_default` reviewed for locks + nulls.
- No secrets in migrations; synthetic data only.

## 8. Services and domain operations

Use a plain-Ruby service object when an operation has multiple steps, coordinates several objects, integrates external systems, or represents a meaningful application workflow.

- MUST give each service one clear responsibility; small public interface; `.call`, `#call`, `self.call`, `Result`; no combining unrelated workflows.
- MUST receive validated, authorized input; not raw `params` / `ActionDispatch::Request`; explicit keyword args or a value object; no trusting client-supplied ownership/financial/privilege fields.
- MUST calculate authoritative values server-side; no trusting client totals, prices, `role`, `user_id`, etc.; recompute.
- MUST make external side effects visible; not hide emails/jobs/events/API calls; dispatch jobs/notifications after commit; use outbox if critical; no external API inside DB transaction without partial-failure handling.
- MUST use transactions for related DB writes that must be atomic; MUST consider partial failure; MUST make retryable operations idempotent (unique keys, idempotency keys, status checks, already-done handling); no permanent retry indefinitely.
- Specific domain exceptions or explicit result; distinguish validation /domain / system; no `rescue Exception`.
- MUST NOT create a service for every trivial one-liner; no invented `Interactor`/`Dry`-style gem requirement; prefer project conventions.
- MUST test success, failure, transaction rollback, side effects, idempotency.

## 9. Views and frontend

- MUST keep business logic out of views; no DB queries in views; keep view data explicit; no secrets/sensitive data in HTML/JS; no embedding keys.
- MUST use ERB **escaped output `<%= %>`** for untrusted; MUST NOT use `raw`, `<%==`, `html_safe`, `safe_concat`, or `link_to` with untrusted raw HTML; `sanitize` with allowlist if HTML needed; encode per destination; no `javascript:`/unsafe href; `safe_join`.
- `content_for`, `yield`, partials, helpers; no giant partials; semantic HTML; accessibility (labels, keyboard, alt text); i18n `t`, `l`.
- `form_with`, `form_tag`, `form_for`; CSRF tokens retained; `button_to`; `link_to` safe; `stylesheet_link_tag`/`javascript_include_tag`; asset pipeline; project's frontend (Turbo/Stimulus/etc. **if present**, not assumed).
- `render`, `redirect_to`, layouts; `content_security_policy`; no inline unsafe scripts; `X-Content-Type-Options`, `X-Frame-Options`, CSP per project.

## 10. APIs

### 10.1 REST and HTTP

- Consistent documented resource naming; plural resources; correct methods + status; version public APIs when justified; `namespace`, `scope`.
- Validate + constrain input; paginate collections; `strong_parameters`; document authn/authz, request/response, error behaviour; no exposing internal DB structure or sensitive attributes; stable machine-readable error codes; safe messages; no stack traces/SQL/credentials/internals; `config. consider_all_requests_local = false`, `config.action_dispatch.show_exceptions`, no `render` raw exception.
- `respond_to`; `render json:`; `head`; `:status`; `:location`.

### 10.2 Responses

- Explicit response shape; reviewed `as_json` / `serializable_hash`; `only:`, `except:`, `methods`, `include`; `Jbuilder` / established serializer **if project uses**; no returning whole model without reviewing attributes; no secrets; consistent envelope (project-defined); pagination metadata; validation error structure; `ActionController::API` for API apps; `Vary`; ETag / `stale?` / `fresh_when` where useful.

### 10.3 API security

- Authenticate protected requests (project's mechanism; token auth for API; no `Warden`/`Devise` assumed); authorize each resource + action; no IDOR (check access not just existence); scope by tenant/owner; `config.hosts`; CORS explicit origins/methods (not `*` for credentialed; not invented gem); rate-limit auth + abuse endpoints where relevant; no trusting client ownership/role/tenant/privilege; `protect_from_forgery` for session browser apps; token expiration/rotation/revocation; `SecureRandom`; `ActiveSupport::MessageVerifier`; no secrets in query logs.

## 11. Ruby and Rails security

### 11.1 Input and output safety

- MUST treat request params, uploaded files, external API responses, imported data, env, queue messages as untrusted; validate at boundaries.
- MUST use ActiveRecord parameterized queries / safe query builder; **no string interpolation into SQL**; `where("name = ?", name)`, `where(name: name)`, `where("name = :name", name: name)`, `sanitize_sql`, `Arel` reviewed; no `find_by_sql` interpolation; `execute` carefully; no raw `connection.execute` with untrusted.
- MUST use `strong_parameters`; deliberate mass-assignment protection; no `params.permit!`; no `attributes=` untrusted; no `update(params)`.
- Validate + constrain uploads (size, type, content; `has_one_attached` etc. not inherently safe; `ActiveStorage` + service + validation; `Marcel`; no executing uploads; serve safely; no path traversal).
- Context-appropriate output escaping; ERB `<%= %>`; no `raw`/`html_safe` untrusted; `sanitize`; no `javascript:`; no SQL/HTML/shell injection; no template injection; `ERB.new` on untrusted no; no `eval`.
- Validate redirects + outbound URLs; no open redirect; SSRF protection for outbound (restrict hosts/protocols; `URI`, `Net::HTTP`, `Faraday`, `HTTParty` careful; no `open-uri` on untrusted; no `Marshal.load` / `YAML.load` on untrusted → `YAML.safe_load`, `JSON.parse`; `RubyMarshal` no).
- `Kernel#system`, backticks, `%x`, `Open3`, `exec`, `spawn`, `Shellwords`, `Dir`, `File` with user input: avoid; if needed, array form + `Shellwords` + no shell + validated paths; no `system("... #{x}")`.

### 11.2 Authentication and authorization

- Project's auth (don't assume Devise/Warden; if present, use supported); no  custom broken crypto; **no `Marshal`/`YAML.load` session payloads**; secure session cookies (`httponly`, `secure`, `same_site`, signed/encrypted, `secret_key_base`, `Rails.application.credentials`, `session_store`); no `Rails.application.config.session_store` weakening.
- `BCrypt`, `has_secure_password`, `ActiveSupport::SecurityUtils.secure_compare`; no plaintext passwords; password reset safe; `config.action_mailer` safe; `ActiveSupport::MessageVerifier`.
- Authorize every protected action server-side; least privilege; scope records; no relying on hidden fields; no `role` mass-assign; `protect_from_forgery`; CSRF not disabled; `config.force_ssl` production; `HostAuthorization`  `config.hosts`.
- `Rails.application.credentials`, `config/credentials.yml.enc`, `master.key` not committed, `Rails.application.credentials.secret_key_base`, `ENV`, no hardcoded secrets, no `secret_key_base` in source; `Rails.application.message_verifier`.

### 11.3 Browser and transport security

- HTTPS production; `config.force_ssl`; `config.action_dispatch.default_headers`; CSP; `X-Frame-Options`; `X-Content-Type-Options`; `Strict-Transport-Security`; `Referrer-Policy`; no disabling security;`Rails.application.config.action_controller.perform_caching` no security impact; `config.action_dispatch.show_exceptions`; `Rails.application.config.consider_all_requests_local = false` in prod; `config.public_file_server`; no detailed errors to users; `Rails.application.config.log_level`; `config.filter_parameters` + `Rails.application.config.filter_parameters` for passwords/tokens/secrets; no secrets in logs; `Rails.logger` sanitized; `Lograge` if used not exposing.

### 11.4 Secrets and sensitive data

- MUST NOT commit secrets, credentials, tokens, private keys, real personal data; `config/credentials.yml.enc` encrypted + `master.key` ignored + `RAILS_MASTER_KEY`; no committed `.env`, `secrets.yml`, `database.yml` populated secrets; `ENV`; `.gitignore`; synthetic test data.
- `filter_parameters`, no logging sensitive; `Rails.application.credentials`; `SECRET_KEY_BASE`, `DATABASE_URL`, no secrets in output; `git` no secrets; `config.active_record.encryption` reviewed; `encrypts`.
- MUST rotate exposed credentials promptly; least privilege; `bundle audit`; dependency review; `Rails.application.config.hosts`.

### 11.5 Dependencies

- Keep gems supported; review security advisories; `Gemfile.lock`; `bundle audit` / `bundler-audit` **if configured**; `bundle update` reviewed; no unpinned git sources; no git+fork unreviewed; check CVEs; no weakening.
- Rails-aware checks + static analysis **if configured** (Brakeman; don't invent); `bundle exec brakeman`; `bundle exec rubocop`; high-risk findings fixed or approved exception; `rubygems` safe sources (`https://rubygems.org`); `BUNDLE_FROZEN` / `bundle install --frozen`; `bundle check`.

## 12. Background jobs

- SHOULD use background jobs for work not blocking a web request (Active Job; adapter configured in project; not assumed).
- MUST make jobs idempotent where possible (repeated execution safe).
- `perform_later`, `perform_now`, `queue_as`, `set(wait:...)`, `set(queue:...)`; `retry_on`, `discard_on`, backoff, `attempts`, `MAX_ATTEMPTS`; no infinite retry permanent failure; sensible timeouts; `ActiveJob::TestHelper`.
- Pass small serializable args; model IDs/scalars; `GlobalID`; no sensitive payload; no secrets in payload/logs; handle deleted/changed records (`ActiveRecord::RecordNotFound`, `discard_on`, check inside); `GlobalID app`, `ActiveJob::Serializers`.
- Dispatch after DB commit when depending on committed state; `after_commit`; `enqueue_after_transaction_commit` where supported; not inside transaction without considering; no external side effects before commit.
- Scheduled commands / `rake` / scheduler safe to re-run; no overlap without guard; `config.active_job.queue_adapter`; project adapter (e.g. configured; not assuming Sidekiq); no inventing gems.
- Monitor failures/retries/latency (project tooling; not assumed); no sensitive payload; `Rails.application.config.active_job.*`.

## 13. Performance and caching

- MUST avoid unnecessary queries + object hydration hot paths; N+1; pagination; batching; indexes; `select`; `pluck`; `exists?`; `find_each`; memory.
- MUST avoid unbounded in-memory collections; `lazy`, `Enumerator`, `each_slice`, `in_batches`; GC; `freeze`; not retaining; `String#freeze`; no huge `to_a`.
- MAY use `Rails.cache`, fragment caching, `Rails.cache.fetch`, `remember`, `touch`, `cache_key`, `etag`, `stale?`, `fresh_when`, Russian-doll; `expires_in`; correct cache key incl. tenant/locale/permission/version; no caching sensitive user data under shared keys; invalidation; `Rails.cache.clear` deploy; not trting cache as authoritative; cache adapter project-configured; not assuming Redis/Memcached.
- Profile before speculative optimization; not inventing gems; benchmark; `EXPLAIN`; `rack-mini-profiler` if present; `GC`, `memory_profiler` if present; `ActiveSupport::Notifications`; `Rails.application.config.perform_caching`; `config.cache_store`; `config.eager_load`; long-running `rails runner` / workers memory + reload; `ActionController::Live` reviewed.

## 14. Testing

- MUST add/update automated tests for changed behaviour; test observable behaviour not internals; success + failure + validation + authz + error paths; deterministic, isolated, readable, fast; no weakening/deleting/skipping.
- Use the project's framework — **Minitest** (Rails default) or **RSpec**; don't invent; `bin/rails test`, `rails test`, `bundle exec rspec`; project commands; no claiming passed without running.
- `ActiveSupport::TestCase`, `ActionDispatch::IntegrationTest`, `ActionDispatch::SystemTestCase` (+ Capybara system tests if configured), `ActiveJob::TestHelper`, `ActiveSupport::Testing::TimeHelpers` (`travel_to`, `travel`, `freeze_time`), `Minitest::Mock`.
- Fixtures vs **FactoryBot** if project; `factory_bot_rails`; synthetic data; `Faker` if configured; no real PII; `DatabaseCleaner`/transactions; `rails test` DB setup; `spec/rails_helper`.
- **Fake external systems** with project's approach; `ActiveJob::TestHelper` (`assert_enqueued_with`, `perform_enqueued_jobs`); `ActionMailer::TestCase` / `ActionMailer::Base.deliveries`; `WebMock` / `VCR` **if configured**; no network in tests unless controlled; `stub`, `mock`; no excessive mocking of code under test.
- Test observable: status, rendered, DB changes, jobs, mail, callbacks effects; test security + authz + tenant isolation; test transactions + concurrency where relevant; `sleep` no; `travel`.
- Security testing + `Brakeman` + dependency checks **if configured**; don't weaken; coverage policy not assertion-free.

## 15. Tooling

Use the project's established tools; don't install every tool; **if configured**:

| Tool | Purpose |
|---|---|
| RuboCop or Standard (`standardrb`) | Formatting + linting (`.rubocop.yml` / `.standard.yml`) |
| Brakeman | Rails security static analysis |
| bundler-audit (`bundle audit` / `bundle-audit`) | Gem vulnerability checks |
| Minitest / RSpec | Automated tests |
| SimpleCov | Coverage (policy; not assertion-free) |
| Sorbet / Steep + RBS | Type checking if configured |
| `rails` / `bin/rails`, `bin/setup`, `bin/dev` | App tooling |
| `ruby -c`, `ruby -w` | Syntax + warnings checks |

Example commands, **if configured**:

```bash
bundle install
bundle exec rubocop
bundle exec standardrb
bundle exec brakeman
bundle exec bundler-audit check
bin/rails test
bundle exec rspec
bundle check
ruby -c <file.rb>
```

Formatting commands that modify files MUST be reviewed before committing. MUST NOT assume a command/tool exists; check `Gemfile`, `bin/`, `Rakefile`,`.rubocop.yml`, CI. Per `.agent/git.md`, run relevant validation before committing and report exact commands + actual results.

## 16. Configuration and deployment

- `Rails.env`, `RAILS_ENV`, `config/environments/{development,test,production, staging}.rb`, `config/application.rb`, `config/initializers`, `config/routes.rb`, `config/database.yml`, `config/secrets` no; `Rails.application.config`.
- Separate dev/test/staging/prod config; no committed populated `.env`, `config/master.key`, `credentials.yml.enc` key, `secret_key_base`, DB passwords; `Rails.application.credentials`, `RAILS_MASTER_KEY`, `SECRET_KEY_BASE`, `DATABASE_URL`, `ENV`, `config.filter_parameters`; no   `dotenv` invented; if `dotenv` used, no committed real `.env`.
- `config.force_ssl`, `config.eager_load`, `config.cache_classes`, `config.cache_store`, `config.active_job.queue_adapter`, `config.action_mailer`, `config.active_storage`, `config.action_dispatch`, `config.action_controller.default_protect_from_forgery`, `config.session_store`, `config.hosts`, `config.log_level`, `Rails.application.config.log_tags`.
- Production no detailed errors; `config.consider_all_requests_local = false`; `config.action_dispatch.show_exceptions`; `config.action_view.raise_on_missing_translations` reviewed; `Rails.application.config.secret_key_base`; `config.action_controller.perform_caching`; `RAILS_SERVE_  STATIC_FILES`, `RAILS_LOG_TO_STDOUT`.
- `bin/rails db:migrate`, `db:prepare`, `assets:precompile`, `app:update` reviewed; `RAILS_ENV=production`; `rails runner`; `bin/rails s`; no destructive prod operations without approval; `config.active_record.migration_error`; `db/schema.rb`.
- Pipeline: `bundle check`; `bundle install --frozen`; `bundle exec rubocop`; `bundle exec brakeman`; `bin/rails test` / `rspec`; `bundle audit`; `bin/rails db:migrate` safe + rollback; asset precompile; `BUNDLE_FROZEN`; `bundle exec ruby -c`; no secrets in logs; `RAILS_MASTER_KEY` secret store.
- Rollback + recovery; backups; expand-contract; restart/reload `puma` / background workers; `RAILS_MAX_THREADS`, `WEB_CONCURRENCY`; health checks; `Rails.application.config.action_dispatch.hosts`; `config.force_ssl`.
- MUST identify migration, config, queue, cache, deployment impact.

## 17. Bundler

- MUST use Bundler; `Gemfile`; `gem`; `source "https://rubygems.org"`; `ruby` directive matching `.ruby-version`; `~>`, `>=`, `<`, `=`, `!=` constraints sensibly; `group`, `require`, `platforms`.
- **MUST commit `Gemfile.lock` for applications**; reproducible `bundle install --frozen` / `BUNDLE_FROZEN`; `bundle check`.
- `bundle exec`; `bundle update` reviewed (not blanket); `bundle outdated`;  no unpinned git sources; `git:`, `branch:`, `ref:` reviewed + locked; no secrets in `Gemfile`; `BUNDLE_*` env no secrets committed.
- `bundle audit` / `bundler-audit`; `bundle update --conservative`; review maintenance/license/security; no duplicate-capability gems without benefit; remove unused; no incidental major upgrades; `bundle binstubs`; `bin/`.
- No new dependencies without task requirement + approval per `.agent/basic-standard.md` / `.agent/git.md`; no inventing gem availability.

## 18. Ruby-specific review checklist

Reviewers and AI agents MUST evaluate:

- [ ] Ruby version + framework version compatibility (`.ruby-version`, `Gemfile`, `Gemfile.lock`).
- [ ] Correct layer owns behaviour; controllers thin; services focused; no business logic in views.
- [ ] `strong_parameters`; no mass assignment; no `params.permit!`; no trusting client ownership/role/privilege/financial fields.
- [ ] Authn + authz + tenant/owner scoping server-side; CSRF; no IDOR.
- [ ] No SQL string interpolation; parameterized queries; safe `YAML.safe_load` (no `YAML.load`); no `Marshal.load` untrusted; no `eval`; no unsafe shell.
- [ ] Output escaped; no `raw`/`html_safe` untrusted; `sanitize`; no XSS.
- [ ] No secrets committed; `credentials`/`master.key`/`secret_key_base` safe; `filter_parameters`; no secrets in logs; `config.force_ssl`.
- [ ] N+1 avoided; `includes`; pagination; `find_each`/`in_batches`; indexes; no unbounded queries.
- [ ] DB constraints + transactions + concurrency (`unique`, `with_lock`, `lock_version`, `after_commit`) considered.
- [ ] Migrations reversible; no editing applied; safe prod; expand-contract; batch backfill; no destructive without approval.
- [ ] Exceptions specific; nothing swallowed; `StandardError`; no `rescue Exception`; no exposing internals; no exceptions for control flow.
- [ ] Jobs idempotent; `retry_on`/`discard_on`; serializable; after-commit; no sensitive payload.
- [ ] Caching safe; keys; invalidation; no sensitive caching.
- [ ] Tests added; observable; success/failure/validation/authz/security; deterministic; no weakened tests; no unrun claims.
- [ ] Formatter + linter + type check + security + dependency checks run **if configured**; no invented tools; results reported.
- [ ] `Gemfile.lock`; no unreviewed new/unpinned gems; no major incidental upgrades; `bundle audit`.
- [ ] `.agent/ruby/overrides.md` + repo conventions respected; deviations explained; docs/config/deploy/rollback impact addressed.
- [ ] Per `.agent/git.md` + `.agent/pull-request.md`: focused change; no secrets; validation evidence; PR content accurate.
