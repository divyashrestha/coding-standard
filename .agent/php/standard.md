---
applies_to:
  - PHP
  - Laravel
  - Laravel applications
audience:
  - developers
  - reviewers
  - AI coding assistants
document_id: php-laravel-engineering-standard
document_title: PHP and Laravel Engineering Standard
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

# PHP and Laravel Engineering Standard

## 1. Scope and precedence

This standard applies to PHP code in repositories governed by
`.agent/agent.md`.

It is a language-specific implementation of `.agent/basic-standard.md`.

When rules conflict, apply this precedence:

1. Security, privacy, correctness, and explicit task requirements.
2. Repository-specific instructions and `.agent/php/overrides.md`.
3. This PHP and Laravel standard.
4. `.agent/basic-standard.md`.

Do not change an established project convention merely to satisfy this
standard. If a deviation is necessary, explain it in the completion report.

## 2. Project discovery

Before changing PHP code, inspect:

1. PHP version from `composer.json`, platform configuration, and runtime
   configuration.
2. Laravel version from `composer.json` and `composer.lock`.
3. Existing architecture, namespaces, and naming conventions.
4. Existing test framework and test commands.
5. Formatter, linter, static-analysis, security, and CI configuration.
6. Supported databases, cache stores, queue drivers, filesystem disks, and
   deployment targets.
7. Required PHP extensions and Composer platform requirements.

Do not upgrade PHP, Laravel, Composer packages, extensions, or infrastructure as part of an unrelated task.

Do not assume a Composer package, PHP extension, Laravel feature, database
feature, environment variable, or API is available without evidence from the
repository.

## 3. PHP language standards

### 3.1 Version compatibility

- MUST use syntax supported by the project's minimum PHP version.
- MUST NOT use typed properties, union types, enums, readonly properties, or other version-specific features unless the supported PHP version permits them.
- SHOULD use modern PHP features when they improve clarity and are supported.
- MUST avoid deprecated language features and APIs.
- MUST use Composer autoloading rather than custom `include` or `require`
  paths for application classes.

### 3.2 Files and namespaces

- MUST begin PHP source files with `<?php`.
- MUST NOT use the short opening tag `<?`.
- MUST declare strict types in new PHP source files where compatible with the
  project convention:

```php
<?php

declare(strict_types=1);
```

- MUST use namespaces for application classes.
- MUST follow PSR-4 autoloading.
- MUST use one class, interface, trait, or enum per file where practical.
- MUST match namespace and directory structure to Composer autoloading.

### 3.3 Naming

- MUST use `PascalCase` for classes, interfaces, traits, and enums.
- MUST use `camelCase` for methods, functions, variables, and properties.
- MUST use `UPPER_SNAKE_CASE` for constants when consistent with the project.
- MUST use descriptive, domain-oriented names.
- MUST use verbs for action-oriented methods.
- MUST avoid unclear abbreviations and misleading names.
- SHOULD use singular class names for individual domain concepts.

```php
<?php

declare(strict_types=1);

namespace App\Services\Orders;

final class CalculateOrderTotal
{
    public function handle(Order $order): int
    {
        return $order->items->sum(
            fn (OrderItem $item): int => $item->quantity * $item->unit_price
        );
    }
}
```

The example assumes money is stored in integer minor units. Use the project's
established money representation.

### 3.4 Formatting

- MUST follow PSR-12 or the repository's configured PHP formatter.
- MUST use consistent indentation, normally four spaces.
- MUST use one statement per line.
- MUST use consistent brace placement.
- MUST remove trailing whitespace.
- SHOULD keep lines within the repository's configured line-length limit.
- MUST use the repository formatter rather than manually introducing
  conflicting formatting rules.

### 3.5 Types and contracts

- SHOULD declare parameter and return types.
- SHOULD use typed properties where supported.
- SHOULD use nullable, union, intersection, and PHPDoc generics only when
  appropriate and supported by project tooling.
