---
volume: 2
chapter: 19
title: Former Presentations of the Subject
status: proposed
primary_service: simulation-engine
text: "[[19-35-former-presentations-of-the-subject]]"
---

## Concepts → types

No new domain types. This chapter is the Part-Three history-of-theory chapter — Marx's critique of the Physiocrats (Quesnay), Smith, and Ricardo on the reproduction of total social capital. Like Vol. II Ch. 10–11 within Part Two, this chapter is the audit trail for the design decisions taken in Ch. 17–18 and Ch. 20–21.

| Marx term | Treatment in this spec |
|---|---|
| Quesnay's *Tableau Économique* (1758) | New `EconomistAttribution` row (reusing the type from Ch. 10) for Quesnay, with `Anticipates: "Two-department reproduction schemes — Quesnay's productive vs sterile classes anticipate Department I vs Department II in skeletal form."` and partial credit for the inter-class money-flow circuit. |
| Quesnay's specific errors | New `KnownEconomistError` enum entries: `ErrorQuesnayProductiveSterileDivision` (the productive-class-is-only-agriculture mistake). |
| Smith's "all revenue resolves into wages, profit, rent" dogma | The central target of the chapter. New `KnownEconomistError` entry: `ErrorSmithRevenueDogma`. The dogma is: aggregate annual product = aggregate annual revenue (= wages + profit + rent). Marx's critique: this OMITS the c (constant capital) that must be replaced from the annual product. This omission is what makes Smith's reproduction-scheme inconsistent. |
| Smith's missing constant-capital-replacement | New `KnownEconomistError` entry: `ErrorSmithMissingConstantReplacement`. The constructive refutation is Ch. 20's I(c) + II(c) terms which Smith has nowhere to put. |
| Smith's reduction of c to a labour-source historical regress | New `KnownEconomistError` entry: `ErrorSmithLabourRegress`. Smith tries to reduce constant capital to past labour ad infinitum; Marx shows this regress is incoherent because the c that must be replaced THIS year is a specific magnitude with a specific use-form, not a historical-labour abstraction. |
| Ricardo's improvements on Smith | New `EconomistAttribution` row for Ricardo, crediting him with recognising the missing-c problem in principle but failing to develop a workable scheme. `KnownEconomistError`: `ErrorRicardoIncompleteReproduction`. |
| The Tooke-Wilson debate on circulation-of-revenue vs circulation-of-capital | Marx discusses this at length; recorded as a doc-note attached to Ch. 17's `RealisationPuzzle`. |
| `EconomistAttribution` extension | Reuses Ch. 10's type. Two new rows (Quesnay 1758 and a Ricardo row separate from his Ch. 11 entry — the reproduction critique is distinct from the fixed/circulating critique). Smith already exists from Ch. 10 with additional errors appended. |

## Fixtures

This chapter introduces no numerical fixtures of its own. The spec records, as React-panel content (not code-test fixtures):
- Quesnay's *Tableau Économique* (1758) — Marx will quote the productive-vs-sterile class flows.
- Smith's *Wealth of Nations* Book II — Marx will quote the "all revenue resolves into wages, profit, rent" passages.
- Ricardo's *Principles of Political Economy and Taxation* (1817), the relevant passages on reproduction.
- The Tooke-Wilson debate excerpts that Marx engages.

All quotes fetched live from the chapter text via `obsidian` MCP; not duplicated in code.

