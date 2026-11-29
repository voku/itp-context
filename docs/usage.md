# Usage

This guide walks through the library API step by step. The shipped example project under [`examples/basic-domain/`](../examples/basic-domain/) defines the same two rules (namespaced as `ItpContextExample\` instead of `Acme\`, with its own `changeGuidance` text); the CLI equivalents are in [cli.md](cli.md).

## What the package provides

A small PHP library for attaching architecture rules to code via PHP attributes and resolving those rules directly from typed enums.

It gives you:
- typed rule identifiers via enums
- repeatable `#[Rule(...)]` attributes for classes, methods and functions
- inline enum rule definitions with ownership, rationale, references and proof metadata
- validation helpers for broken or incomplete rule definitions
- summary output for annotated PHP symbols, including multiple symbols per file
- compact markdown context exports with searchable metadata for coding agents and repository assistants
- a small query helper for searching exported context by rule, owner, proof, refs or free text
- a small generator for bootstrapping new rule enums

## Why?

When architecture guidance only lives in ADRs and wikis, it drifts away from the code that is supposed to follow it.

`itp-context` keeps the rule identifier, definition, and supporting context references together in one typed enum instead of splitting them across sibling catalog files. That gives you a compact way to:
- attach architecture intent to classes, methods and functions
- validate whether enum cases still expose usable definitions
- summarize relevant architecture context for one PHP file

The goal is to add context **without burning tokens**:
- prefer a few broad, high-signal rules over many narrow ones
- annotate central symbols, not every class in the tree
- export compact markdown that is easy for humans and LLMs to scan

## 1. Create a rule enum in your project

```php
<?php

declare(strict_types=1);

namespace Acme\Context;

use Acme\Tests\I18nTest;
use ItpContext\Contract\RuleIdentifier;
use ItpContext\Enum\Tier;
use ItpContext\Model\RuleDef;

enum ArchitectureRules implements RuleIdentifier
{
    case ViewAbstraction;
    case I18n;

    public function getDefinition(): RuleDef
    {
        return match ($this) {
            self::ViewAbstraction => new RuleDef(
                statement: 'Use a dedicated view abstraction for rendering.',
                tier: Tier::Standard,
                owner: 'Team-Architecture',
                rationale: 'A dedicated view layer keeps rendering concerns isolated from domain and controller code.',
                refs: ['docs/adr/view-abstraction.md', 'docs/ui/rendering.md'],
                changeGuidance: 'Read docs/adr/view-abstraction.md before changing rendering boundaries.',
            ),
            self::I18n => new RuleDef(
                statement: 'Use locale-aware formatting and translated UI labels.',
                tier: Tier::Standard,
                owner: 'Team-Architecture',
                rationale: 'Locale-aware rendering avoids user-facing regressions once the UI contains translated labels and formatted values.',
                verifiedBy: [I18nTest::class],
                refs: ['docs/adr/i18n.md'],
            ),
        };
    }
}
```

Use `refs` for the context you want nearby: ADRs, docs, design notes, diagrams, tickets or related code.

Optionally set `changeGuidance` on a rule to tell a reader what to do before changing the protected symbol (for example which ADR to read). It is advisory text, shown as `**When changing:**`, and never an enforcement mechanism.

## 2. Annotate your code

Keep annotations selective: tag the classes or methods where architecture context changes decisions, not every file.

```php
<?php

declare(strict_types=1);

namespace Acme\Ui;

use Acme\Context\ArchitectureRules;
use ItpContext\Attribute\Rule;

#[Rule(ArchitectureRules::ViewAbstraction)]
final class DashboardView
{
    #[Rule(ArchitectureRules::I18n)]
    public function render(): string
    {
        return 'ok';
    }
}
```

## 3. Validate the enum definitions

```php
<?php

declare(strict_types=1);

use Acme\Context\ArchitectureRules;
use ItpContext\Service\Validator;

$errors = (new Validator())->validateEnumClass(ArchitectureRules::class);
```

Validation walks every enum case and calls `getDefinition()`, so broken match arms or incomplete inline definitions fail in one place.

## 4. Summarize one file

```php
<?php

declare(strict_types=1);

use ItpContext\Service\Summarizer;

$output = (new Summarizer())->summarize(__DIR__ . '/src/Ui/DashboardView.php');
```

Example output:

```text
# Context: DashboardView

### [INFO] Use a dedicated view abstraction for rendering.
- **ID:** `Acme\Context\ArchitectureRules::ViewAbstraction`
- **Why:** A dedicated view layer keeps rendering concerns isolated from domain and controller code.
- **Owner:** Team-Architecture
- **Refs:** docs/adr/view-abstraction.md, docs/ui/rendering.md
- **When changing:** Read docs/adr/view-abstraction.md before changing rendering boundaries.

## Method: `render`
### [INFO] Use locale-aware formatting and translated UI labels.
- **ID:** `Acme\Context\ArchitectureRules::I18n`
- **Why:** Locale-aware rendering avoids user-facing regressions once the UI contains translated labels and formatted values.
- **Owner:** Team-Architecture
- **Proof:** Acme\Tests\I18nTest
- **Refs:** docs/adr/i18n.md
```

## Resolve the rules that apply to a set of files

```php
<?php

declare(strict_types=1);

use ItpContext\Service\ApplicableRuleResolver;

$rules = (new ApplicableRuleResolver())->resolveFiles([
    __DIR__ . '/src/Database.php',
    __DIR__ . '/src/UserRepository.php',
]);

foreach ($rules as $rule) {
    echo $rule->ruleId, ': ', $rule->statement, "\n";
    echo '  applies to: ', implode(', ', $rule->subjects), "\n";
}
```

`ApplicableRuleResolver` is stateless: it reads the `#[Rule]` attributes of the given files with the `TokenParser`, resolves each `RuleIdentifier` case to its `RuleDef` and returns every rule **once** (sorted by rule id) as an `ApplicableRule` with `ruleId`, `statement`, `changeGuidance`, `refs` and the annotated `subjects` (`Class`, `Class::method` or function names). Files without annotations contribute nothing. A rule id that cannot be resolved to an enum case (for example because the enum is not autoloadable) throws a `RuntimeException`.

### Show the applicable rules in the PHPStan agent report

Install [`voku/phpstan-agent-format`](https://github.com/voku/phpstan-agent-format) next to this package and enable the integration:

```neon
includes:
    - vendor/voku/phpstan-agent-format/extension.neon

parameters:
    errorFormat: agent

    agentFormat:
        itpContext: true
```

`vendor/bin/phpstan analyse` then appends one advisory `architecture[<rule id>]` notice per rule that applies to **the files in which PHPStan reports issues**: a green run gets no notices, and an issue in a file without `#[Rule]` gets none either. Each rule is reported once, however many affected files carry it. No Git, no diff and no state file are involved, and notices never change PHPStan's exit code. See the [formatter's documentation](https://github.com/voku/phpstan-agent-format#architecture-context-from-vokuitp-context) for output formats and redaction.

## 5. Export agent-friendly context for a source tree

```php
<?php

declare(strict_types=1);

use ItpContext\Service\ContextExporter;

$report = (new ContextExporter())->export(
    outputDir: __DIR__ . '/var/itp-context',
    sourceDirs: [__DIR__ . '/src'],
    excludePaths: ['vendor', 'tests'],
);
```

This writes:
- `var/itp-context/index.md`
- one markdown file per annotated PHP symbol under `var/itp-context/php/`

The export is intentionally lean:
- annotate only the few symbols that carry important architecture context
- use broad rules that stay stable as the code evolves
- keep frontmatter small: `id`, `title`, `source_path`, `kind` and `rule_ids`

This repository dogfoods that approach with a few high-signal `ItpContext\Context\PackageRules` annotations on core services, and a committed self-export snapshot lives under [`docs/package-export/`](package-export/index.md).

That `docs/package-export/` tree is meant to be a ready-made reference for coding agents: it shows the compact export shape, the searchable metadata (`owners`, `refs`, `verified_by`, `annotated_methods`) and the level of abstraction that keeps context useful without wasting tokens.