- MUST avoid `mixed` when a more precise type is practical.
- MUST avoid weak or ambiguous return contracts.
- SHOULD use value objects or domain types when primitive values cannot
  express important invariants.
- MUST document array shapes and complex data contracts with PHPDoc when
  native types cannot express them.

```php
public function findActiveUser(int $userId): ?User
{
    return User::query()
        ->whereKey($userId)
        ->where('active', true)
        ->first();
}
```

### 3.6 Methods and control flow

- MUST keep methods focused on one responsibility.
- MUST avoid deeply nested conditionals.
- SHOULD use guard clauses when they improve readability.
- SHOULD avoid excessive method parameters; use a Form Request, DTO, or value
  object when a group of values forms a meaningful concept.
- MUST avoid hidden side effects.
- SHOULD prefer explicit dependencies over service-locator access in domain
  logic.
- MUST use strict comparisons (`===` and `!==`) unless loose comparison is
  deliberately required and documented.
- MUST validate array keys and external input before use.

### 3.7 Classes and object design

- MUST give classes one cohesive responsibility.
- SHOULD favour composition over inheritance where appropriate.
- MUST avoid god classes and unrelated utility classes.
- SHOULD use interfaces at meaningful boundaries, especially where
  substitution or testing benefits.
- MUST avoid unnecessary traits and trait-based state sharing.
- MUST avoid static mutable state.
- SHOULD use dependency injection for services and external dependencies.
- MUST avoid unnecessary abstraction and over-engineering.

### 3.8 Exceptions

- MUST throw and catch specific exception types where practical.
- MUST NOT silently swallow exceptions.
- MUST NOT catch `Throwable` broadly unless operating at a deliberate application boundary with a defined recovery or reporting strategy.
- MUST preserve exception context when rethrowing.
- MUST distinguish validation failures, expected domain failures, and unexpected system failures.
- MUST NOT expose stack traces, SQL, credentials, or internal exception messages to end users.
- SHOULD log handled failures with useful, non-sensitive context.
- MUST NOT use exceptions for ordinary conditional control flow.

## 4. Laravel architecture

### 4.1 Component responsibilities

| Component | Primary responsibility |
|---|---|
| Route | Map an HTTP method and URI to application behaviour |
| Middleware | Cross-cutting HTTP request and response concerns |
| Controller | Coordinate HTTP requests and responses |
| Form Request | Validate and authorize incoming request data |
| Eloquent model | Persistence, relationships, casts, and cohesive domain behaviour |
| Policy / Gate | Authorization decisions |
| Service / Action | A meaningful application operation or workflow |
| Job | Asynchronous or deferred work |
| Event / Listener | Decoupled reaction to application events |
| Notification / Mail | User communication |
| Resource | API response transformation |
| DTO / Value object | Explicit data contracts and domain values |
| Command | Console or scheduled application operation |

These are guidelines, not a requirement to create every component type.
Introduce a layer only when it improves clarity, reuse, testability, or separation of concerns.

### 4.2 Application design

- MUST keep controllers focused on request coordination.
- MUST keep business workflows out of Blade templates.
- MUST avoid database queries in views.
- MUST keep models cohesive and avoid turning them into dumping grounds for
  unrelated workflows.
- SHOULD use Form Requests for non-trivial request validation and
  authorization.
- SHOULD extract complex workflows into actions, services, or domain objects.
- MUST avoid duplicating business rules across controllers, jobs, commands,
  and API endpoints.
- SHOULD use Laravel conventions before creating custom frameworks or
  abstractions.
- MUST avoid circular dependencies between application layers.

### 4.3 Directory organisation

Use the standard Laravel structure. Add directories only when the application needs them.

```text
app/
  Console/
  Events/
  Exceptions/
  Http/
    Controllers/
    Middleware/
    Requests/
    Resources/
  Jobs/
  Listeners/
  Mail/
  Models/
  Notifications/
  Policies/
  Providers/
  Services/       # when service classes are used
  Actions/        # when action classes are used
  Data/           # when DTOs or data objects are used
```