The `EconomistAttribution` rows seeded by this chapter:
- `{Theorist: "Quesnay", EditionYear: 1758, Errors: [ErrorQuesnayProductiveSterileDivision]}`
- `{Theorist: "Adam Smith", EditionYear: 1776, Errors: [ErrorSmithConflation, ErrorSmithCirculationCapitalConflation, ErrorSmithRevenueInCapital, ErrorSmithRevenueDogma, ErrorSmithMissingConstantReplacement, ErrorSmithLabourRegress]}` (Ch. 10's two errors plus those of Ch. 19, including `ErrorSmithValueProductConfusion`).
- `{Theorist: "David Ricardo", EditionYear: 1817, Errors: [..., ErrorRicardoIncompleteReproduction]}` (extending Ch. 11's errors with the reproduction-specific one).

## Invariants

This chapter introduces no new invariants. It restates the Ch. 17, Ch. 18, Ch. 20, and Ch. 21 invariants as targets the historical theories failed to enforce:

- **Re-affirms Ch. 20 invariant (forward-looking)** "I(v + s) == II(c)" — Smith's dogma cannot produce this equation because he has no `c` to balance. The Ch. 20 derivation is the constructive refutation. [§ on Smith's revenue dogma]

- **Re-affirms Ch. 17 invariant** "The realisation puzzle is unresolvable at the individual-capital level" — Marx credits Quesnay with grasping that the question is social, not individual; credits Smith with formulating it but flubbing the answer; credits Ricardo with seeing Smith's error but not developing the alternative. [§ on the historical genealogy of the puzzle]

- **Re-affirms Ch. 18 invariant** "Inter-department settlements must balance" — none of the three historical theorists had the two-department machinery to express this. Marx is explicit that Quesnay's productive/sterile split is the closest predecessor. [§ on Quesnay's anticipation]

- **New documentation invariant** "Every `KnownEconomistError` enum value added in Ch. 19 has at least one accompanying `EconomistAttribution` row with a chapter-text citation": build-time check, as in Ch. 10. [§ implicit from documentation discipline.]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extends `economist_attributions` table from Ch. 10 with new errors and two new theorist rows; seed migration `NNNNN_v2_ch19_seed.sql`).
- Extensions to the existing `KnownEconomistError` enum (originally from Ch. 10): these constants: `ErrorSmithRevenueInCapital` (§II.1: capital brought back "through a side door — the ambiguity of the word “revenue.”"; previously misattributed to Ch. 10), `ErrorSmithValueProductConfusion` (§II.3), `ErrorQuesnayProductiveSterileDivision`, `ErrorSmithRevenueDogma`, `ErrorSmithMissingConstantReplacement`, `ErrorSmithLabourRegress`, `ErrorRicardoIncompleteReproduction`.
- No new HTTP endpoint — the existing `GET /v1/circulation/economist-attributions?theorist=` (from Ch. 10) serves all attributions.
- React: extend the Vol. II Ch. 10 / Ch. 11 panel pattern with a Vol. II Ch. 19 panel at `web/src/chapters/vol2/Ch19FormerPresentations.tsx` showing
  1. A genealogy diagram: Quesnay (1758) → Smith (1776) → Ricardo (1817) → Marx (1885), with the anticipations and errors annotated as arrows.
  2. Quesnay's *Tableau Économique* rendered as a simplified flow diagram side by side with Ch. 18's two-department money-flow diagram.
  3. Smith's "revenue dogma" with a worked example showing where the constant-capital replacement is missing.
  4. Ricardo's partial-improvement section flagging that the constructive resolution is in Ch. 20–21.
  5. A "Connect the puzzle" section showing how Ch. 17's `RealisationPuzzle` is reframed by each historical theorist.
- Seed migration `NNNNN_v2_ch19_seed.sql`: two new `EconomistAttribution` rows (Quesnay 1758, Ricardo's reproduction entry); extensions to the existing Smith row with three additional errors. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch19` suffix.

### Explicitly deferred to later chapters

- **Simple reproduction proper (the I(v+s) = II(c) equation derived constructively)** — Vol. II Ch. 20. Ch. 19 raises Smith's failure to derive it; Ch. 20 derives it.
- **Extended reproduction (accumulation at the social level)** — Vol. II Ch. 21.
- **Engagement with post-Ricardo British classical economists (Mill, McCulloch, Senior)** — out of scope; *Theories of Surplus-Value* handles them.
- **Engagement with Continental theorists (Sismondi, Say, Rodbertus)** — Marx mentions some; the full critique lives in *Theories of Surplus-Value*.
- **A code-level "Smith mode" simulator** that intentionally encodes Smith's dogma to demonstrate downstream errors — out of scope. The constructive refutation is Ch. 20.
- **Tooke and Wilson's monetary-theory debate** — partially treated in Ch. 17–18; the full Tooke-Wilson engagement is Vol. III.
- **A historical reconstruction of how Marx's reproduction schemes evolved through the manuscript drafts** — left as a separate scholarly note, not modelled in the spec.
- **Comparative attention to Hegel / Continental philosophical-economic traditions** — out of scope for Vol. II's economic engagement.
