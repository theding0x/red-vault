---
volume: 2
chapter: 11
title: Theories of Fixed and Circulating Capital. Ricardo
status: proposed
primary_service: simulation-engine
text: "[[11-theories-of-fixed-and-circulating-capital-ricardo]]"
---

## Concepts → types

No new domain types. This chapter continues the audit trail begun in Ch. 10 — Marx examines Ricardo's specific position on fixed and circulating capital and shows where it goes wrong. The simulator's existing Ch. 8 / Ch. 9 types are what Ricardo was groping toward.

| Marx term | Treatment in this spec |
|---|---|
| Ricardo's collapse of the fixed/circulating distinction onto the durability of constant capital | A new `KnownEconomistError` enum entry: `ErrorRicardoDurabilityCollapse`. Marx shows Ricardo treats the fixed/circulating distinction as a purely physical durability matter, missing the form-distinction-via-circulation. Refuted by the Ch. 8 invariant "the form distinction arises from the manner of circulation of value, not from the material properties". |
| Ricardo's conflation of fixed/circulating with constant/variable | A second `KnownEconomistError` entry: `ErrorRicardoConflation`. Distinct from Smith's identically-named conflation in Ch. 10 — Ricardo's version is rooted in his analysis of profit-rate differences across capitals of different organic composition, where he tries to use "more or less fixed capital" as the explanatory variable. Refuted by Ch. 8's role-derives-kind map and the strict independence of fixed/circulating from constant/variable. |
| Ricardo's use of differential fixed-capital intensity to explain divergences from labour-value pricing | A third `KnownEconomistError` entry: `ErrorRicardoFixedCapitalPriceExplanation`. Marx shows Ricardo correctly identifies a real phenomenon (the modification of values by the organic composition of capital) but mis-locates its cause. The full constructive treatment lives in Vol. III's price-of-production analysis. |
| Ricardo's division has no place for raw and auxiliary materials | `ErrorRicardoMaterialCapitalOmitted`. The text: that capital "does not appear on either side in Ricardo. It disappears entirely". |
| New `EconomistAttribution` row | Reuses the Ch. 10 type. One row for Ricardo (1817) with the four errors above and the partial-anticipations Marx credits him with. |

## Fixtures

This chapter introduces no numerical fixtures. The spec records, as React-panel content (not code-test fixtures):
- Ricardo's *Principles of Political Economy and Taxation* (1817), Chapter 1, especially the four-fold table of capitals of different durabilities (Marx quotes and dismantles).
- Specific verbatim quotes Marx criticises — to be fetched live from the chapter text via `obsidian` MCP, not duplicated in code.
- The `EconomistAttribution{Theorist: "David Ricardo", EditionYear: 1817, Errors: [ErrorRicardoDurabilityCollapse, ErrorRicardoConflation, ErrorRicardoFixedCapitalPriceExplanation, ErrorRicardoMaterialCapitalOmitted]}` row used for display.

## Invariants

This chapter introduces no new invariants. It restates and reinforces:

- **Re-affirms Ch. 8 invariant** "The form distinction arises from the manner of circulation of value, not from the material properties" — Marx's specific refutation of Ricardo's collapse of fixed/circulating onto durability. [§ on Ricardo's treatment of durability]

- **Re-affirms Ch. 8 invariant** "Fixed ≠ constant; circulating ≠ variable" — Marx's specific refutation of Ricardo's version of the conflation (distinct from Smith's, but the same invariant resolves both). [§ on Ricardo's use of fixed-capital intensity for profit-rate explanation]

- **Re-affirms Ch. 8 invariant** "Raw and auxiliary materials are circulating capital and constant capital" — Ricardo's division leaves them out altogether.

- **Forward reference** to Vol. III invariant on "prices of production diverge from values in proportion to organic-composition differences": Ricardo identifies the divergence but mis-locates the cause. The constructive refutation is staged for Vol. III; Ch. 11 only flags the gap.

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extends the `economist_attributions` table from Ch. 10 with one new Ricardo row; one new seed migration `NNNNN_v2_ch11_seed.sql`).
- Extensions to the Ch. 10 enum: four new `KnownEconomistError` constants: `ErrorRicardoDurabilityCollapse`, `ErrorRicardoConflation`, `ErrorRicardoFixedCapitalPriceExplanation`, `ErrorRicardoMaterialCapitalOmitted`. The chapter makes no charge about aggregate turnover or value-revolutions; codes for those were withdrawn (#611).
- No new HTTP endpoint — the existing `GET /v1/circulation/economist-attributions?theorist=` from Ch. 10 serves Ricardo too.
- React: extend the Vol. II Ch. 10 panel infrastructure with a Vol. II Ch. 11 panel at `web/src/chapters/vol2/Ch11TheoriesRicardo.tsx` showing
  1. Ricardo's four-fold durability table (rendered from the verbatim chapter quote) side by side with the Ch. 8 role-derives-kind map, with arrows showing what Ricardo correctly anticipated and what he conflated.
  2. The four `KnownEconomistError` entries with their constructive refutations linking to the relevant Ch. 8 invariants.
  3. A forward-looking section flagging that Ricardo's organic-composition observation IS a real phenomenon but Marx's full treatment is in Vol. III — the React panel links to a "coming in Vol. III" placeholder for the price-of-production chapter.
- Seed migration `NNNNN_v2_ch11_seed.sql`: one `EconomistAttribution` row for Ricardo with its errors. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch11` suffix.

### Explicitly deferred to later chapters

- **The full price-of-production analysis** that constructively resolves what Ricardo mis-located — Vol. III Part Two (Chapters 8–12 of Vol. III).
- **The general rate of profit and how organic-composition differences redistribute surplus-value** — Vol. III Part Two.
- **Engagement with later British classical economists (Mill, McCulloch, Senior)** — out of scope; *Theories of Surplus-Value* (the unfinished fourth volume) handles them.
- **Working period as Marx's response to Ricardo's missing temporal dimension** — Vol. II Ch. 12 (which Marx develops without explicit reference to Ricardo).
- **Marx's broader critique of Ricardo's value theory** (the cost-of-production-vs-labour-value tension) — this critique pervades *Capital* but is not concentrated in Vol. II Ch. 11, which focuses narrowly on the fixed/circulating distinction.
- **The reproduction-schemes refutation of Smith's "all revenue resolves into wages, profit, rent" dogma** — that's Smith, not Ricardo, and it's covered in Vol. II Ch. 19. Ch. 11 doesn't re-litigate.