Do not move conventional Laravel files merely to match this example.
Directory and namespace choices MUST match Composer autoloading and the
project's Laravel version.

## 5. HTTP layer

### 5.1 Routing

- SHOULD prefer resource routes for conventional CRUD operations.
- MUST use meaningful route names.
- MUST use HTTP methods according to their semantics.
- SHOULD avoid excessive route nesting.
- MUST apply appropriate authentication, authorization, throttling, and   middleware.
- MUST version public APIs when compatibility requirements justify it.
- MUST NOT place complex business logic in route closures.
- SHOULD organise route files by application area or API version when they grow.
- SHOULD use `Route::resource()` for conventional web CRUD endpoints and `Route::apiResource()` for conventional JSON API CRUD endpoints.
- MUST use `only()` or `except()` to expose only required resource actions.
- MUST NOT manually declare individual HTTP-method routes when a standard resource route expresses the same intent.
- MAY use custom routes only for operations that do not fit conventional resource semantics, such as `POST /orders/{order}/cancel`.

### 5.2 Controllers

- MUST keep controller actions small and focused.
- MUST validate request data before using it.
- MUST authorize access to protected actions and resources.
- MUST scope resource lookup to the authenticated user's permitted records
  where ownership or tenancy applies.
- MUST return appropriate HTTP status codes and response types.
- SHOULD delegate complex workflows to an application service or action.
- MUST NOT trust client-supplied role, owner, tenant, or privilege fields.
- MUST NOT expose internal exception details.
- SHOULD use route model binding carefully and ensure authorization is still enforced.

### 5.3 Form Requests

- SHOULD use Form Request classes for reusable or non-trivial validation.
- MUST define authorization behaviour explicitly in Form Requests when they own that responsibility.
- MUST validate all untrusted input.
- MUST use validated data rather than passing the entire request payload into persistence operations.
- MUST NOT treat validation as a replacement for authorization.

```php
final class StoreUserRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()?->can('create', User::class) ?? false;
    }

    public function rules(): array
    {
        return [
            'name' => ['required', 'string', 'max:120'],
            'email' => ['required', 'email', 'max:255'],
        ];
    }
}
```

## 6. Eloquent and database

### 6.1 Models

- MUST define relationships accurately.
- MUST use explicit casts for dates, booleans, enums, and other structured
  attributes where appropriate.
- MUST protect mass assignment using `$fillable` or `$guarded` deliberately.
- MUST validate application input before persistence.
- MUST avoid complex workflows in model observers and callbacks.
- MUST avoid unexpected side effects in accessors, mutators, and model events.
- SHOULD use scopes for reusable query conditions.
- SHOULD keep model methods cohesive with the model's domain responsibility.
- MUST consider race conditions for uniqueness and state transitions.
- MUST avoid exposing sensitive attributes through serialization.

```php
final class User extends Authenticatable
{
    protected $fillable = [
        'name',
        'email',
    ];

    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'active' => 'boolean',
        ];
    }

    public function orders(): HasMany
    {
        return $this->hasMany(Order::class);
    }

    public function scopeActive(Builder $query): Builder
    {
        return $query->where('active', true);
    }
}
```

Adapt casts and relationship return types to the Laravel and PHP versions used by the project.

### 6.2 Query efficiency

- MUST avoid N+1 queries.
- SHOULD use eager loading with `with()` or `load()` when appropriate.
- SHOULD use `exists()` for existence checks.
- SHOULD use `value()` or `pluck()` when full model hydration is unnecessary.
- MUST paginate potentially large user-facing collections.
- MUST use chunking or cursor-based processing for large datasets where appropriate.
- MUST avoid queries inside loops when they can be consolidated.
- SHOULD inspect query plans for slow or high-volume queries.
- MUST avoid loading unbounded datasets into memory.
- SHOULD select only required columns when safe and useful.

