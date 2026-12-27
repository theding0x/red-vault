---
chapter: 15
title: "Exposition of the Internal Contradictions of the Law"
volume: III
part: III
status: pending
primary_service: finance-service
text: "[[15-exposition-of-the-internal-contradictions-of-the-law]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Internal contradiction | `InternalContradiction` | struct | `tendency` | A pair of tendencies that develop together but pull in opposite directions |
| Contradiction kind | `ContradictionKind` | named string + consts | `tendency` | `KindFallingRateRisingMass`, `KindOverproductionUnderConsumption`, `KindOveraccumulationRelativeOverpopulation`, `KindConcentrationCentralisation` |
| Over-production | `Overproduction` | struct | `tendency` | Excess commodity-capital that cannot be realised at prevailing prices of production |
| Over-accumulation | `Overaccumulation` | struct | `tendency` | Excess capital (relative or absolute) that yields below-average or zero profit |
| Capital concentration | `CapitalConcentration` | struct | `tendency` | Growth of an individual capital out of its own profit: each period it adds the profit `p′·C` less the revenue the capitalist consumes. Carries `InitialC` (LabourMinutes), `ProfitRate` (p′ on the whole capital, bp), `RevenueShare` (share of profit consumed as revenue, bp), `Periods`. The rate of surplus-value is not a rate of growth of the whole capital, since p′ = s′ only if c = 0 |
| Capital centralisation | `CapitalCentralisation` | struct | `tendency` | Absorption of many small capitals into fewer large capitals through competition and credit |
| Crisis | `Crisis` | struct | `tendency` | Violent temporary resolution of contradictions; writes down constant capital c by a percentage, v and s held as they were; carries `ConstantCapital`, `VariableCapital`, `SurplusValue` (LabourMinutes), from which the rates before and after are derived |
| Crisis signal | `CrisisSignal`, `CrisisSignalKind` | struct, named string | `tendency` | Read from `Overproduction` and/or `Overaccumulation`: `realisation_failure`, `relative_overaccumulation`, `absolute_overaccumulation`; empty on a `Crisis` whose writedown was stated |
| Crisis ID | `CrisisID` | named string | `tendency` | 96-bit hex, `NewCrisisID()` |
| Part III summary | `PartIIISummary` | struct | `tendency` | Aggregates trajectory, counteracting scenarios, and crisis events into a complete model of the law |

## Fixtures

- **§I** composition `50c + 50v to 75c + 25v` at s' = 100%: `a capital of 1,000 will yield a profit of 500 in the first case, and in the second a Capital of 4,000 will yield a profit of 1,000`
  → `NewRateMassInternalContradiction(ComputeRateMassContradiction(1000, 5000, 4000, 2500), …).IsCoexistent == true`
- **§over-production** (illustrative figures; the chapter gives none)
  → `Overproduction{ExcessCommodityValue: 50000, RealisableValue: 40000}.UnrealisedValue == 10000`
- **§III** `If a total capital of 1,000 yielded a profit of 100, and after being increased to 1,500 still yielded 100`
  → rate 1000 → 667 bp; `ComputeAbsoluteOveraccumulation(500, 0).IsAbsolute == true`
- **§IV** (in shillings) cost-price 20, rate 10%: the price of production `remains unaltered = 22s.` while the value falls to 21s.
  → `ComputePriceOfProduction(…, 20, 20, 1000, 21)`: `Price == 22`, `Deviation == 1`
- **§concentration** `being equal to the profit minus the revenue consumed by the capitalists`: 1,000,000 at p′ = 20%, half the profit consumed, three periods (illustrative figures)
  → `CapitalConcentration{InitialC: 1000000, ProfitRate: 2000, RevenueShare: 5000, Periods: 3}.Path == [1000000, 1100000, 1210000, 1331000]`
- **§concentration** `yet more can be accumulated out of 100 than out of 20`: a capital of 1,000 with 100 of added labour (p′ = 10%) against a capital of 100 with 20 (p′ = 20%), the added labour taken as profit as Marx's rates take it, nothing consumed
  → `CapitalConcentration{InitialC: 1000, ProfitRate: 1000, Periods: 1}.FinalC == 1100` and `CapitalConcentration{InitialC: 100, ProfitRate: 2000, Periods: 1}.FinalC == 120`: the higher rate gives the faster increment, the larger capital the larger mass
- **§centralisation** Ten capitals of 100,000 absorbed into one of 1,000,000 through competition
  → `CapitalCentralisation{AbsorbedCapitals: 10, AbsorbedSize: 100000}.ResultingCapital == 1000000`
- **§III** `the depreciation of the elements of constant capital would itself tend to raise the rate of profit`: 80c + 20v + 10s, c written down by 30% to 56 (illustrative figures; the chapter gives none)
  → `Crisis{ConstantCapitalWritedown: 30, ConstantCapital: 80, VariableCapital: 20, SurplusValue: 10}`: `PreCrisisProfitRate == 1000`, `PostCrisisProfitRate == 1316` (bp; 10/76)

