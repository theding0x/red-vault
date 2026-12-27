---
chapter: 10
title: "Equalisation of the General Rate of Profit Through Competition. Market-Prices and Market-Values. Surplus-Profit"
volume: III
part: II
status: pending
primary_service: finance-service
text: "[[10-equalisation-of-the-general-rate-of-profit-through-competition-market-prices-and-market-values-surplus-profit]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Market value | `MarketValue` | struct | `avgprofit` | Value of a commodity determined by the production conditions of the bulk output in a given sphere; differs from individual values |
| Market price | `MarketPrice` | struct | `avgprofit` | Actual price in circulation; fluctuates around market value (or price of production) |
| Surplus-profit | `SurplusProfit` | struct | `avgprofit` | Excess of individual profit over average profit; earned by capitals with extra-high productivity or lower individual value |
| Capital flow | `CapitalFlow` | struct | `avgprofit` | Movement of capital between spheres in response to above/below-average profit; the equalisation mechanism |
| Capital flow direction | `CapitalFlowDirection` | named string + consts | `avgprofit` | `KindInflow` (toward high-profit sphere), `KindOutflow` (away from low-profit sphere) |
| Equalisation ID | `EqualisationID` | named string | `avgprofit` | 96-bit hex, `NewEqualisationID()` |
| Equalisation | `Equalisation` | struct | `avgprofit` | Records before/after sphere profit rates as competition redistributes capital; converges to general rate |
| Individual value | `IndividualValue` | named int64 (LabourMinutes) | `avgprofit` | Production cost of a single firm; below market-value earns surplus-profit |

## Fixtures

- **§equalisation** Sphere with above-average p': capital flows in → supply increases → market price falls → p' returns to average
  → `Equalisation{SphereName: "cotton", InitialRate: 3000, TargetRate: 2200}.IsConverging == true`
- **§surplus-profit** Individual firm produces at 60% of sphere's average SNLT; individual value < market value
  → `SurplusProfit{IndividualValue: 60, MarketValue: 100, OutputQty: 1000, GeneralRate: 2200}.Amount > 0`
- **§market-value** Bulk of sphere's output produced under middling conditions → market value = those conditions
  → `MarketValue{BulkConditionValue: 100, BestConditionValue: 80, WorstConditionValue: 130}.Value == 100`
- **§market-price** Market price = 95 vs market value 100 → price below value; capital exits sphere
  → `CapitalFlow{MarketPrice: 95, MarketValue: 100}.Direction == KindOutflow`

## Invariants

- `SurplusProfit.Amount == (MarketValue - IndividualValue) * OutputQty` [§surplus-profit]
- `SurplusProfit.Amount >= 0` — negative surplus-profit means the firm earns less than average [§surplus-profit]
- `Equalisation` converges: as capital flows in, `CurrentRate` moves toward `GeneralRate` [§equalisation]
- `CapitalFlow.Direction == KindInflow` when `CurrentSphereRate > GeneralRate` [§competition]
- `CapitalFlow.Direction == KindOutflow` when `CurrentSphereRate < GeneralRate` [§competition]
- `MarketValue.Case` follows the rounded market-value: at the bulk's value the average conditions regulate (I), above it the worse (II), below it the better (III); Marx gives no numerical threshold for a weighty extreme [§market-value]
- `ComputeSocialEqualisation`: with each sphere's demand held at C × (1 + p′), the final capitals sum to ΣC, the final profits to ΣS, and every sphere draws ΣS/ΣC to the nearest unit [§equalisation]
- Sum of `ValuePriceDeviation` across all spheres in `SocialCapitalAggregate` == 0 [§nine/ten]

## Scope

### This chapter builds
- Services: `finance-service` — market value/price and surplus-profit; capital flow simulation
- New domain types: `MarketValue`, `MarketPrice`, `SurplusProfit`, `CapitalFlow`, `CapitalFlowDirection` (const group), `EqualisationID`, `Equalisation`, `IndividualValue`
- New HTTP endpoints: `POST /v1/avgprofit/market-value`, `GET /v1/avgprofit/market-value/{id}`, `POST /v1/avgprofit/surplus-profit`, `GET /v1/avgprofit/surplus-profit/{id}`, `POST /v1/avgprofit/capital-flow`, `GET /v1/avgprofit/equalisation/{id}`, `POST /v1/avgprofit/social-equalisation` (all spheres together; not persisted)
- React: `web/src/chapters/vol3/Ch10Equalisation.tsx` — interactive capital-flow visualiser; sphere selector showing current vs general rate; surplus-profit calculator for below-average-value firms; `v3-ch10`, `circuitNode: ["C-prime-M-prime", "M-C"]`, `part: "II"`
- `web/src/types.ts` mirrors: `MarketValueResponse`, `SurplusProfitResponse`, `CapitalFlowResponse`, `EqualisationResponse`
- `web/src/api.ts` functions: `createMarketValue`, `computeSurplusProfit`, `createCapitalFlow`, `getEqualisation`

### Explicitly deferred
- Surplus-profit becoming permanent ground rent — Ch. 37–45 (Part VI)
- Commercial capital's role in equalisation — Ch. 16–18 (Part IV)