```php
$users = User::query()
    ->with('orders')
    ->where('active', true)
    ->paginate(25);
```

### 6.3 Integrity and concurrency

- MUST add indexes for important lookup, join, uniqueness, and ordering patterns based on actual query needs.
- MUST add foreign keys where relational integrity requires them.
- MUST use database unique constraints for uniqueness requirements that must hold under concurrent requests.
- MUST use `NOT NULL`, check constraints, and other database constraints for critical invariants where supported.
- MUST use transactions for writes that must commit or roll back together.
- MUST consider row locking or other concurrency control for contested updates.
- MUST NOT assume application validation alone guarantees database integrity.

## 7. Migrations

- MUST use descriptive migration names.
- MUST NOT edit migrations already applied in shared or production
  environments; create a new migration instead.
- SHOULD make migrations reversible.
- MUST review generated SQL and operational impact for important schema changes.
- MUST plan large-table changes to avoid long locks and deployment downtime.
- MUST use an expand-and-contract approach for changes requiring  compatibility across application versions.
- MUST backfill large datasets in controlled batches rather than performing unbounded work in a schema migration.
- MUST consider rollback and recovery procedures before destructive changes.
- MUST NOT drop or rewrite production data without explicit approval and a verified backup or recovery plan.
- SHOULD separate schema changes from lengthy data migrations.

## 8. Services and actions

Use a service or action class when an operation has multiple steps, coordinates several objects, or represents a meaningful application workflow.

- MUST give each service or action a clear responsibility.
- SHOULD expose a simple, documented public interface.
- MUST make external side effects visible.
- MUST use transactions for related database writes that must be atomic.
- MUST consider partial failure between external systems and database commits.
- MUST make retryable operations idempotent where possible.
- SHOULD use after-commit processing or an outbox pattern for critical external side effects.
- MUST NOT create a class for every trivial one-line operation without a clear benefit.
- MUST test success, failure, and partial-failure behaviour.

```php
final class PlaceOrder
{
    public function handle(User $user, array $items): Order
    {
        return DB::transaction(function () use ($user, $items): Order {
            $order = Order::create([
                'user_id' => $user->id,
                'status' => 'pending',
            ]);

            // Create order items using validated, authorized data.

            return $order;
        });
    }
}
```

Validate item identifiers, prices, stock, ownership, and totals on the server. Never trust client-supplied prices or calculated totals.

## 9. Blade and frontend

- MUST keep business logic out of Blade templates.
- MUST use Blade's escaped output syntax (`{{ }}`) for untrusted values.
- MUST NOT use unescaped output (`{!! !!}`) with untrusted content.
- SHOULD extract repeated markup into partials or components.
- SHOULD keep view data explicit.
- MUST avoid database queries from views.
- MUST use semantic HTML.
- SHOULD meet applicable accessibility requirements, including labels, keyboard access, and meaningful alternative text.
- MUST avoid embedding secrets or sensitive data in HTML or JavaScript.
- SHOULD organise CSS and JavaScript according to the project's frontend architecture.

```blade
<h1>{{ $user->name }}</h1>

@include('users.partials.summary', ['user' => $user])
```

If HTML sanitization is required, use a maintained sanitizer with an explicit allowlist. Escaping and sanitization are not interchangeable.

## 10. APIs

### 10.1 REST and HTTP

- MUST use consistent, documented resource naming.
- SHOULD use plural resource names.
- MUST use appropriate HTTP methods and status codes.
- SHOULD version public APIs when compatibility requirements justify it.
- MUST validate and constrain incoming parameters.
- MUST paginate collection endpoints.
- SHOULD support consistent filtering and sorting conventions where needed.
- MUST document authentication, authorization, request formats, response  formats, and error behaviour.
- MUST avoid exposing internal database structure or sensitive attributes.

