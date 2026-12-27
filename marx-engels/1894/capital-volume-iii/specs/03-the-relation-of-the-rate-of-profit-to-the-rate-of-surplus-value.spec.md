---
chapter: 3
title: "The Relation of the Rate of Profit to the Rate of Surplus-Value"
volume: III
part: I
status: pending
primary_service: finance-service
text: "[[03-the-relation-of-the-rate-of-profit-to-the-rate-of-surplus-value]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Profit-rate formula | `ProfitRateFormula` | struct | `profit` | p' = s'(v/C); captures the three-variable relation |
| Capital composition ratio | `CompositionRatio` | struct | `profit` | v/C as a fraction; the organic-composition index from the profit-rate side |
| Variation case | `VariationCase` | named string + consts | `profit` | `CaseSConstantVCVariable`, `CaseSVariableVCConstant`, `CaseBothVariable`; which factors change |
| Profit rate comparison | `ProfitRateComparison` | struct | `profit` | Two capitals side-by-side: p'₁ : p'₂ = v₁/C₁ : v₂/C₂ when s' equal |
| Variation analysis ID | `VariationAnalysisID` | named string | `profit` | 96-bit hex, `NewVariationAnalysisID()` |
| Variation analysis | `VariationAnalysis` | struct | `profit` | Records initial and changed c, v, s', computes resulting p' shift |

## Fixtures

- **§I.1** `80c + 20v + 20s`: s' = 100%, p' = 20%; `80c + 20v + 10s`: s' = 50%, p' = 10%
  → `ProfitRateFormula{C: 80, V: 20, SRate: 10000}.ProfitRate == 2000` (bp)
  → `ProfitRateFormula{C: 80, V: 20, SRate: 5000}.ProfitRate == 1000` (bp)
- **§I.1** Two capitals equal s' = 100%: 15,000C = 12,000c + 3,000v → p' = 20%; same capital with 13,000c + 2,000v → p' = 13⅓%
  → `ProfitRateComparison` with equal s' shows rates proportional to v
- **§I.3** s' = 100%, v = 20v, three compositions: C = 100 → p' = 20%; C = 120 → p' = 16⅔%; C = 80 → p' = 25%
  → `VariationAnalysis{Case: CaseSConstantVCVariable}` correctly holds s' fixed and varies C
- **§II.1** Same v/C = 20%, s' = 100% → p' = 20%; s' = 50% → p' = 10%; ratio 100:50 = 20:10
  → `VariationAnalysis{Case: CaseSVariableVCConstant}.ProportionalChange == true`

## Invariants

- `ProfitRateFormula.ProfitRate == SurplusValueRate * VariableCapital / TotalCapital` (integer arithmetic with basis-point precision) [§intro]
- `VariationAnalysis.ProportionalChange` is true exactly when v/C is unchanged (compared on the magnitudes, not on rounded basis points) and the initial s' is non-zero [§II]
- `ProfitRateComparison` with equal s': `P1 : P2 == V1/C1 : V2/C2` [§I]
- `VariationAnalysis` with s' constant and v/C rising: `NewProfitRate > OldProfitRate` [§I.4c]
- `VariationAnalysis` with s' constant and v/C falling: `NewProfitRate < OldProfitRate` [§I.4a]
- `ProfitRateFormula.ProfitRate == 0` when `VariableCapital == 0` [§intro]

## Scope

### This chapter builds
- Services: `finance-service` — profit-rate variation analysis
- New domain types: `ProfitRateFormula`, `CompositionRatio`, `VariationCase` (const group), `ProfitRateComparison`, `VariationAnalysisID`, `VariationAnalysis`
- New HTTP endpoints: `POST /v1/profit/variation`, `GET /v1/profit/variation`, `GET /v1/profit/variation/{id}`, `POST /v1/profit/compare`
- React: `web/src/chapters/vol3/Ch03ProfitRateRelation.tsx` — interactive slider showing how p' shifts as s', v, C vary; `v3-ch03`, `circuitNode: ["P"]`, `part: "I"`
- `web/src/types.ts` mirrors: `VariationAnalysisResponse`, `ProfitRateComparisonResponse`
- `web/src/api.ts` functions: `analyseVariation`, `compareProfitRates`

### Explicitly deferred
- Annual rate (with turnover factor n) — Ch. 4
- Equalisation across branches to general rate — Ch. 9
