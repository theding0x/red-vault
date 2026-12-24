---
chapter: 7
title: "Supplementary Remarks"
volume: III
part: I
status: pending
primary_service: finance-service
text: "[[07-supplementary-remarks]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Profit-rate surface appearance | `ProfitSurfaceAppearance` | struct | `profit` | Records how the capitalist perceives profit as arising from business acumen, not labour exploitation |
| Organic composition effect | `OrganicCompositionEffect` | struct | `profit` | Same s but different c/v ratio → different p'; demonstrates the composition channel |
| Capital magnitude change | `CapitalMagnitudeChange` | struct | `profit` | Change in absolute size of C with same or different composition; tests Rodbertus's error |
| Magnitude change kind | `MagnitudeChangeKind` | named string + consts | `profit` | `KindMoneyValueChange` (nominal), `KindProportionalChange` (rate unchanged), `KindOrganicChange` (rate changes) |
| Part I summary ID | `PartISummaryID` | named string | `profit` | 96-bit hex, `NewPartISummaryID()` |
| Part I summary | `PartISummary` | struct | `profit` | Aggregates a set of profit-rate analyses from Ch. 1–6; exposes the complete set of determinants |

## Fixtures

- **§main** Enterprise A: s = £1,000 on v = £1,000, c = £9,000 → p' = 10%; Enterprise B: same s and v but c = £11,000 → p' = 8⅓%
  → `OrganicCompositionEffect{SA: 1000, VA: 1000, CA: 9000, SB: 1000, VB: 1000, CB: 11000}.RateDifference == 167` (bp: 10% − 8.33%)
- **§Rodbertus refutation** Capital £100, profit £20, rate 20%; if gold falls by half → capital £200, profit £40, rate still 20%
  → `CapitalMagnitudeChange{Kind: KindMoneyValueChange, OriginalC: 100, Factor: 200}.NewRate == OldRate`
- **§Rodbertus refutation** Capital nC with same organic composition → rate unchanged
  → `CapitalMagnitudeChange{Kind: KindProportionalChange}.NewRate == OldRate`

## Invariants

- `OrganicCompositionEffect.RateDifference == AbsInt64(ProfitRateA - ProfitRateB)` [§main]
- `CapitalMagnitudeChange{Kind: KindMoneyValueChange}.NewRate == OldRate` [§Rodbertus]
- `CapitalMagnitudeChange{Kind: KindProportionalChange}.NewRate == OldRate` [§Rodbertus]
- `CapitalMagnitudeChange{Kind: KindOrganicChange}.NewRate != OldRate` generally [§Rodbertus]
- `PartISummary.Analyses` length ≥ 1 [structural]

## Scope

### This chapter builds
- Services: `finance-service` — Part I summary aggregator; organic composition effect calculator
- New domain types: `ProfitSurfaceAppearance`, `OrganicCompositionEffect`, `CapitalMagnitudeChange`, `MagnitudeChangeKind` (const group), `PartISummaryID`, `PartISummary`
- New HTTP endpoints: `POST /v1/profit/composition-effect`, `GET /v1/profit/composition-effect/{id}`, `POST /v1/profit/magnitude-change`, `GET /v1/profit/summary`
- React: `web/src/chapters/vol3/Ch07SupplementaryRemarks.tsx` — side-by-side organic composition comparison; Rodbertus refutation panel showing rate stability under nominal magnitude change; `v3-ch07`, `circuitNode: ["P"]`, `part: "I"`
- `web/src/types.ts` mirrors: `OrganicCompositionEffectResponse`, `CapitalMagnitudeChangeResponse`, `PartISummaryResponse`
- `web/src/api.ts` functions: `computeCompositionEffect`, `computeMagnitudeChange`, `getPartISummary`

### Explicitly deferred
- General rate of profit — Ch. 8–9 (Part II)
- Counteracting causes of the falling rate — Ch. 14

## Amendments (capital-simulator#598)

An organic change may state `OriginalVariable` and `NewVariable`; with s′ constant the profit moves with v, so the rate can rise with a relatively rising v. With both 0, v is unchanged. The organic-change figures are illustrative.
