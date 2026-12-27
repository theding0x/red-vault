---
chapter: 2
title: The Rate of Profit
volume: III
part: I
status: pending
primary_service: finance-service
text: "[[02-the-rate-of-profit]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Rate of profit (p') | `RateOfProfit` | struct | `profit` | p' = s/(c+v) = s/C; surplus measured against total capital |
| Rate of surplus-value (s') | `RateOfSurplusValue` | named int64 (basis points) | `profit` | s' = s/v × 10000; reused from Vol. I framing, expressed here in Vol. III context |
| Total capital (C) | `TotalCapital` | named int64 (LabourMinutes) | `profit` | C = c + v; denominator for rate of profit |
| Profit rate ID | `ProfitRateID` | named string | `profit` | 96-bit hex, `NewProfitRateID()` |
| Profit rate analysis | `ProfitRateAnalysis` | struct | `profit` | Stores c, v, s, computed p' and s'; records the gap between them |
| Mystification index | `MystificationDegree` | named int64 (basis points) | `profit` | (s' - p') / s' × 10000; quantifies how much profit-form conceals surplus origin |

## Fixtures

- **§2** Capital: 400c + 100v + 100s; p' = s/C = 100/500 = 20%; s' = 100/100 = 100%
  → `ProfitRateAnalysis{C: 400, V: 100, S: 100}.ProfitRate == 2000` (bp) and `.SurplusValueRate == 10000` (bp)
- **§2** c is the capital advanced, fixed capital in full. On Ch. 1's figures: 1580c + 100v + 100s, p' = 100/1680
  → `ComputeAdvancedRateOfProfit(100, CapitalOutlay{400, 100, 20, 1200}).BasisPoints == 595`
- **§2** p' : s' = v : C; 20% : 100% = 100 : 500 — profit rate always smaller than surplus-value rate
  → `ProfitRateAnalysis.ProfitRate < ProfitRateAnalysis.SurplusValueRate` for any c > 0
- **§2** If v = C (no constant capital), then p' = s' — the only case of equality
  → `ProfitRateAnalysis{C: 0, V: 100, S: 100}.ProfitRate == ProfitRateAnalysis.SurplusValueRate`

## Invariants

- `ProfitRateAnalysis.ProfitRate == round_half_up(SurplusValue * 10000 / TotalCapital)`, `TotalCapital` being the capital advanced [§2]
- `ProfitRateAnalysis.SurplusValueRate == SurplusValue * 10000 / VariableCapital` [§2]
- `ProfitRateAnalysis.ProfitRate <= ProfitRateAnalysis.SurplusValueRate` always [§2]
- `ProfitRateAnalysis.ProfitRate == ProfitRateAnalysis.SurplusValueRate` only when `ConstantCapital == 0` [§2]
- `MystificationDegree == (SurplusValueRate - ProfitRate) * 10000 / SurplusValueRate` [§2]
- `p' = s/(c+v)` may be reckoned on a money circuit's own `c`, `v` and `s` (`money_circuit_id`); the caller then states none of them

## Scope

### This chapter builds
- Services: `finance-service` — rate-of-profit computation and storage
- New domain types: `RateOfProfit`, `ProfitRateID`, `RateOfSurplusValue` (Vol. III alias), `TotalCapital`, `ProfitRateAnalysis`, `MystificationDegree`
- New HTTP endpoints: `POST /v1/profit/rate`, `GET /v1/profit/rate`, `GET /v1/profit/rate/{id}`
- React: `web/src/chapters/vol3/Ch02RateOfProfit.tsx` — p' vs s' comparison display, mystification visualisation; `v3-ch02`, `circuitNode: ["P"]`, `part: "I"`
- `web/src/types.ts` mirrors: `ProfitRateAnalysisResponse`
- `web/src/api.ts` functions: `computeProfitRate`, `listProfitRates`, `getProfitRate`

### Explicitly deferred
- General rate of profit formed across branches — Ch. 8–9
- Effect of turnover on rate — Ch. 4
- Profit divided into interest and enterprise profit — Ch. 22–23