### 10.2 Responses

- SHOULD use Laravel API Resources or an established serializer for explicit response transformation.
- MUST avoid returning entire Eloquent models without reviewing serialized attributes and relationships.
- MUST keep response shapes consistent.
- MUST document pagination metadata and validation error structures.
- MUST NOT expose stack traces, SQL, credentials, or internal exception details.
- SHOULD provide stable machine-readable error codes for clients.

```json
{
  "data": {
    "id": 101,
    "name": "Example User"
  }
}
```

The exact response envelope is project-defined.

### 10.3 API security

- MUST authenticate protected API requests.
- MUST authorize access to each protected resource and action.
- MUST prevent insecure direct object references by checking resource access,  not merely record existence.
- MUST validate token signature, issuer, audience, expiry, and intended use where applicable.
- MUST define token expiration, rotation, and revocation behaviour.
- MUST configure CORS with explicit allowed origins and methods.
- SHOULD rate-limit authentication, password reset, and other abuse-prone endpoints.
- MUST NOT trust client-supplied ownership, role, tenant, or privilege fields.

## 11. PHP and Laravel security

### 11.1 Input and output safety

- MUST treat client input, uploaded files, external API responses, and imported data as untrusted.
- MUST use Eloquent or parameterized query bindings for SQL.
- MUST NOT concatenate untrusted input into SQL.
- MUST use validated data and deliberate mass-assignment protection.
- MUST validate and constrain file uploads, including size, content, and permitted type.
- MUST use context-appropriate output escaping.
- MUST validate redirect destinations and outbound URLs.
- MUST protect against server-side request forgery by restricting outbound destinations and protocols.
- MUST validate values used in shell commands and avoid shell execution when a safer API exists.

```php
// Unsafe
DB::select("SELECT * FROM users WHERE email = '$email'");

// Safe: parameter binding
DB::select('SELECT * FROM users WHERE email = ?', [$email]);

// Safe: query builder
User::query()->where('email', $email)->first();
```

### 11.2 Authentication and authorization

- MUST use Laravel's supported authentication facilities or a well-maintained,  reviewed package.
- MUST use secure password hashing through Laravel's hashing facilities.
- MUST authorize every protected action on the server.
- MUST enforce least privilege.
- MUST scope records by tenant, account, or owner where applicable.
- MUST protect password reset and account recovery flows against abuse.
- MUST rotate or invalidate sessions appropriately after authentication and privilege changes.
- MUST use policies or gates consistently for resource authorization.

### 11.3 Browser and transport security

- MUST use HTTPS in production.
- MUST configure secure session cookies, including `Secure`, `HttpOnly`, and an appropriate `SameSite` policy.
- MUST retain CSRF protection for browser-based session-authenticated requests unless a specific endpoint architecture requires a reviewed alternative.
- SHOULD configure Content Security Policy.
- SHOULD configure appropriate security headers.
- MUST avoid unsafe HTML rendering and unsafe inline scripts where possible.
- MUST ensure trusted proxy configuration is correct before relying on forwarded headers or secure URL detection.

### 11.4 Secrets and sensitive data

- MUST keep credentials, private keys, tokens, and passwords out of source control.
- MUST NOT commit a populated production `.env` file.
- MUST use environment configuration and approved secret-management systems.
- MUST NOT log passwords, access tokens, session identifiers, private keys, or sensitive personal data.
- MUST restrict access to production secrets.
- MUST rotate exposed credentials promptly.
- MUST use synthetic data in tests and examples.
- MUST apply relevant data retention and deletion requirements.

### 11.5 Dependencies

- MUST keep dependencies supported and review security advisories.
- MUST run Composer dependency vulnerability checks in CI or an equivalent recurring process.
- SHOULD use a Laravel-aware security scanner or static-analysis rules appropriate to the project.
- MUST investigate and resolve high-risk findings before release or document an approved exception.
- MUST keep PHP, Laravel, and security-sensitive packages within supported versions.

