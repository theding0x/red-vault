---
volume: 2
chapter: 10
title: Theories of Fixed and Circulating Capital. The Physiocrats and Adam Smith
status: proposed
primary_service: simulation-engine
text: "[[10-theories-of-fixed-and-circulating-capital-the-physiocrats-and-adam-smith]]"
---

## Concepts → types

No new domain types. This chapter is the audit trail for the design decisions taken in Vol. II Ch. 8 (fixed vs circulating) and Ch. 9 (aggregate turnover). Marx examines two historical positions and shows where they go wrong; the simulator's existing types are what those theorists were groping toward.

| Marx term | Treatment in this spec |
|---|---|
| Quesnay's *avances primitives* (≈ fixed capital) | A doc-note attached to `FixedCapitalItem` (Ch. 8) — Marx credits the Physiocrats with anticipating the fixed-capital distinction within the productive-capital sphere alone. |
| Quesnay's *avances annuelles* (≈ circulating capital) | A doc-note attached to `CapitalComponent{Kind: KindCirculating}` (Ch. 8) — likewise anticipates Marx's circulating-capital category. |
| Smith's conflation of fixed/circulating with constant/variable | A `KnownEconomistError` documentation enum entry: `ErrorSmithConflation`. No code; the Ch. 8 invariant "Fixed ≠ constant; Circulating ≠ variable" is the constructive refutation. |
| Smith's misclassification of money-capital and commodity-capital as "circulating capital" | A second `KnownEconomistError` entry: `ErrorSmithCirculationCapitalConflation`. The Ch. 8 invariant "The fixed/circulating distinction applies ONLY to productive-capital components" is the refutation. |
| Smith's location of revenue-flow within capital-flow | A third `KnownEconomistError` entry: `ErrorSmithRevenueInCapital`. Refuted by Vol. II Ch. 2's `RevenueCircuit` (which is OUTSIDE the capital circuit). |
| Theoretical doc-note attachment | Optional new lightweight type `EconomistAttribution` in `circulation` package: `{Concept, Theorist, EditionYear int64, Anticipates string, Errors []KnownEconomistError}`. Used purely for React display; no behaviour. |

## Fixtures

This chapter introduces no numerical fixtures. Marx's analysis is textual.

The spec records, as React-panel content (not code-test fixtures):
- Quesnay's *Tableau Économique* (1758) terminology — *avances primitives*, *avances annuelles*, *reprises*. Verbatim attribution to be quoted from the chapter text.
- Smith's *Wealth of Nations* Book II, Ch. 1 — the four-fold division of stock (Marx will quote and dismantle).
- Smith's specific conflations Marx names — recorded as `EconomistAttribution{Theorist: "Adam Smith", Errors: [ErrorSmithConflation, ErrorSmithCirculationCapitalConflation, ErrorSmithRevenueInCapital]}` for display.

## Invariants

This chapter introduces no new invariants. It restates the Ch. 8 and Ch. 9 invariants as targets the historical theories failed to enforce:

- **Re-affirms Ch. 8 invariant** "The fixed/circulating distinction applies ONLY to productive-capital components" — Marx's specific refutation of Smith's lumping of money-capital and commodity-capital into "circulating capital". [§ on Smith's circulation-capital category]

- **Re-affirms Ch. 8 invariant** "Fixed ≠ constant; circulating ≠ variable" — Marx's specific refutation of Smith's conflation of the two pairs. [§ on Smith's confusion of constant/variable with fixed/circulating]

- **Re-affirms Vol. II Ch. 2 invariant** "The revenue circuit is outside the capital circuit" — Marx's specific refutation of Smith's location of revenue-flow within capital-flow. [§ on Smith's revenue treatment]

- **New documentation invariant** "Every `KnownEconomistError` enum value has at least one accompanying `EconomistAttribution` with a chapter-text citation": prevents the React panel from claiming an error Marx never identified. This is a build-time check, not a runtime invariant.

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extends `internal/circulation` with the documentation-only `EconomistAttribution` and `KnownEconomistError` types; no schema migration is required since these are static reference data, served from a single seed migration `NNNNN_v2_ch10_seed.sql` that populates a `economist_attributions` table). No new endpoint other than a read-only attribution query.
- New (lightweight) types: `EconomistAttribution`, `KnownEconomistError` (enum).
- New HTTP endpoint:
  - `GET /v1/circulation/economist-attributions?theorist=` — return Quesnay and Smith attributions for the Ch. 10 React panel.
- React: add `EconomistAttribution` to `web/src/types.ts`; add a Vol. II Ch. 10 panel at `web/src/chapters/vol2/Ch10TheoriesPhysiocratsAndSmith.tsx` showing
  1. A two-column "Anticipations" view: Quesnay's *avances primitives* / *avances annuelles* on the left, Marx's fixed / circulating capital on the right, with arrows showing the mapping.
  2. A "Where Smith goes wrong" section listing the three `KnownEconomistError` entries with the corresponding Ch. 8 / Ch. 9 / Ch. 2 invariants that Marx restored.
  3. Verbatim quotes from the chapter text (loaded via the `obsidian` MCP, not duplicated in code).
- Seed migration `NNNNN_v2_ch10_seed.sql`: two `EconomistAttribution` rows (Quesnay 1758, Smith 1776) with their respective concept-mappings and error lists. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch10` suffix.

### Explicitly deferred to later chapters

- **Ricardo's specific contributions and errors on fixed/circulating capital** — Vol. II Ch. 11. The two chapters partition the historical-theory survey by theorist.
- **A deeper engagement with the Physiocrats on the reproduction of total social capital** (Quesnay's *Tableau* as a precursor of the reproduction schemes) — Vol. II Ch. 19 (which is the Part-Three history-of-theory chapter).
- **The full reproduction-scheme refutation of Smith's "all revenue resolves into wages, profit, rent" dogma** — Vol. II Ch. 19 and Ch. 20.
- **The historical context of Smith's *Wealth of Nations*** (1776) and Quesnay's *Tableau* (1758) themselves — left as docs/audit material, not modelled. The React panel quotes them but the simulator does not implement their incorrect formulas.
- **A code-level "Smith mode" of the simulator** that would intentionally encode Smith's conflations to demonstrate their downstream errors — explicitly out of scope. The constructive refutation is the Ch. 8 / Ch. 9 invariants themselves.
- **Engagement with later economists (Ramsay, Senior, Mill, etc.)** — out of scope for Vol. II Ch. 10. Marx mentions Ramsay in Ch. 8 only in passing; later economists are covered in *Theories of Surplus-Value* (the fourth volume), not Vol. II of *Capital*.
