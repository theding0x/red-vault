---
chapter: 20
title: "Historical Facts about Merchant's Capital"
volume: III
part: IV
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/20-historical-facts-about-merchant-s-capital.md
---

# Ch. 20 — Historical Facts about Merchant's Capital

## Summary

Merchant's capital is the oldest historically independent form of capital, existing before capitalism proper under the formula M—C—M′. In pre-capitalist modes (Venice, Genoa, Dutch carrying trade), it extracted profit through unequal exchange between undeveloped producing communities, not through the exploitation of wage-labour. As industrial capitalism develops, merchant's capital is subordinated to productive capital and becomes a mere functional form of it. The chapter establishes an inverse relationship: the more developed industrial capitalism, the smaller the relative importance of merchant's capital. This historical analysis closes Part IV.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Historical merchant capital | `HistoricalMerchantCapital` | `merchant` | Pre-capitalist or early form of merchant's capital |
| Historical merchant capital ID | `HistoricalMerchantCapitalID` | `merchant` | `string`; 96-bit hex via `NewHistoricalMerchantCapitalID()` |
| Pre-capitalist form | `PreCapitalistForm` | `merchant` | Form of merchant capital before wage-labour dominates |
| Development stage | `DevelopmentStage` | `merchant` | `int` enum: `StagePreCapitalist=1`, `StageTransition=2`, `StageSubordinated=3` |
| Inverse development relation | `InverseDevelopmentRelation` | `merchant` | As industrial cap grows, relative merchant cap shrinks; records ratio |
| Historical trading system | `HistoricalTradingSystem` | `merchant` | Named historical example (Venice, Genoa, Dutch); seed fixture |
| Subordination index | `SubordinationIndex` | `merchant` | `int64`; degree of subjection to industrial capital, in basis points; ordinal and illustrative |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Venice carrying trade | `Stage=StagePreCapitalist`, `ProfitSource="unequal_exchange"`, `WageLabour=false`; profit from buying cheap in undeveloped markets, selling dear in advanced | Ch. 20 |
| Genoa merchant republic | `Stage=StagePreCapitalist`, `ProfitSource="monopoly_trade"`, `WageLabour=false` | Ch. 20 |
| Dutch carrying trade | `Stage=StagePreCapitalist`, `ProfitSource="carrying_monopoly"`, `WageLabour=false` | Ch. 20 |
| Subordination under industrial capital | `Stage=StageSubordinated`, `SubordinationIndex` higher than in any earlier stage | Ch. 20 |

## Invariants

1. `HistoricalMerchantCapital.WageLabour == false` for `Stage == StagePreCapitalist` — pre-capitalist merchant capital does not exploit wage-labour.
2. `InverseDevelopmentRelation.SubordinationIndex` increases monotonically as `DevelopmentStage` advances — compared between stages only; records sharing a stage are not compared.
3. `DevelopmentStage` must be one of the three defined constants; no zero value in persisted records.
4. `SubordinationIndex` ∈ [0, 10000].

## Scope

### New domain files
- `services/finance-service/internal/merchant/historical_merchant.go` — `HistoricalMerchantCapital`, `HistoricalMerchantCapitalID`, `NewHistoricalMerchantCapitalID()`, `PreCapitalistForm`, `DevelopmentStage` consts, `InverseDevelopmentRelation`, `HistoricalTradingSystem`, `SubordinationIndex`

### New store methods
```go
CreateHistoricalMerchantCapital(ctx, *HistoricalMerchantCapital) error
GetHistoricalMerchantCapital(ctx, HistoricalMerchantCapitalID) (*HistoricalMerchantCapital, error)
ListHistoricalMerchantCapitals(ctx) ([]*HistoricalMerchantCapital, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00024_v3_ch20_historical_merchant.sql`
- `services/finance-service/internal/store/migrations/00025_v3_ch20_seed.sql` — seed ID prefix `5eed000000000000002000`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/merchant/historical-forms` | `handleCreateHistoricalMerchantCapital` | Record a historical merchant capital form |
| GET | `/v1/merchant/historical-forms` | `handleListHistoricalMerchantCapitals` | Returns `[]` not `null` |
| GET | `/v1/merchant/historical-forms/{id}` | `handleGetHistoricalMerchantCapital` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch20HistoricalMerchantCapital.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch20", volume: 3, part: 4, circuitNode: ["M", "C", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `HistoricalMerchantCapital`, `HistoricalTradingSystem`, `InverseDevelopmentRelation`
- `web/src/api.ts`: `createHistoricalMerchantCapital`, `listHistoricalMerchantCapitals`, `getHistoricalMerchantCapital`

### docs/architecture.md
- Flip Ch. 20 row from `Pending` to `Done`
- Add `### Ch. 20 — Historical Facts about Merchant's Capital` section
