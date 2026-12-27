---
chapter: 12
title: "Supplementary Remarks"
volume: III
part: II
status: pending
primary_service: finance-service
text: "[[12-supplementary-remarks]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Price-of-production change | `PriceOfProductionChange` | struct | `avgprofit` | Records which of the two causes (general-rate change vs individual-value change) drove a price-of-production shift |
| Change cause | `PriceChangeCause` | named string + consts | `avgprofit` | `CauseGeneralRateChange`, `CauseIndividualValueChange`, `CauseBoth` |
| Capitalist compensation ground | `CompensationGround` | struct | `avgprofit` | A reason claimed by capitalists for adjusting price (turnover time, risk, skill) — amounts to share in total surplus-value |
| Part II summary | `PartIISummary` | struct | `avgprofit` | Aggregates general rate, all sphere prices of production, and wage-effect analyses from Ch. 8–11 |
| Part II summary ID | `PartIISummaryID` | named string | `avgprofit` | 96-bit hex, `NewPartIISummaryID()` |

## Fixtures

- **§I** Price of production changes when general rate changes, even if individual commodity value stays the same
  → `PriceOfProductionChange{Cause: CauseGeneralRateChange, ValueChanged: false}.PriceChanged == true`
- **§I** General rate unchanged; individual sphere's value changes (e.g. productivity gain in cotton spinning)
  → `PriceOfProductionChange{Cause: CauseIndividualValueChange, ValueChanged: true}.PriceChanged == true`
- **§I** k = 200, p′ = 20% → price of production 240 [§I]
- **§II** Average-composition capital: cost-price may deviate from true value of means of production (price-of-production already modified inputs); but surplus-value still equals average profit
  → `PartIISummary.AverageCompositionCheck.SurplusValueEqualsAverageProfit == true`
- **§III** Compensation ground "slow turnover" = capitalist claiming share of aggregate surplus-value, not creating value
  → `CompensationGround{Reason: "slow turnover", AppearsToBe: "extra value creation", ActuallyIs: "share in aggregate surplus-value"}`

## Invariants

- `PriceOfProductionChange.PriceChanged == (OldPrice != NewPrice)`: a price of production "may clearly remain the same, in spite of a change in the value of the commodities" [§I]
- `Cause` is one of the three constants; any other value, or none, is refused [§I]
- If `Cause == CauseGeneralRateChange`: price may change without individual value changing [§I]
- If `Cause == CauseIndividualValueChange`: price may change with the value change in that sphere [§I]
- `CompensationGround` does not create new value; `ActuallyIs == "share in aggregate surplus-value"` always [§III]
- `PartIISummary.TotalPricesOfProduction == PartIISummary.TotalValues` (conservation law from Ch. 9) [§II]
- `PartIISummary.AverageCompositionCheck.SurplusValueEqualsAverageProfit == (TotalSurplusValue == TotalAverageProfit)`, both totals taken over the same recorded prices of production as the value and price totals, with `s = CommodityValue − CostPrice`; a record with no stated value is left out of every total and counted in `UnvaluedCount` [§II]

## Scope

### This chapter builds
- Services: `finance-service` — price-of-production change analysis; Part II summary
- New domain types: `PriceOfProductionChange`, `PriceChangeCause` (const group), `CompensationGround`, `PartIISummary`, `PartIISummaryID`
- New HTTP endpoints: `POST /v1/avgprofit/price-change`, `GET /v1/avgprofit/price-change/{id}`, `POST /v1/avgprofit/compensation-ground`, `GET /v1/avgprofit/summary`
- React: `web/src/chapters/vol3/Ch12SupplementaryRemarks.tsx` — two-cause price-change selector; compensation-ground myth-buster panel; Part II summary aggregate display; `v3-ch12`, `circuitNode: ["C-prime-M-prime"]`, `part: "II"`
- `web/src/types.ts` mirrors: `PriceOfProductionChangeResponse`, `CompensationGroundResponse`, `PartIISummaryResponse`
- `web/src/api.ts` functions: `createPriceOfProductionChange`, `createCompensationGround`, `getPartIISummary`

### Explicitly deferred
- The law of the tendency of the rate of profit to fall — Part III (Ch. 13–15)
