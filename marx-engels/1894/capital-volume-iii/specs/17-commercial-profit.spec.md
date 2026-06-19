---
chapter: 17
title: "Commercial Profit"
volume: III
part: IV
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/17-commercial-profit.md
---

# Ch. 17 — Commercial Profit

## Summary

Commercial profit is not created by trade but is a deduction from the social mass of surplus-value produced in the sphere of production. Industrial capitalists compute the general rate of profit on the total capital (productive + commercial), so the rate they realise is lower than if commercial capital did not exist. The commercial capitalist earns this reduced rate on the money they advance, enabling industrial capitalists to sell at prices of production while the merchant realises the retail mark-up. The chapter also covers the exploitation of commercial workers whose unpaid labour swells the merchant's profit without creating new value.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Commercial profit | `CommercialProfit` | `merchant` | Deduction from social surplus-value; not new value |
| Commercial profit ID | `CommercialProfitID` | `merchant` | `string`; 96-bit hex via `NewCommercialProfitID()` |
| Adjusted general rate | `AdjustedGeneralRate` | `merchant` | p′ recomputed including commercial capital in denominator; basis points |
| Surplus-value deduction | `SurplusValueDeduction` | `merchant` | Portion of surplus-value transferred to merchant; `LabourMinutes int64` |
| Commercial worker | `CommercialWorker` | `merchant` | Wage-worker employed by merchant; sells labour-power, creates no value |
| Unpaid commercial labour | `UnpaidCommercialLabour` | `merchant` | Labour beyond necessary labour of commercial worker; `LabourMinutes int64` |
| Wholesale–retail spread | `WholesaleRetailSpread` | `merchant` | Difference between merchant's buying price and selling price; pence |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| 720 productive + 180 commercial | `ProductiveCapital=720000` p, `CommercialCapital=180000` p, `SurplusValue=144000` p → `GeneralRate=1600` bp (16%); industrial sells to merchant at 16% on 720 = £115.2; merchant sells at 16% on 900 = £144 | Ch. 17 |
| Commercial clerk | `NecessaryLabourMinutes=14400` (4 hrs/day), `WorkdayMinutes=28800` (8 hrs/day); unpaid = 14400 min → transfers to merchant profit without creating value | Ch. 17 |

## Invariants

1. `CommercialProfit.Value + ProductiveCapitalistProfit.Value == TotalSurplusValue` (conservation).
2. `AdjustedGeneralRate.RateBP < UnadjustedGeneralRate.RateBP` — including commercial capital in denominator lowers the rate.
3. `UnpaidCommercialLabour.Minutes >= 0` — commercial workers may be fully paid (zero unpaid) but never over-paid.
4. Commercial capital creates no new value: `CommercialProfit.NewValueCreated == 0`.

## Scope

### New domain files
- `services/finance-service/internal/merchant/commercial_profit.go` — `CommercialProfit`, `CommercialProfitID`, `NewCommercialProfitID()`, `AdjustedGeneralRate`, `SurplusValueDeduction`, `CommercialWorker`, `UnpaidCommercialLabour`, `WholesaleRetailSpread`

### New store methods
```go
CreateCommercialProfit(ctx, *CommercialProfit) error
GetCommercialProfit(ctx, CommercialProfitID) (*CommercialProfit, error)
ListCommercialProfits(ctx) ([]*CommercialProfit, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00018_v3_ch17_commercial_profit.sql`
- `services/finance-service/internal/store/migrations/00019_v3_ch17_seed.sql` — seed ID prefix `5eed000000000000001700`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/merchant/commercial-profit` | `handleCreateCommercialProfit` | Compute adjusted general rate + deduction |
| GET | `/v1/merchant/commercial-profit` | `handleListCommercialProfits` | Returns `[]` not `null` |
| GET | `/v1/merchant/commercial-profit/{id}` | `handleGetCommercialProfit` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch17CommercialProfit.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch17", volume: 3, part: 4, circuitNode: ["C_prime", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `CommercialProfit`, `AdjustedGeneralRate`, `CommercialWorker`
- `web/src/api.ts`: `createCommercialProfit`, `listCommercialProfits`, `getCommercialProfit`

### docs/architecture.md
- Flip Ch. 17 row from `Pending` to `Done`
- Add `### Ch. 17 — Commercial Profit` section
