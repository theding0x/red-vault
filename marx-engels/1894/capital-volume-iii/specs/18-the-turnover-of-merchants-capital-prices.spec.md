---
chapter: 18
title: "The Turnover of Merchant's Capital. Prices"
volume: III
part: IV
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/18-the-turnover-of-merchant-s-capital-prices.md
---

# Ch. 18 — The Turnover of Merchant's Capital. Prices

## Summary

The turnover of merchant's capital determines how much it adds to the price of each unit of commodity. The merchant advances a fixed sum, which rotates through the market n times per year; the annual profit is the general rate p′ applied to the total capital. The mark-up per unit of commodity is therefore inversely proportional to the turnover rate: more rapid circulation → smaller per-unit addition. The chapter also treats the difference between price of production (determined in production) and market price (set by competition), and notes that merchant's capital contributes to establishing the general rate while adding nothing to value.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Merchant turnover | `MerchantTurnover` | `merchant` | Annual rotations of merchant's capital; `TurnoverCount int64` |
| Merchant turnover ID | `MerchantTurnoverID` | `merchant` | `string`; 96-bit hex via `NewMerchantTurnoverID()` |
| Markup per unit | `MarkupPerUnit` | `merchant` | Per-commodity-unit price addition; pence |
| Annual merchant profit | `AnnualMerchantProfit` | `merchant` | `MoneyAdvanced × GeneralRateBP / 10000`; pence |
| Turnover effect analysis | `TurnoverEffectAnalysis` | `merchant` | Compares markup across different turnover counts |
| Turnover effect ID | `TurnoverEffectID` | `merchant` | `string`; 96-bit hex via `NewTurnoverEffectID()` |
| Price of production (merchant) | `MerchantPriceOfProduction` | `merchant` | Buying price from industry = k + average profit on productive capital |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Sugar merchant — 1 turnover | `MoneyAdvanced=100000` p (£1000), `GeneralRateBP=1500` (15%), `TurnoverCount=1`, `UnitsBought=240` (lbs), `BuyingPricePerUnit=240` p (20s./cwt → ~1p/lb); annual profit = £150; `MarkupPerUnit=150000p/240 = 625` p per lb (~7.5d.) — stated in text as 3s. per cwt | Ch. 18 |
| Sugar merchant — 5 turnovers | Same capital £1,000 turns 5×; same annual profit £150; but marks up on `5×240=1200` lb; `MarkupPerUnit=625/5=125` p per lb | Ch. 18 |

## Invariants

1. `AnnualMerchantProfit == MoneyAdvanced × GeneralRateBP / 10000` — profit tied to capital advanced, not units sold.
2. `MarkupPerUnit == AnnualMerchantProfit / (TurnoverCount × UnitsPerTurnover)` — per-unit addition inversely proportional to turnover.
3. `TurnoverCount >= 1` — at least one rotation per year.
4. `MarkupPerUnit > 0` — merchant's selling price always exceeds buying price.

## Scope

### New domain files
- `services/finance-service/internal/merchant/merchant_turnover.go` — `MerchantTurnover`, `MerchantTurnoverID`, `NewMerchantTurnoverID()`, `MarkupPerUnit`, `AnnualMerchantProfit`, `TurnoverEffectAnalysis`, `TurnoverEffectID`, `NewTurnoverEffectID()`, `MerchantPriceOfProduction`

### New store methods
```go
CreateMerchantTurnover(ctx, *MerchantTurnover) error
GetMerchantTurnover(ctx, MerchantTurnoverID) (*MerchantTurnover, error)
ListMerchantTurnovers(ctx) ([]*MerchantTurnover, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00020_v3_ch18_merchant_turnover.sql`
- `services/finance-service/internal/store/migrations/00021_v3_ch18_seed.sql` — seed ID prefix `5eed000000000000001800`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/merchant/turnover` | `handleCreateMerchantTurnover` | Compute annual profit and per-unit markup |
| GET | `/v1/merchant/turnover` | `handleListMerchantTurnovers` | Returns `[]` not `null` |
| GET | `/v1/merchant/turnover/{id}` | `handleGetMerchantTurnover` | 404 on missing |
| POST | `/v1/merchant/turnover-effect` | `handleCreateTurnoverEffect` | Compare markups across turnover counts |

### New React
- `web/src/chapters/vol3/Ch18MerchantTurnover.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch18", volume: 3, part: 4, circuitNode: ["M", "C_prime", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `MerchantTurnover`, `TurnoverEffectAnalysis`
- `web/src/api.ts`: `createMerchantTurnover`, `listMerchantTurnovers`, `getMerchantTurnover`, `createTurnoverEffect`

### docs/architecture.md
- Flip Ch. 18 row from `Pending` to `Done`
- Add `### Ch. 18 — Turnover of Merchant's Capital` section

## Amendments: capital-simulator#600

- **The stored general rate (#600):** `POST /v1/merchant/turnover` and `/turnover-effect` accept `general_rate_id`; the record is then the source of `general_rate_bp`, and a different stated rate is refused (422).
