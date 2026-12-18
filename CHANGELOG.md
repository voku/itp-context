# Changelog

## 0.4.2

- docs: the README said the `phpstan-agent-format` integration reports the rules of every analysed file; it reports only the rules of files in which PHPStan reports issues, so a green run prints no notice. The README now says so and points to `itp-context-summarize` for reading a file's rules before an edit, and to `itp-context-source-hints` for discovering which rules apply.
- the Composer dist archive no longer ships the repository's agent entrypoints `AGENTS.md`, `CLAUDE.md`, `CODEX.md` and `GEMINI.md`. The library-usage skill `docs/skills/itp-context.md` and the self-export snapshot under `docs/package-export` still ship.

## 0.4.1

- added `SourceRuleHintProjector` and `itp-context-source-hints`: bounded read-only JSON rule identifiers with source hashes; no project enum execution, ADR/test references must be confirmed separately
- sharpened the package's own `TokenFirstDiscovery` and `DegradedDiscovery` rules with concrete `changeGuidance` and refs, and refreshed the committed self-export snapshot

## 0.4.0

- added stateless `ApplicableRuleResolver` and `ApplicableRule`: resolves the rules applying to a list of PHP files once per rule id (statement, `changeGuidance`, refs, annotated subjects); consumed by `voku/phpstan-agent-format` via `agentFormat.itpContext`
- added optional trailing `RuleDef::$changeGuidance` (what to read/do before changing protected code); shown as `**When changing:**` in context output and exports. Existing rule definitions are unchanged; empty guidance is rejected

## 0.3.0

- moved rule definitions onto `RuleIdentifier` enums via `getDefinition()` and removed sibling catalog files from the example, generator and resolver flow
- added `ContextReader` and token-based degraded summaries so multi-symbol files, functions and non-autoloadable code still expose context
- added richer export metadata (`owners`, `refs`, `verified_by`, `annotated_methods`, `rule_count`) plus a queryable export index
- added `ContextQuery` and the `itp-context-query` CLI for searching exported context documents
- synced package, example and exported rule metadata with the generator scaffold defaults for owners, refs and proof fields
- expanded package dogfooding annotations and refreshed the committed self-export snapshot
- added a shared `docs/skills/itp-context.md` agent skill plus thin Copilot, Codex, Claude and Gemini entrypoint files
- clarified that `refs` can point to any useful architecture context, including ADRs, docs and design notes
- updated the generator and example inline rule definitions to use ADR-style paths as helpful default references
- refreshed README guidance and example docs to show ADRs as one lightweight way to capture missing context

## 0.2.0

- added `ContextExporter`, `ExportWriter`, `Frontmatter` and `ExportReport` for exporting agent-friendly markdown context files
- added the `itp-context-export` CLI for batch exporting annotated PHP symbol context trees
- improved `TokenParser` so export scans ignore `::class` references instead of treating them as declarations
- expanded PHPUnit and smoke coverage for frontmatter parsing, export filtering and the export CLI flow
- added package-owned `PackageRules` dogfood annotations to a few core library services
- added a committed self-export snapshot under `docs/package-export` and a regression test to keep it in sync
- made `#[Rule]` repeatable so one symbol can carry multiple architecture rules

## 0.1.0

- initial extraction of the generic `ItpContext` framework from IT-Portal
- added rule attribute, enum contract, catalog model and resolver
- added validator, summarizer and generator services
- added CLI wrappers and a minimal example project
- added PHPUnit scaffolding and smoke coverage
