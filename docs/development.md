# Development

## Tests

```shell
composer phpstan
composer test
# strict mutation run with uncovered code and example sources included
composer infection
```

There is also a package smoke check in [`tests/smoke/package_smoke.php`](../tests/smoke/package_smoke.php).

## Local Development

If you want to test the package before publishing it, use a Composer path repository in a separate project:

```json
{
    "require": {
        "voku/itp-context": "*@dev"
    },
    "repositories": [
        {
            "type": "path",
            "url": "../itp-context",
            "options": {
                "symlink": false
            }
        }
    ],
    "minimum-stability": "dev",
    "prefer-stable": true
}
```

Then install it via Composer:

```shell
composer install
```

After that the package CLIs are available in the consumer project via:

```shell
vendor/bin/itp-context-validate 'Acme\Context\ArchitectureRules'
vendor/bin/itp-context-summarize src/Ui/DashboardView.php
vendor/bin/itp-context-export var/itp-context src --exclude=vendor --exclude=tests
vendor/bin/itp-context-query var/itp-context --rule-id='Acme\Context\ArchitectureRules::I18n'
```

## Project Structure

This package only contains generic framework code under the `ItpContext\\` namespace.

Your project-specific files stay in your own codebase, for example:
- `src/Context/ArchitectureRules.php`

A minimal example project is included under [`examples/basic-domain`](../examples/basic-domain/), and the repository's self-export snapshot lives under [`docs/package-export`](package-export/index.md).

The example project also includes sample context docs under `examples/basic-domain/docs/`, including ADR-style notes referenced from the enum definitions.

## Portable agent skills

This repository keeps one shared, repo-owned coding-agent skill under [`docs/skills/itp-context.md`](skills/itp-context.md).

Agent-specific entrypoints stay thin and point back to that file:
- `AGENTS.md`
- `.github/copilot-instructions.md`
- `CODEX.md`
- `CLAUDE.md`
- `GEMINI.md`

That keeps the actual guidance in one place while still exposing it to different agent runtimes.
