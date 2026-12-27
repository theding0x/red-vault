---
chapter: 11
title: "Effects of General Wage Fluctuations on Prices of Production"
volume: III
part: II
status: pending
primary_service: finance-service
text: "[[11-effects-of-general-wage-fluctuations-on-prices-of-production]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Wage fluctuation | `WageFluctuation` | struct | `avgprofit` | General rise or fall in wages; changes v, s, p̄', and price-of-production for non-average spheres |
| Wage fluctuation kind | `WageFluctuationKind` | named string + consts | `avgprofit` | `KindWageRise`, `KindWageFall` |
| Wage effect analysis | `WageEffectAnalysis` | struct | `avgprofit` | Records original composition, wage change factor; computes new p̄' and new price of production for each sphere |
| Wage effect ID | `WageEffectAnalysisID` | named string | `avgprofit` | 96-bit hex, `NewWageEffectAnalysisID()` |
| Sphere wage outcome | `SphereWageOutcome` | struct | `avgprofit` | Per-sphere result: direction of price change and magnitude relative to original price of production |
| Wage outcome direction | `WageOutcomeDirection` | named string + consts | `avgprofit` | `KindPriceRises`, `KindPriceFalls`, `KindPriceUnchanged` |

## Fixtures

- **§main** Average capital 80c+20v, s' = 100%, p̄' = 20%; wages +25% → new v = 25, s = 15; new p̄' = 15/(105) = 14 2/7% ≈ 1429 bp; price of production unchanged
  → `WageEffectAnalysis{BaseComposition: {C:80, V:20}, WageFactor: 125}.AverageOutcome.Direction == KindPriceUnchanged`
  → `WageEffectAnalysis.NewGeneralRate ≈ 1429` (bp)
- **§lower** 50c+50v sphere, wage +25% → new v = 62.5, cost-price = 112.5; new price = 112.5 + 14 2/7% = ~128.57; was 120 → rises ~7%
  → `SphereWageOutcome{Composition: {C:50,V:50}, WageFactor: 125, NewGeneralRate: 1429}.Direction == KindPriceRises`
  → `SphereWageOutcome.NewPrice ≈ 12857` (× 100 to avoid fractional, was 12000)
- **§higher** 92c+8v sphere, wage +25% → new v = 10, cost-price = 102; new price ≈ 116.57; was 120 → falls
  → `SphereWageOutcome{Composition: {C:92,V:8}, WageFactor: 125, NewGeneralRate: 1429}.Direction == KindPriceFalls`
- **§reverse** Wage −25% → p̄' rises from 20% to 26 6/19%; lower-composition price falls; higher-composition price rises
  → `WageEffectAnalysis{WageFactor: 75}` reverses all directions above

## Invariants

- For average-composition sphere: price of production unchanged regardless of wage rise or fall [§main]
- s ≥ 0: `WageFactor ≤ 100 + s′/100` (wages cannot exceed the new value v + s); otherwise the request is refused [§main]
- Wage rise + lower-composition sphere → `SphereWageOutcome.Direction == KindPriceRises` [§lower]
- Wage rise + higher-composition sphere → `SphereWageOutcome.Direction == KindPriceFalls` [§higher]
- Wage fall reverses both of the above [§reverse]
- `WageEffectAnalysis.NewGeneralRate < OldGeneralRate` when `WageFactor > 100` (wage rise reduces p̄') [§main]
- Sum of all sphere price changes across `WageEffectAnalysis.Outcomes` balances to zero [§eleven]

## Scope

### This chapter builds
- Services: `finance-service` — wage fluctuation effect on prices of production
- New domain types: `WageFluctuation`, `WageFluctuationKind` (const group), `WageEffectAnalysis`, `WageEffectAnalysisID`, `SphereWageOutcome`, `WageOutcomeDirection` (const group)
- New HTTP endpoints: `POST /v1/avgprofit/wage-effect`, `GET /v1/avgprofit/wage-effect`, `GET /v1/avgprofit/wage-effect/{id}`
- React: `web/src/chapters/vol3/Ch11WageFluctuations.tsx` — wage-change percentage slider; table showing effect on p̄' and per-sphere price changes (average/lower/higher composition); `v3-ch11`, `circuitNode: ["P"]`, `part: "II"`
- `web/src/types.ts` mirrors: `WageEffectAnalysisResponse`, `SphereWageOutcomeResponse`
- `web/src/api.ts` functions: `createWageEffectAnalysis`, `listWageEffectAnalyses`, `getWageEffectAnalysis`

### Explicitly deferred
- Wage changes caused by shifts in value of necessities of life — Part VI (ground rent)
