# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

`red-vault` is an **Obsidian vault**, not a code project. The `red-vault.iml` and `.obsidian/` directory configure editors (IntelliJ, Obsidian) — there is no build system, test runner, or package manager here. Edits are plain Markdown.

The vault hosts design work for a larger software project (Go services + a React UI) whose **source code lives in a separate repository**. Specs here describe what that code should be; do not look for the implementation in this tree.

## Layout

```
marx-engels/capital/volume-i/
├── specs/   NN-<kebab-title>.spec.md   — software specification for chapter NN
└── texts/   NN-<kebab-title>.md        — the source Marx text for chapter NN
```

Spec filename and text filename share the same `NN-<kebab-title>` stem (33 chapters in Volume I). Always keep them paired when adding/renaming.

## The spec format (load-bearing)

Every `*.spec.md` follows this structure — keep it consistent when editing or adding specs:

1. **YAML frontmatter**
   - `chapter:` — two-digit string (`"01"`, `"33"`)
   - `title:` — Marx's chapter title
   - `status:` — one of `proposed` | `in_progress` | `implemented`
   - `primary_service:` — owning Go service (see "Services" below)
2. **`## Concepts → types`** — table with columns `Marx term | Go identifier | Kind | Package | Notes`. This is the canonical mapping from political-economy vocabulary to code identifiers.
3. **`## Fixtures`** — bulleted list. Each fixture quotes Marx verbatim in backticks, then arrow → expected program behavior expressed against the Go identifiers from the Concepts table. Section anchors (`§1`, `§3A`, etc.) reference the text file.
4. **`## Invariants`** — bulleted list of mathematical/semantic constraints that must always hold (e.g., `c.Value(qty) == LabourMinutes(math.Round(...))`). Each invariant cites the section it derives from.
5. **`## Scope`** — two subsections:
   - `### This chapter builds` — services, domain types, HTTP endpoints, and React additions introduced by this chapter.
   - `### Explicitly deferred to later chapters` — what is intentionally out of scope, with the chapter and service that will pick it up.

A spec is the contract between Marx's text and the Go/React code. When the text in `texts/NN-*.md` is the authority for an interpretive question; the spec is the authority for what the code must do.

## Services in the design

Four Go services are referenced across the specs. The `primary_service` field on each spec assigns ownership.

| Service | Port | Owns |
|---|---|---|
| `commodity-service` | 8081 | Commodities, value-forms, social relations, exchange ratios (Ch. 1, and parts of 7–8) |
| `market-service` | 8083 | Owners, offers, exchanges, the universal equivalent, money-commodity, prices (Ch. 2–3) |
| `agent-service` | — | Economic agents, class positions, money balances, labour-power, M–C–M′ (Ch. 4–6 and onward) |
| `simulation-engine` | — | Tick loop, productivity changes, accumulation dynamics, most of Ch. 10+ |

Most chapters (16 of 33) target `simulation-engine`. When adding a new spec, choose the service whose existing scope the chapter most directly extends, and explicitly defer anything that belongs to a not-yet-built service.

## Conventions

- **Wikilinks**: text files use Obsidian-style `[[#anchor]]` links (e.g., `[[#S3a2b|Quantitative Determination of Relative Value]]`) for intra-document navigation. Preserve them when editing — they power Obsidian's graph and backlinks.
- **Chapter numbering** is continuous across Volume I parts (no per-part reset), matching the standard Moore/Aveling English edition.
- **Status field** is the single source of truth for "is this chapter built yet." Update it (proposed → in_progress → implemented) when the corresponding code lands in the implementation repo; do not assume from prose.
- **IDs in specs** are consistently described as 96-bit hex from `crypto/rand` (see `OwnerID`, `ExchangeID`, `commodity.ID` patterns). Follow the same pattern for any new identifier types.
- **Money is integer pence** (`type Pence int64`, £1 = 100). Never introduce floats for money.
- **Value magnitudes are integer `LabourMinutes`** (`int64`). Productivity changes round via `math.Round(...)`; spec invariants encode the exact rounding rule.

## Working in this vault

- Treat each spec as a small contract: its Concepts table, Fixtures, and Invariants must be internally consistent. If you change a Go identifier in the table, update every Fixture and Invariant that names it.
- When a later chapter retires or supersedes a concept from an earlier one, link both ways and add an "Explicitly deferred" entry rather than silently dropping it.
- `.obsidian/workspace*.json` and `.trash/` are gitignored; do not commit them.
- Obsidian Sync is enabled in `.obsidian/core-plugins.json` — be mindful that file moves/renames replicate to the user's other devices.
