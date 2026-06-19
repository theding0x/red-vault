---
chapter: 13
title: "The Law As Such"
volume: III
part: III
status: pending
primary_service: finance-service
text: "[[13-the-law-as-such]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Falling profit rate law | `FallingProfitRateLaw` | struct | `tendency` | The structural tendency: rising organic composition with constant s' → falling p' |
| Organic composition trajectory | `CompositionTrajectory` | struct | `tendency` | Time series of c, v, s', p' showing the law operating across periods |
| Composition trajectory ID | `CompositionTrajectoryID` | named string | `tendency` | 96-bit hex, `NewCompositionTrajectoryID()` |
| Trajectory period | `TrajectoryPeriod` | struct | `tendency` | One time-step: c, v, s (derived), p' |
| Mass of profit | `MassOfProfit` | named int64 (LabourMinutes) | `tendency` | Total profit = s; may rise even as rate falls (more total capital advanced) |
| Rate–mass contradiction | `RateMassContradiction` | struct | `tendency` | Captures the paradox: p' falls while mass of profit grows due to rising C |
| Absolute overaccumulation | `AbsoluteOveraccumulation` | struct | `tendency` | Point where additional capital produces zero or negative additional surplus-value |

## Fixtures

- **§law** s' = 100%, v = 100 throughout; c rises: 50→100→200→300→400
  → p': 66.7% → 50% → 33.3% → 25% → 20%
  → `CompositionTrajectory{Periods: [{C:150,V:100,S:100}, {C:200,V:100,S:100}, …]}.ProfitRates == [6667, 5000, 3333, 2500, 2000]` (bp)
- **§rate-mass** C = 1,000,000, s' = 20%, p' = 20% → mass of profit = 200,000
  vs C = 2,000,000, s' = 10%, p' = 10% → mass of profit = 200,000 (same mass despite halved rate)
  → `RateMassContradiction{OldC: 1000000, OldRate: 2000, NewC: 2000000, NewRate: 1000}.MassChange == 0`
- **§rate-mass** C = 3,000,000, s' = 10%, p' = 10% → mass = 300,000 > original 200,000; rate still lower
  → `RateMassContradiction{NewC: 3000000, NewRate: 1000}.MassChange > 0` (mass rose, rate still fell)
- **§overaccumulation** Additional capital ΔC yields Δs = 0 (fully absorbed into constant capital, no new labour)
  → `AbsoluteOveraccumulation{DeltaC: 1000, DeltaSurplusValue: 0}.IsAbsolute == true`

## Invariants

- `TrajectoryPeriod.ProfitRate == SurplusValue * 10000 / (ConstantCapital + VariableCapital)` [§law]
- In `CompositionTrajectory`: as c grows and v constant, `ProfitRate` falls monotonically [§law]
- `FallingProfitRateLaw.Rate < FallingProfitRateLaw.SurplusValueRate` for all c > 0 [§law]
- `RateMassContradiction.NewMass == NewC * NewRate / 10000` [§rate-mass]
- `AbsoluteOveraccumulation.IsAbsolute == DeltaSurplusValue <= 0` [§overaccumulation]

## Scope

### This chapter builds
- Services: `finance-service` — new domain package `tendency`; falling-rate trajectory CRUD
- New domain package: `services/finance-service/internal/tendency/`
- New domain types: `FallingProfitRateLaw`, `CompositionTrajectory`, `CompositionTrajectoryID`, `TrajectoryPeriod`, `MassOfProfit`, `RateMassContradiction`, `AbsoluteOveraccumulation`
- New HTTP endpoints: `POST /v1/tendency/trajectory`, `GET /v1/tendency/trajectory`, `GET /v1/tendency/trajectory/{id}`, `POST /v1/tendency/rate-mass`, `GET /v1/tendency/rate-mass/{id}`
- New api-gateway proxy rule: `/v1/tendency/` → `finance-service:8085`
- React: `web/src/chapters/vol3/Ch13FallingProfitLaw.tsx` — time-series chart of c, v, p'; rate-vs-mass dual display; `v3-ch13`, `circuitNode: ["P"]`, `part: "III"`
- `web/src/types.ts` mirrors: `CompositionTrajectoryResponse`, `TrajectoryPeriodResponse`, `RateMassContradictionResponse`
- `web/src/api.ts` functions: `createCompositionTrajectory`, `listCompositionTrajectories`, `getCompositionTrajectory`, `computeRateMassContradiction`

### Explicitly deferred
- Counteracting influences that slow the fall — Ch. 14
- Internal contradictions (over-production, crises) — Ch. 15
