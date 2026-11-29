# CLI tools

All CLIs are thin wrappers around the services described in [usage.md](usage.md). In a consumer project they are available under `vendor/bin/`; in a clone of this repository run them as `php bin/<name>` after `composer install`.

The package ships with six small CLI helpers.

## `itp-context-summarize`

```shell
vendor/bin/itp-context-summarize path/to/src/DashboardView.php
```

## `itp-context-source-hints`

```shell
vendor/bin/itp-context-source-hints --root=examples/basic-domain --file=src/DashboardView.php
```

Outputs bounded JSON containing source-verified `#[Rule]` identifiers, annotated subjects, project-relative PHP file paths and SHA-256 digests. This is a **syntax-only, read-only** query; it does not autoload rule enums or execute project definitions. Missing, out-of-root, symlink-escaping and non-PHP paths are ignored with an explicit count. At most eight files of 1 MiB each and sixteen rules are returned; omitted hints remain visible in the result.

Use this after repository navigation (for example an `agent-map` candidate) before proposing the scope of a change, and again after approval for exact PHP files within scope. The identifiers are **leads, not proof**: inspect the owning enum's `verifiedBy`, `refs` (including ADRs) and `changeGuidance` before proposing edits to those paths. This command does not resolve that metadata, so it cannot invent it or grant mutation authority. No JavaScript/TypeScript rule annotation model is implied.

## `itp-context-validate`

```shell
vendor/bin/itp-context-validate 'Acme\Context\ArchitectureRules'
```

## `itp-context-generate`

```shell
vendor/bin/itp-context-generate Architecture SecurityBoundary src/Context Acme\\Context
```

This creates or extends:
- `src/Context/ArchitectureRules.php`

The generator only updates the enum: it adds the new case plus a matching `getDefinition()` arm and seeds `statement`, `owner`, `rationale`, `verifiedBy`, and `refs` placeholders so new rules start with a fuller definition.

## `itp-context-export`

```shell
vendor/bin/itp-context-export var/itp-context src --exclude=vendor --exclude=tests
```

The export contains:
- `index.md` with an overview of all exported symbols
- one markdown file per annotated PHP symbol under `php/`
- compact frontmatter fields for `id`, `title`, `source_path`, `kind`, `rule_ids`, `owners`, `refs`, `verified_by`, `annotated_methods` and `rule_count`

## `itp-context-query`

```shell
vendor/bin/itp-context-query var/itp-context --rule-id='Acme\Context\ArchitectureRules::I18n'
vendor/bin/itp-context-query var/itp-context --owner='Team-Architecture'
vendor/bin/itp-context-query var/itp-context --text='i18n'
```

For small libraries, prefer a tiny export with a few high-value symbols over exhaustive annotation. The goal is context density, not full documentation coverage.
