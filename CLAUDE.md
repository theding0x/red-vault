# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

`red-vault` is an **Obsidian vault**, not a code project. The `red-vault.iml` and `.obsidian/` directory configure editors (IntelliJ, Obsidian) — there is no build system, test runner, or package manager here. Edits are plain Markdown.

The vault hosts design work for a larger software project (Go services + a React UI) whose **source code lives in a separate repository**. Specs here describe what that code should be; do not look for the implementation in this tree.

## Layout

The real tree is year-prefixed, not `capital/volume-i/` — corrected here 2026-09-23, this
file previously described a layout that hadn't existed since before the vault's own
"migration" commit (there was never an actual rename pass; it was authored this way from
the start):

```
marx-engels/1867/capital-volume-i/
├── specs/   NN-<kebab-title>.spec.md   — software specification for chapter NN
└── texts/   NN-<kebab-title>.md        — the source Marx text for chapter NN
marx-engels/1885/capital-volume-ii/    — same shape, 21 chapters
marx-engels/1894/capital-volume-iii/   — same shape, 52 chapters
marx-engels/1875/critique-of-the-gotha-programme/texts/   — texts only, no specs
marx-engels/{1847,1853,1859}/          — fragmentary; a handful of standalone texts
marx-engels/1867/letters/              — individual letters, largely withdrawn upstream (see below)
glossary/{people,terms,orgs}/          — MIA glossary entries
reference/, subject/                   — MIA's own reference/subject trees, mirrored as-is
```

Specs exist only for the three Capital volumes (106 chapters total) — the simulation only
targets Marx's own economic categories, not the letters, Gotha, or the glossary.

Spec and text filenames usually share the same `NN-<kebab-title>` stem, but **the
authoritative pairing is the spec's own `text:` frontmatter field** (a wikilink, e.g.
`text: "[[01-commodities]]"`), not the filename match — confirmed 2026-09-23 against a real
counter-example: `capital-volume-i/specs/01-the-commodity.spec.md` pairs via its `text:`
field to `capital-volume-i/texts/01-commodities.md`, a different stem. Trust the frontmatter
field when adding or renaming, not an assumption that the filenames must agree.

A numbered chapter's `texts/` folder also holds bare-named, non-numbered files for
front-matter/appendix content with no chapter number of its own — `commodity.md` (Capital
I's First German Edition variant of Ch. 1), `index.md` (the volume's own front page),
`guide/` (a reading-guide subfolder). These correctly have no paired spec and no `chapter:`
frontmatter field — see "Import conventions" below for why that's deliberate, not missing
data.

## Import conventions (tacit until 2026-09-23; source of truth is `marxist-mcp`)

Every non-spec note in this vault (texts, glossary entries, letters, reference/subject
notes) was either hand-authored against these conventions or mechanically imported by
`cmd/mia-import` in **`marxist-mcp`** — a separate repository, the MCP server that
retrieves and serves marxists.org content. That repo's `CLAUDE.md` states the rule this
vault is downstream of: *the server never emits wikilinks, vault paths, filename policy, or
tags of its own invention — only source-derived, stable frontmatter.* Everything
vault-specific (kebab filenames, wikilinks, which prefix a note lives under) is decided by
`cmd/mia-import`, never by this vault's own convention alone; if a field looks arbitrary,
check there before assuming it's a mistake here.

**`mia_url` is the only link back to the source archive.** Filenames are kebab-cased human
titles, not derived from the MIA URL, so this field is load-bearing: it is how
`cmd/mia-provenance` (also in `marxist-mcp`) verifies and re-derives provenance, and how a
future importer avoids re-creating a note that already exists. A note with no `mia_url` is
either hand-authored (a spec) or one of the few genuinely-provenance-recovered gaps.

**Frontmatter archetypes**, by `type:`:

| `type:` | Fields (in order) | Notes |
|---|---|---|
| `text` | `type`, `chapter`, `work`, `year`, `author`, `title`, `mia_url` | A numbered chapter. `chapter` is a zero-padded **quoted** string (`"01"`), not a bare int — don't confuse with a spec's `chapter:` field, which *is* a bare int and a different schema entirely. |
| `text` (named-special) | `type`, `work`, `year`, `author`, `mia_url`, optional `note` | Front-matter/appendix content with no chapter number (`commodity.md`, `appendix.md`, `appendix-i.md`) — correctly omits `chapter`/`title`; **never** give one of these a numeric prefix. |
| `index` | `type`, `work`, `mia_url` | A volume's own front/contents page. |
| `letter` | `type`, `year`, `author`, `date` | No `mia_url` on a withdrawn letter (see below) — the archive itself no longer serves it. |
| `glossary` (person/term/org) | `name`, `aliases[]`, `type` (`person`\|`term`\|`org`), `mia_anchor`, `mia_url` | `mia_anchor` is the anchor within the source page's glossary letter listing, not a standalone URL. |
| `reference` | `type`, `author`, `work`, `title`, `mia_url` | Non-Marx/Engels authors MIA hosts under `reference/archive/` and `reference/subject/`; path mirrors MIA's own URL exactly. |

