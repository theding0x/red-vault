---
chapter: 16
title: "Commercial Capital"
volume: III
part: IV
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/16-commercial-capital.md
---

# Ch. 16 — Commercial Capital

## Summary

Commercial (merchant's) capital is a functionally independent form of capital that mediates the conversion of commodity-capital into money (C′→M′) for industrial capital. It takes the circuit M—C—M′, buying commodities to sell them dearer, but creates no new value — it appropriates a share of the surplus-value already produced in the sphere of production. The chapter establishes the concept and distinguishes it from industrial capital and usurer's capital.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Commercial (merchant's) capital | `CommercialCapital` | `merchant` | Money advanced to buy commodities for resale |
| Commercial capital ID | `CommercialCapitalID` | `merchant` | `string`; 96-bit hex via `NewCommercialCapitalID()` |
| Merchant circuit | `MerchantCircuit` | `merchant` | M—C—M′ circuit; distinguishes from industrial P…C′ |
| Commodity-capital form | `CommodityCapitalForm` | `merchant` | Industrial commodity-capital before merchant takes it |
| Commercial capital function | `CommercialCapitalFunction` | `merchant` | `int`; enum: realisation, storage, transport, distribution |
| Linen merchant example | `LinenMerchantExample` | `merchant` | £3,000 advanced; 30,000 yards bought; seed fixture |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Linen merchant | `MoneyAdvanced=300000` (pence), `YardsBought=30000`, `PricePerYard=2` (pence/yard), sells dearer | Ch. 16, §1 |
| Industrial→commercial handoff | Industrial capital produces C′ worth £600 (400c+100v+100s); merchant buys C′ and realises M′ | Ch. 16, §2 |

## Invariants

1. `CommercialCapital.MoneyAdvanced > 0` — merchant must advance positive money capital.
2. Commercial capital creates no new value: `SurplusValueProduced == 0` for any `CommercialCapital`.
3. `MerchantCircuit.MoneyReturned > MerchantCircuit.MoneyAdvanced` — profit realised via price difference, not production.
4. `CommodityCapitalForm.SourceCapital == "industrial"` — commercial capital only handles already-produced commodity-capital.

## Scope

### New domain package
`services/finance-service/internal/merchant/` (new for Part IV)

### New domain files
- `services/finance-service/internal/merchant/commercial_capital.go` — `CommercialCapital`, `CommercialCapitalID`, `NewCommercialCapitalID()`, `MerchantCircuit`, `CommodityCapitalForm`, `CommercialCapitalFunction` consts, `LinenMerchantExample`

### New store methods
```go
CreateCommercialCapital(ctx, *CommercialCapital) error
GetCommercialCapital(ctx, CommercialCapitalID) (*CommercialCapital, error)
ListCommercialCapitals(ctx) ([]*CommercialCapital, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00016_v3_ch16_commercial_capital.sql`
- `services/finance-service/internal/store/migrations/00017_v3_ch16_seed.sql` — seed ID prefix `5eed000000000000001600`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/merchant/commercial-capital` | `handleCreateCommercialCapital` | Create a merchant capital instance |
| GET | `/v1/merchant/commercial-capital` | `handleListCommercialCapitals` | List all; returns `[]` not `null` |
| GET | `/v1/merchant/commercial-capital/{id}` | `handleGetCommercialCapital` | 404 on missing |

### New api-gateway proxy rules
- `/v1/merchant/` → `finance-service:8085` *(add once for all of Part IV)*

### New React
- `web/src/chapters/vol3/Ch16CommercialCapital.tsx`
- `web/src/chapters/vol3/Ch16CommercialCapital.css`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch16", volume: 3, part: 4, circuitNode: ["C_prime", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `CommercialCapital`, `MerchantCircuit`
- `web/src/api.ts`: `createCommercialCapital`, `listCommercialCapitals`, `getCommercialCapital`

### docs/architecture.md
- Flip Ch. 16 row from `Pending` to `Done`
- Add `### Ch. 16 — Commercial Capital` section

## Amendments: capital-simulator#600

- **The pure form only (#600, supersedes the four-function enum above):** *"We obtain its pure form after stripping it of all these incidental functions."* `NewCommercialCapital` accepts `FunctionRealisation` alone and returns `ErrIncidentalFunction` (422) for storage, transport and distribution, which Vol. II Ch. 6 models in market-service. The other values remain so that older records can be read.