- **§III** `If a total capital of 1,000 yielded a profit of 100, and after being increased to 1,500 still yielded 100`, settled by `the withdrawal and even the partial destruction of capital amounting to the full value of additional capital` (the composition 1,200c + 300v is illustrative)
  → `NewCrisisFromSignal(DeriveCrisisSignal(nil, {ExcessCapital: 500, AverageProfitRate: 1000, ActualProfitRate: 0}), 1200, 300, 100)`: `Signal == absolute_overaccumulation`, `ConstantCapitalWritedown == 42`, rates 667 → 1004 (seed 1507)
- unsold commodities (illustrative figures): 10 of value on 80c + 20v + 10s
  → `Signal == realisation_failure`, `ConstantCapitalWritedown == 13`, rates 1000 → 1116 (seed 1508)

## Invariants

- For `KindFallingRateRisingMass` read from figures (`rate_mass_id`), `IsCoexistent` is true exactly when the rate fell and the mass rose; recorded by name alone it is taken on the chapter's word [§I]
- `Overaccumulation.ExcessCapital ≥ 0` and `AverageProfitRate ≥ 0`; `ActualProfitRate` may be negative (`no more, or even less, profit than capital C before its expansion`), and any rate ≤ 0 is absolute [§III]
- `Overproduction.UnrealisedValue == ExcessCommodityValue - RealisableValue` [§over-production]
- Each period `C ← C + accumulated`, with `profit = C · ProfitRate / 10000` and `accumulated = profit · (10000 − RevenueShare) / 10000`, both truncated; so the increment never exceeds `p′ · C` [§concentration]
- `CapitalConcentration.FinalC ≥ InitialC`; it equals `InitialC` when the whole profit is consumed (`RevenueShare == 10000`, simple reproduction) or nothing is profited [§concentration]
- `ProfitRate ≥ 0`, `RevenueShare` from 0 to 10000, `Periods ≥ 1` [structural]
- `Crisis.PreCrisisProfitRate == s / (c + v)` and `Crisis.PostCrisisProfitRate == s / ((1 - w)c + v)`, in basis points rounded half up; only c is written down, never v [§III]
- `Crisis.PostCrisisProfitRate > Crisis.PreCrisisProfitRate` when c > 0 and s > 0, up to basis-point rounding (crisis restores conditions temporarily) [§III]
- `Crisis.ConstantCapitalWritedown` is an integer percentage from 1 to 99; c, v, s ≥ 0 and c + v > 0 [structural]
- A derived crisis (model assumptions, not the chapter's: it gives no threshold and no formula): any unrealised value signals `realisation_failure`; excess capital earning below the average rate signals relative over-accumulation, earning nothing absolute; over-accumulation names the signal when both hold; the capital depreciated is the larger of excess capital and unrealised value, written off constant capital alone as `depreciated / c` in whole percent, half-up, held within 1–99
- `PartIIISummary.Trajectory` references a `CompositionTrajectory` from Ch. 13 [structural]

## Scope

### This chapter builds
- Services: `finance-service` — internal contradictions and crisis modelling in `tendency` package
- New domain types: `InternalContradiction`, `ContradictionKind` (const group), `Overproduction`, `Overaccumulation`, `CapitalConcentration`, `CapitalCentralisation`, `Crisis`, `CrisisID`, `PartIIISummary`
- New HTTP endpoints: `POST /v1/tendency/crisis`, `GET /v1/tendency/crisis`, `GET /v1/tendency/crisis/{id}`, `POST /v1/tendency/contradiction`, `GET /v1/tendency/contradiction/{id}`, `GET /v1/tendency/summary`
- `POST /v1/tendency/crisis` takes `overproduction` and/or `overaccumulation` in place of `constant_capital_writedown`; the response carries `signal`, `unrealised_value`, `excess_capital`; migrations `00175`, `00176`
- React: `web/src/chapters/vol3/Ch15InternalContradictions.tsx` — contradiction taxonomy display; crisis event form; concentration/centralisation visualisation; Part III summary panel; `v3-ch15`, `circuitNode: ["P", "C-prime-M-prime"]`, `part: "III"`
- `web/src/types.ts` mirrors: `InternalContradictionResponse`, `CrisisResponse`, `CapitalConcentrationResponse`, `CapitalCentralisationResponse`, `PartIIISummaryResponse`
- `web/src/api.ts` functions: `createCrisis`, `listCrises`, `getCrisis`, `createContradiction`, `getPartIIISummary`

### Explicitly deferred
- Any derivation of a `Crisis` from the §IV concentration and centralisation values
- A crisis that arises in the running simulation: it is derived from figures the caller gives to `POST /v1/tendency/crisis`
- Commercial capital as a specific arena where over-production manifests — Ch. 16–20 (Part IV)
- Credit as both accelerator of accumulation and mechanism of crisis — Ch. 25–27