**Specs are a fifth, deliberately separate schema and must never receive `mia_url`.**
Treating a spec as importable content would be a category error: it's authored interpretation
of the text, not a retrieval of it. `cmd/mia-import` already knows this and skips specs by
design — don't add one that looks like it's trying to import spec-shaped content.

**Withdrawn material**: MIA has taken down whole subtrees upstream (most visibly individual
letters — see `marx-engels/1867/letters/`), while the archive's own index pages still link
every item as if it existed. A withdrawn note in this vault is `type: letter` (or `text`)
with **no `mia_url`** and a body that says so explicitly, rather than either a broken link
or a scraped copy of the archive's own "no longer available" notice (an actual mistake
found and fixed 2026-09-21, see `marxist-mcp`'s `docs/findings.md`). As of 2026-09-22,
sourcing withdrawn material from a community mirror (`www.marxists.info`) instead is a real,
implemented feature over there — but it's server-only for now (queryable via the MCP tools,
not imported into this vault); a withdrawn note here staying textless is still correct
until that changes.

**Widening this vault mechanically is always a `cmd/mia-import` run** against `marxist-mcp`'s
corpus, never a manual copy-paste from the live site — see that repo's own `README.md` for
how to run it. It is idempotent and create-if-absent: it never overwrites a note that
already claims a `mia_url`, hand-authored or previously imported.

## The spec format (load-bearing)

Every `*.spec.md` follows this structure — keep it consistent when editing or adding specs:

1. **YAML frontmatter**
   - `chapter:` — a bare integer (`1`, `33`), not a string — verified 2026-09-23 against
     all 106 specs across all three volumes; previously documented here as a quoted
     two-digit string, which matches no real spec (that shape belongs to a **text** note's
     `chapter:` field instead — see "Import conventions" above, a genuinely different schema
     that happens to share a field name)
   - `title:` — Marx's chapter title
   - `status:` — `proposed` | `in_progress` | `implemented` | `pending` | `done` — the last
     two are Volume III's own vocabulary (51 specs use `pending`, 1 uses `done`; Volumes I
     and II use only the first three), added here 2026-09-23 rather than left undocumented.
     Pick whichever vocabulary matches the volume you're editing rather than mixing them
     within one volume.
   - `primary_service:` — owning Go service (see "Services" below)
2. **`## Concepts → types`** — table with columns `Marx term | Go identifier | Kind | Package | Notes`. This is the canonical mapping from political-economy vocabulary to code identifiers.
3. **`## Fixtures`** — bulleted list. Each fixture quotes Marx verbatim in backticks, then arrow → expected program behavior expressed against the Go identifiers from the Concepts table. Section anchors (`§1`, `§3A`, etc.) reference the text file.
4. **`## Invariants`** — bulleted list of mathematical/semantic constraints that must always hold (e.g., `c.Value(qty) == LabourMinutes(math.Round(...))`). Each invariant cites the section it derives from.
5. **`## Scope`** — two subsections:
   - `### This chapter builds` — services, domain types, HTTP endpoints, and React additions introduced by this chapter.
   - `### Explicitly deferred to later chapters` — what is intentionally out of scope, with the chapter and service that will pick it up.

A spec is the contract between Marx's text and the Go/React code. When the text in `texts/NN-*.md` is the authority for an interpretive question; the spec is the authority for what the code must do.

## Services in the design

**Five** Go services are referenced across the specs — corrected 2026-09-23; this section
previously listed four and was scoped to Volume I alone (33 of the vault's 106 specs), which
silently missed `finance-service`, the single largest service by chapter count. The
`primary_service` field on each spec assigns ownership; tallied directly against all 106
specs rather than assumed:

| Service | Port | Owns | Specs |
|---|---|---|---|
| `commodity-service` | 8081 | Commodities, value-forms, social relations, exchange ratios (Vol. I Ch. 1, parts of 7–8) | 3 (Vol. I only) |
| `market-service` | 8083 | Owners, offers, exchanges, the universal equivalent, money-commodity, prices (Vol. I Ch. 2–3; also some Vol. II circulation chapters) | 5 (Vol. I + II) |
| `agent-service` | — | Economic agents, class positions, money balances, labour-power, M–C–M′ (Vol. I Ch. 4–6 and onward) | 12 (Vol. I only) |
| `simulation-engine` | — | Tick loop, productivity changes, accumulation dynamics (Vol. I Ch. 10+); also most of Volume II's circuits of capital and turnover | 34 (Vol. I + II) |
| `finance-service` | — | Volume III in full: cost-price and the rate of profit, merchant's capital, credit and fictitious capital, ground-rent, revenues and their sources (Parts I, IV–VII) | 52 (Vol. III only) |

`finance-service` alone owns essentially all of Volume III (49% of the whole vault) — it isn't
a minor addition to the four services above, it's a fifth service on equal footing with them,
covering economic categories (profit, credit, rent) none of the other four touch at all. When
adding a new spec, choose the service whose existing scope the chapter most directly extends,
and explicitly defer anything that belongs to a not-yet-built service.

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
