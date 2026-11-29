[![Latest Stable Version](https://poser.pugx.org/voku/itp-context/v/stable)](https://packagist.org/packages/voku/itp-context)
[![Total Downloads](https://poser.pugx.org/voku/itp-context/downloads)](https://packagist.org/packages/voku/itp-context)
[![License](https://poser.pugx.org/voku/itp-context/license)](https://packagist.org/packages/voku/itp-context)

# 🎯 itp-context

**Your coding agent keeps breaking architecture rules that only live in people's heads or a wiki; itp-context puts those rules on the PHP code itself as typed enums and `#[Rule]` attributes, so the agent reads the rule, its owner, its proof and what to do before changing it from the file it is about to edit.**

You get:

- **Typo-safe rules that fail loudly:** rule ids are enum cases and their definitions are `RuleDef` match arms on the same enum. `itp-context-validate` prints `OK` or exits `1` naming the broken case, for example a `Tier::Critical` rule without `verifiedBy` proof.
- **The same context for the same source:** `itp-context-summarize` prints one file's rules as markdown, and `itp-context-export` writes a markdown tree with searchable frontmatter. This repository's own export under [`docs/package-export/`](docs/package-export/index.md) is checked byte for byte against a fresh export by `ContextExporterTest`.
- **Hints without running project code:** `itp-context-source-hints` emits bounded JSON (`"authority": "none"`, `"resolution": "syntax_only"`) with the rule ids, annotated subjects and a SHA-256 digest per file. It never autoloads or executes rule enums; the ids are leads, not proof.

> Works with [Agent Loop](https://github.com/voku/agent-loop) — a deterministic, local-first workflow for coding agents — and on its own in any PHP project.

## Quickstart

Try the shipped example project in a clone:

```shell
git clone https://github.com/voku/itp-context.git && cd itp-context
composer install
php bin/itp-context-validate 'ItpContextExample\Context\ArchitectureRules'   # OK
php bin/itp-context-summarize examples/basic-domain/src/DashboardView.php
```

```text
# Context: DashboardView

### [INFO] Use a dedicated view abstraction for rendering.
- **ID:** `ItpContextExample\Context\ArchitectureRules::ViewAbstraction`
- **Why:** A dedicated view layer keeps rendering concerns isolated from domain and controller code.
- **Owner:** Team-Architecture
- **Refs:** docs/adr/view-abstraction.md, docs/ui/rendering.md
- **When changing:** Keep rendering behind the view abstraction. If you must change how this symbol renders, read docs/adr/view-abstraction.md first and update the ADR together with the code.

## Method: `render`
### [INFO] Use locale-aware formatting and translated UI labels.
...
- **Proof:** ItpContextExample\Tests\I18nTest
```

The rules come from [`examples/basic-domain/src/Context/ArchitectureRules.php`](examples/basic-domain/src/Context/ArchitectureRules.php); the class only carries the attributes:

```php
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

In your own project:

```shell
composer require voku/itp-context
```

Then create a rule enum, annotate a few central symbols and validate the enum: [docs/usage.md](docs/usage.md).

## How it works

| Piece | What your coding agent gets |
| --- | --- |
| `RuleIdentifier` enum + `RuleDef` | One typed place per rule: statement, tier, owner, rationale, `verifiedBy` proof, `refs` (ADRs, docs, tickets) and optional `changeGuidance` |
| `#[Rule(...)]` (repeatable) | The rule sits on the class, method or function it protects |
| `Validator` / `itp-context-validate` | Broken or incomplete definitions fail in one place |
| `Summarizer`, `ContextExporter`, `ContextQuery` | Compact markdown for one file or a whole tree, searchable by rule id, owner, refs, proof or text |
| `ApplicableRuleResolver` | Each rule that applies to a list of files, once; used by `voku/phpstan-agent-format` to add advisory notices to PHPStan reports |

Keep it lean: a few broad, high-signal rules on central symbols beat annotating every class. Rules and their `changeGuidance` are advisory context for the agent, not an enforcement mechanism.

## Documentation

| I want to… | Read |
| --- | --- |
| understand why rules belong on the code | [docs/usage.md#why](docs/usage.md#why) |
| write a rule enum, annotate code and validate it | [docs/usage.md](docs/usage.md) |
| show the applicable rules in PHPStan's agent report | [docs/usage.md](docs/usage.md#show-the-applicable-rules-in-the-phpstan-agent-report) |
| export, query or summarize context from the command line | [docs/cli.md](docs/cli.md) |
| give my coding agent instructions for this package | [docs/skills/itp-context.md](docs/skills/itp-context.md) |
| see a real export | [docs/package-export/index.md](docs/package-export/index.md) |
| run the tests or develop against a local checkout | [docs/development.md](docs/development.md) |
| see what changed | [CHANGELOG.md](CHANGELOG.md) |

All docs are indexed in [docs/README.md](docs/README.md).

## Related

- [voku/agent-loop](https://github.com/voku/agent-loop) — deterministic, local-first workflow for coding agents; uses itp-context as a development dependency for source-linked architecture context.
- [voku/phpstan-agent-format](https://github.com/voku/phpstan-agent-format) — PHPStan error formatter with compact, deterministic repair envelopes for coding agents; with `agentFormat.itpContext: true` it appends the itp-context rules of the files that have PHPStan issues as advisory notices.

## Development

```shell
composer phpstan
composer test
composer infection
```

More in [docs/development.md](docs/development.md); repository rules for agents are in [AGENTS.md](AGENTS.md).

## License

MIT