## 12. Queues, jobs, and scheduling

- MUST use queues for work that should not block a web request, such as slow external calls, report generation, and bulk processing.
- MUST make jobs idempotent where possible because jobs may execute more than once.
- MUST define retry and backoff behaviour for transient failures.
- MUST avoid retrying permanent failures indefinitely.
- MUST set reasonable timeouts for external calls and jobs.
- MUST pass small, serializable job arguments, commonly model IDs or scalar values.
- MUST handle deleted or changed records safely.
- SHOULD use separate queues and priorities for workloads with different service requirements.
- MUST monitor queue latency, failures, and retry volume.
- MUST ensure job payloads and logs do not expose sensitive data.
- MUST ensure scheduled commands are safe to run more than once or use appropriate overlap prevention.
- SHOULD use after-commit dispatch for jobs that depend on committed database state.

## 13. Performance and caching

### 13.1 General performance

- MUST avoid unnecessary database queries and object hydration in hot paths.
- MUST paginate large collections.
- MUST batch large data processing.
- MUST use appropriate indexes based on measured query patterns.
- SHOULD profile before making speculative optimisations.
- MUST consider response time, memory use, database load, and queue throughput.
- SHOULD set timeouts and resource limits for external dependencies.

### 13.2 Caching

- MAY use Laravel cache, route cache, config cache, view cache, or HTTP caching where appropriate.
- MUST define cache expiration or invalidation behaviour.
- MUST avoid caching user-specific or sensitive data under shared keys.
- MUST include relevant tenant, locale, permission, and version context in cache keys where needed.
- SHOULD measure cache effectiveness and monitor stale-data risks.
- MUST NOT treat cache contents as the authoritative source of critical data.
- MUST ensure deployment processes rebuild or clear caches appropriately.

```php
$activeUsers = Cache::remember(
    'active-users:v1',
    now()->addMinutes(10),
    fn () => User::query()->where('active', true)->get()
);
```

### 13.3 Memory and long-running processes

- MUST avoid unbounded in-memory collections.
- SHOULD use `chunkById`, `lazyById`, cursor-based processing, or other appropriate batching for large datasets.
- MUST monitor memory use in queue workers and long-running commands.
- MUST account for stale application state in long-running workers after deployments.
- SHOULD avoid retaining large objects longer than needed.

## 14. Testing

- MUST add or update automated tests for changed behaviour.
- MUST test important success and failure paths.
- MUST test validation and boundary conditions.
- MUST test authorization and tenant isolation.
- MUST test security-sensitive behaviour.
- MUST test transaction and concurrency behaviour when relevant.
- MUST keep tests deterministic and independent.
- MUST NOT weaken or delete meaningful tests merely to make a change pass.
- SHOULD use the test framework already established in the repository.
- MUST assert observable behaviour rather than implementation details wherever practical.
- SHOULD use model factories and states consistently.
- SHOULD fake external systems using Laravel facilities where appropriate, such as `Http::fake()`, `Mail::fake()`, `Queue::fake()`, and `Eve nt::fake()`.
- MUST include tests for external integration failure paths.
- SHOULD avoid excessive mocking of the code under test.
- MUST ensure test data is isolated and cleaned up appropriately.

Use the test types appropriate to the project:

| Test type | Purpose |
|---|---|
| Unit | Small, isolated classes and methods |
| Feature | HTTP routes, middleware, validation, authorization, and responses |
| Integration | Multi-component workflows and external boundaries |
| Database | Persistence, constraints, and transaction behaviour |
| Job | Background job behaviour and retry conditions |
| Console | Artisan command behaviour |
| Browser / system | End-to-end user journeys where configured |
| Security | Access control and security-sensitive cases |

Coverage targets are project policy, not a substitute for test quality.
Coverage MUST NOT be increased by adding assertion-free tests or tests that only exercise implementation details.

