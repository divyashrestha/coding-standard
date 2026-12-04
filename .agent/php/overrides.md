# PHP Project Overrides

These rules take precedence over `.agent/php/standard.md` for this repository.

## Runtime and dependencies

- PHP version: <version>
- Laravel version: <version>
- Package manager: Composer
- Database: <database and version>
- Queue driver: <driver>
- Cache driver: <driver>
- Test framework: PHPUnit or Pest

## Commands

```bash
composer install
./vendor/bin/pint --test
./vendor/bin/phpstan analyse
./vendor/bin/pest
composer audit
```

## Project conventions

- Use `app/Actions/` for single application operations.
- Use `app/Services/` for multi-step workflows.
- Use Form Requests for all non-trivial HTTP input validation.
- Use policies for resource authorization.
- Use API Resources for all external API responses.

## Approved exceptions

| Rule | Exception | Reason | Owner | Review date |
|---|---|---|---|---|
| Use Form Requests | Legacy controller validates inline | Compatibility with existing endpoint contract | <owner> | <date> |