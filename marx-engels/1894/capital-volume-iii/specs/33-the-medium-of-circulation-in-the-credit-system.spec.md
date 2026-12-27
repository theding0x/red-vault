---
chapter: 33
title: "The Medium of Circulation in the Credit System"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/33-the-medium-of-circulation-in-the-credit-system.md
---

# Ch. 33 — The Medium of Circulation in the Credit System

## Summary

Credit governs the velocity of currency: the same bank-note can serve multiple deposits and loans in a single day, so credit expands the effective money supply without increasing the stock of notes. The clearing house represents the highest economy — balancing mutual claims with minimal actual money. But all these credit instruments depend on commercial credit; when commercial credit collapses in crisis, the demand for actual cash becomes acute and the entire credit edifice contracts simultaneously. A crisis is always also a crisis of the medium of circulation — not because money is scarce absolutely, but because credit (which substituted for money) has ceased to be trusted.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Currency velocity | `CurrencyVelocity` | `credit` | Number of times a note is deposited and re-lent per period; `int64` |
| Currency velocity ID | `CurrencyVelocityID` | `credit` | `string`; 96-bit hex via `NewCurrencyVelocityID()` |
| Clearing house settlement | `ClearingHouseSettlement` | `credit` | Mutual claim netting; `TotalClaims`, `MoneyUsed`, `NetBalance`; all pence |
| Clearing house settlement ID | `ClearingHouseSettlementID` | `credit` | `string`; 96-bit hex via `NewClearingHouseSettlementID()` |
| Credit contraction | `CreditContraction` | `credit` | Sudden reduction of commercial credit; triggers demand for cash |
| Credit contraction ID | `CreditContractionID` | `credit` | `string`; 96-bit hex via `NewCreditContractionID()` |
| Effective money supply | `EffectiveMoneySupply` | `credit` | `ActualNotes × Velocity`; expanded money supply via credit |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| £500 note, 1 day | Same £500 note: A pays B → B deposits with banker → banker discounts for C → C banks it → bank gives to bill-broker; `CurrencyVelocity=5`; `EffectiveMoneySupply=2500` (pence×100) | Ch. 33 |
| London Clearing House 1840s | `TotalClaims=300000000` p×100 (£3m settled daily), `MoneyUsed=20000000` p×100 (£200,000 actual money) — 1/15 ratio | Ch. 33 |
| Scotland: £3m currency, £27m deposits | `ActualCurrency=300000000` p (£3m), `TotalDeposits=2700000000` p (£27m); `CurrencyVelocity=9` | Ch. 33 |

## Invariants

1. `ClearingHouseSettlement.MoneyUsed <= ClearingHouseSettlement.TotalClaims` — clearing reduces actual money needed.
2. `EffectiveMoneySupply.Amount == ActualNotesAmount × CurrencyVelocity`.
3. `CurrencyVelocity.Velocity >= 1` — at minimum, each note circulates once.
4. `CreditContraction.CausesPaymentCrisis == true` when `CreditContraction.Phase == PhaseCrisis`.

## Scope

### New domain files
- `services/finance-service/internal/credit/circulation_credit.go` — `CurrencyVelocity`, `CurrencyVelocityID`, `NewCurrencyVelocityID()`, `ClearingHouseSettlement`, `ClearingHouseSettlementID`, `NewClearingHouseSettlementID()`, `CreditContraction`, `CreditContractionID`, `NewCreditContractionID()`, `EffectiveMoneySupply`

### New store methods
```go
CreateClearingHouseSettlement(ctx, *ClearingHouseSettlement) error
GetClearingHouseSettlement(ctx, ClearingHouseSettlementID) (*ClearingHouseSettlement, error)
ListClearingHouseSettlements(ctx) ([]*ClearingHouseSettlement, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00050_v3_ch33_circulation_credit.sql`
- `services/finance-service/internal/store/migrations/00051_v3_ch33_seed.sql` — seed ID prefix `5eed000000000000003300`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/clearing-house-settlements` | `handleCreateClearingHouseSettlement` | Record a clearing house settlement |
| GET | `/v1/credit/clearing-house-settlements` | `handleListClearingHouseSettlements` | Returns `[]` not `null` |
| GET | `/v1/credit/clearing-house-settlements/{id}` | `handleGetClearingHouseSettlement` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch33MediumOfCirculation.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch33", volume: 3, part: 5, circuitNode: ["M", "C"], status: "pending" }`
- `web/src/types.ts`: mirror `ClearingHouseSettlement`, `CurrencyVelocity`, `EffectiveMoneySupply`
- `web/src/api.ts`: `createClearingHouseSettlement`, `listClearingHouseSettlements`, `getClearingHouseSettlement`

### docs/architecture.md
- Flip Ch. 33 row from `Pending` to `Done`
- Add `### Ch. 33 — Medium of Circulation in the Credit System` section

## Amendment: capital-simulator#630

- The law of circulation: the mass of money, and of notes, follows prices and transactions at given velocity (`RequiredCirculation`); superfluous convertible notes return to the issuer (`Reflux`). Notes do not follow the gold reserve (Kinnear: notes £20,900,000 to £20,815,000, bullion £16,273,000 to £10,246,000, 1846-47).