## 15. Tooling

Use the project's established tools. Do not install every recommended tool by default.

| Tool | Purpose |
|---|---|
| Laravel Pint or PHP-CS-Fixer | Formatting |
| PHP_CodeSniffer | Coding-standard checks |
| PHPStan or Larastan | Static analysis |
| PHPUnit or Pest | Automated tests |
| Composer Audit | Dependency vulnerability checks |
| Rector | Assisted PHP upgrades and refactoring, with review |

Example commands, if configured:

```bash
./vendor/bin/pint --test
./vendor/bin/phpstan analyse
./vendor/bin/pest
composer audit
```

For projects using PHPUnit:

```bash
./vendor/bin/phpunit
```

Formatting commands that modify files MUST be reviewed before committing.

## 16. Configuration and deployment

- MUST separate development, testing, staging, and production configuration.
- MUST NOT commit populated environment files containing secrets.
- MUST use environment variables and approved secret-management mechanisms.
- MUST ensure production does not expose debug pages or detailed error output.
- MUST keep `APP_DEBUG=false` in production.
- SHOULD keep staging sufficiently similar to production to validate releases.
- MUST configure appropriate production logging and error monitoring.
- MUST document required environment variables and safe defaults.
- MUST review configuration changes for security and operational impact.
- MUST use Laravel configuration files for application configuration and avoid calling `env()` outside configuration files in cached production environments.

A production pipeline SHOULD perform:

1. Dependency installation using `composer install`.
2. Composer configuration validation.
3. Formatting and lint checks.
4. Static analysis.
5. Automated tests.
6. Dependency and application security checks.
7. Migration and build validation.
8. Frontend asset build where applicable.
9. Staging deployment and smoke tests where applicable.
10. Production approval, deployment, and health monitoring.

- MUST run relevant tests and quality checks before production deployment.
- MUST have a documented rollback or recovery strategy.
- MUST back up production data according to service recovery objectives.
- MUST plan schema changes for compatibility with rolling or zero-downtime deployments where required.
- MUST monitor error rates and critical workflows after deployment.
- MUST NOT run destructive production operations without explicit approval.
- MUST restart or reload long-running queue workers and application processes according to the deployment strategy.
- MUST handle Laravel caches deliberately during deployment.

## 17. Composer

- MUST use Composer for PHP dependency management.
- MUST commit `composer.lock` for applications.
- MUST review new packages for maintenance, compatibility, licensing, and security.
- MUST avoid dependencies that duplicate existing project capabilities without a clear benefit.
- MUST remove unused dependencies.
- MUST review breaking changes before upgrades.
- MUST declare required PHP extensions and package constraints accurately.
- MUST use appropriate dependency sections for production and development tools.
- MUST run tests and security checks after dependency changes.
- MUST NOT upgrade major framework versions as an incidental part of unrelated work.
- SHOULD use reproducible dependency installation in CI and deployment.

```bash
composer validate
composer install
composer audit
```

## 18. PHP-specific review checklist

Reviewers and AI agents MUST evaluate:

- [ ] PHP and Laravel version compatibility.
- [ ] Correct application layer owns the behaviour.
- [ ] Types, validation, and return contracts are appropriate.
- [ ] Authentication, authorization, and tenant isolation are correct.
- [ ] Eloquent queries avoid N+1, unbounded reads, and accidental full scans.
- [ ] Database constraints, transactions, and concurrency are considered.
- [ ] Migrations are safe, reversible where practical, and reviewed.
- [ ] SQL uses bindings or the query builder; no string-concatenated SQL.
- [ ] Blade output is escaped and sensitive data is not exposed.
- [ ] Jobs are idempotent, retry-safe, and use serializable payloads.
- [ ] Composer dependency and extension changes are justified.
- [ ] Relevant tests, formatting, static analysis, and security checks pass.
- [ ] Documentation, configuration, deployment, and rollback impact are addressed.
