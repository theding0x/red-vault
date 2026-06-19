---
chapter: 5
title: "Economy in the Employment of Constant Capital"
volume: III
part: I
status: pending
primary_service: finance-service
text: "[[05-economy-in-the-employment-of-constant-capital]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Constant capital economy | `ConstantCapitalEconomy` | struct | `profit` | Saving in c that raises p' without changing s or v |
| Economy kind | `EconomyKind` | named string + consts | `profit` | `KindSharedConditions`, `KindWasteReduction`, `KindWorkdayExtension`, `KindImprovedMachinery`, `KindRawMaterialSaving` |
| Shared production condition | `SharedCondition` | struct | `profit` | Buildings, lighting, heating used communally; amortised across labourers |
| Waste reduction | `WasteReduction` | struct | `profit` | Reduction in raw material waste; lowers c without changing s or v |
| Workday extension effect | `WorkdayExtensionEffect` | struct | `profit` | Same fixed capital serving more hours; fixed c spread over more surplus |
| Economy analysis ID | `EconomyAnalysisID` | named string | `profit` | 96-bit hex, `NewEconomyAnalysisID()` |
| Economy analysis | `EconomyAnalysis` | struct | `profit` | Records original c, v, s, economy saving; computes old and new p' |

## Fixtures

- **§I** Fixed capital of £1,200 serves 10 or 16 hours alike; extending the working-day raises p' by spreading fixed-c over more surplus-value
  → `WorkdayExtensionEffect{FixedCapital: 1200, OriginalHours: 10, ExtendedHours: 16}.ProfitRateGain > 0`
- **§I** Two enterprises with equal s = £1,000 off equal v = £1,000: A has c = £9,000 → p' = 10%; B has c = £11,000 → p' = 8⅓%
  → `EconomyAnalysis{C: 9000, V: 1000, S: 1000}.ProfitRate == 1000` (bp); `{C: 11000}.ProfitRate ≈ 833` (bp)
- **§III** Waste cotton in spinning: each lb of waste reclaimed reduces c per unit; p' rises
  → `WasteReduction{OriginalWaste: 100, RecoveredWaste: 40, PricePerUnit: 5}.ConstantCapitalSaving == 200`
- **§IV** Communal boiler-house shared by 12 factories; each factory's c reduced vs operating own boiler
  → `SharedCondition{SharedCost: 1200, ParticipantCount: 12}.SavingPerParticipant == 100` (relative to solo cost)

## Invariants

- `EconomyAnalysis.NewProfitRate > EconomyAnalysis.OldProfitRate` when `ConstantCapitalSaving > 0` and s, v unchanged [§I]
- `EconomyAnalysis.OldProfitRate == SurplusValue / (OldConstantCapital + VariableCapital)` [§I]
- `EconomyAnalysis.NewProfitRate == SurplusValue / (OldConstantCapital - Saving + VariableCapital)` [§I]
- `WorkdayExtensionEffect.ProfitRateGain >= 0`; zero only if fixed capital share of c is zero [§I]
- `SharedCondition.SavingPerParticipant == (SoloCost - SharedCost) / ParticipantCount` [§IV]

## Scope

### This chapter builds
- Services: `finance-service` — constant-capital economy modelling
- New domain types: `ConstantCapitalEconomy`, `EconomyKind` (const group), `SharedCondition`, `WasteReduction`, `WorkdayExtensionEffect`, `EconomyAnalysisID`, `EconomyAnalysis`
- New HTTP endpoints: `POST /v1/profit/economy`, `GET /v1/profit/economy`, `GET /v1/profit/economy/{id}`
- React: `web/src/chapters/vol3/Ch05ConstantCapitalEconomy.tsx` — form selecting economy kind, inputs, displays old vs new p'; `v3-ch05`, `circuitNode: ["P"]`, `part: "I"`
- `web/src/types.ts` mirrors: `EconomyAnalysisResponse`, `SharedConditionResponse`, `WasteReductionResponse`
- `web/src/api.ts` functions: `createEconomyAnalysis`, `listEconomyAnalyses`, `getEconomyAnalysis`

### Explicitly deferred
- Economy in constant capital as a counteracting force to the falling rate of profit — Ch. 14
- Large-scale industry's imperatives for economy — Ch. 15 (Vol. I reference)
