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
| Capital concentration | `CapitalConcentration` | struct | `tendency` | Growth of individual capital through accumulation of surplus-value |
| Capital centralisation | `CapitalCentralisation` | struct | `tendency` | Absorption of many small capitals into fewer large capitals through competition and credit |
| Crisis | `Crisis` | struct | `tendency` | Violent temporary resolution of contradictions; writes down constant capital c by a percentage, v and s held as they were; carries `ConstantCapital`, `VariableCapital`, `SurplusValue` (LabourMinutes), from which the rates before and after are derived |
| Crisis ID | `CrisisID` | named string | `tendency` | 96-bit hex, `NewCrisisID()` |
| Part III summary | `PartIIISummary` | struct | `tendency` | Aggregates trajectory, counteracting scenarios, and crisis events into a complete model of the law |

## Fixtures

- **§I** Falling p' + rising mass: C doubles, p' halves, mass of profit unchanged; then C triples at same rate → mass grows
  → `InternalContradiction{Kind: KindFallingRateRisingMass}.IsCoexistent == true`
- **§over-production** Commodities produced at prices-of-production cannot find buyers at those prices → crisis
  → `Overproduction{ExcessCommodityValue: 50000, RealisableValue: 40000}.UnrealisedValue == 10000`
- **§concentration** Accumulation from surplus-value grows single capital over three periods
  → `CapitalConcentration{InitialC: 1000000, SurplusValueRate: 2000, Periods: 3}.FinalC > InitialC`
- **§centralisation** Ten capitals of 100,000 absorbed into one of 1,000,000 through competition
  → `CapitalCentralisation{AbsorbedCapitals: 10, AbsorbedSize: 100000}.ResultingCapital == 1000000`
- **§III** `the depreciation of the elements of constant capital would itself tend to raise the rate of profit`: 80c + 20v + 10s, c written down by 30% to 56 (illustrative figures; the chapter gives none)
  → `Crisis{ConstantCapitalWritedown: 30, ConstantCapital: 80, VariableCapital: 20, SurplusValue: 10}`: `PreCrisisProfitRate == 1000`, `PostCrisisProfitRate == 1316` (bp; 10/76)

## Invariants

- `InternalContradiction.IsCoexistent == true` for `KindFallingRateRisingMass` when C grows [§I]
- `Overproduction.UnrealisedValue == ExcessCommodityValue - RealisableValue` [§over-production]
- `CapitalConcentration.FinalC > CapitalConcentration.InitialC` [§concentration]
- `Crisis.PreCrisisProfitRate == s / (c + v)` and `Crisis.PostCrisisProfitRate == s / ((1 - w)c + v)`, in basis points rounded half up; only c is written down, never v [§III]
- `Crisis.PostCrisisProfitRate > Crisis.PreCrisisProfitRate` when c > 0 and s > 0, up to basis-point rounding (crisis restores conditions temporarily) [§III]
- `Crisis.ConstantCapitalWritedown` is an integer percentage from 1 to 99; c, v, s ≥ 0 and c + v > 0 [structural]
- `PartIIISummary.Trajectory` references a `CompositionTrajectory` from Ch. 13 [structural]

## Scope

### This chapter builds
- Services: `finance-service` — internal contradictions and crisis modelling in `tendency` package
- New domain types: `InternalContradiction`, `ContradictionKind` (const group), `Overproduction`, `Overaccumulation`, `CapitalConcentration`, `CapitalCentralisation`, `Crisis`, `CrisisID`, `PartIIISummary`
- New HTTP endpoints: `POST /v1/tendency/crisis`, `GET /v1/tendency/crisis`, `GET /v1/tendency/crisis/{id}`, `POST /v1/tendency/contradiction`, `GET /v1/tendency/contradiction/{id}`, `GET /v1/tendency/summary`
- React: `web/src/chapters/vol3/Ch15InternalContradictions.tsx` — contradiction taxonomy display; crisis event form; concentration/centralisation visualisation; Part III summary panel; `v3-ch15`, `circuitNode: ["P", "C-prime-M-prime"]`, `part: "III"`
- `web/src/types.ts` mirrors: `InternalContradictionResponse`, `CrisisResponse`, `CapitalConcentrationResponse`, `CapitalCentralisationResponse`, `PartIIISummaryResponse`
- `web/src/api.ts` functions: `createCrisis`, `listCrises`, `getCrisis`, `createContradiction`, `getPartIIISummary`

### Explicitly deferred
- Commercial capital as a specific arena where over-production manifests — Ch. 16–20 (Part IV)
- Credit as both accelerator of accumulation and mechanism of crisis — Ch. 25–27
