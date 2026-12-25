---
chapter: 19
title: "Money-Dealing Capital"
volume: III
part: IV
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/19-money-dealing-capital.md
---

# Ch. 19 — Money-Dealing Capital

## Summary

Money-dealing capital is a specialised form of commercial capital that handles the purely technical operations of money circulation: receipts, payments, currency exchange, safekeeping, and bookkeeping. Like commercial capital generally, it creates no value but appropriates a share of surplus-value as profit. It takes the circuit M—M′ (money advanced to earn more money via technical money services). Its profit is a deduction from the general mass of surplus-value, and it participates in equalising the general rate of profit across all spheres.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Money-dealing capital | `MoneyDealingCapital` | `merchant` | Capital performing technical money operations |
| Money-dealing capital ID | `MoneyDealingCapitalID` | `merchant` | `string`; 96-bit hex via `NewMoneyDealingCapitalID()` |
| Money operation | `MoneyOperation` | `merchant` | Single technical operation (receipt, payment, exchange, safekeeping, booking) |
| Money operation kind | `MoneyOperationKind` | `merchant` | `int` enum: `KindReceipt=1`, `KindPayment=2`, `KindExchange=3`, `KindSafekeeping=4`, `KindBookkeeping=5` |
| Cash reserve | `CashReserve` | `merchant` | Hoard maintained by money-dealer for liquidity; pence |
| Money-dealing profit | `MoneyDealingProfit` | `merchant` | Deduction from surplus-value; `LabourMinutes int64` equivalent or pence |
| M—M′ circuit | `MoneyCircuit` | `merchant` | `MoneyAdvanced` → technical services → `MoneyReturned`; both pence |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Generic money-dealer | `MoneyAdvanced=500000` p (£5,000), `GeneralRateBP=1500` (15%); annual profit = £750; performs receipts + payments + currency exchange for industrial capitalists | Ch. 19 |
| Cash reserve for circulation | A proportion of circulating capital held as hoard; not productively employed; reduces effective capital in production | Ch. 19 |

## Invariants

1. `MoneyDealingCapital.NewValueCreated == 0` — no value is created by money operations.
2. `MoneyDealingProfit.Value == MoneyAdvanced × GeneralRateBP / 10000` — profit = general rate on capital advanced.
3. `MoneyCircuit.MoneyReturned > MoneyCircuit.MoneyAdvanced` — dealer earns a positive return.
4. `CashReserve.Amount >= 0` — reserve cannot be negative.
5. All `MoneyOperationKind` values must be one of the five defined constants; no zero value in persisted records.

## Scope

### New domain files
- `services/finance-service/internal/merchant/money_dealing.go` — `MoneyDealingCapital`, `MoneyDealingCapitalID`, `NewMoneyDealingCapitalID()`, `MoneyOperation`, `MoneyOperationKind` consts, `CashReserve`, `MoneyDealingProfit`, `MoneyCircuit`

### New store methods
```go
CreateMoneyDealingCapital(ctx, *MoneyDealingCapital) error
GetMoneyDealingCapital(ctx, MoneyDealingCapitalID) (*MoneyDealingCapital, error)
ListMoneyDealingCapitals(ctx) ([]*MoneyDealingCapital, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00022_v3_ch19_money_dealing.sql`
- `services/finance-service/internal/store/migrations/00023_v3_ch19_seed.sql` — seed ID prefix `5eed000000000000001900`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/merchant/money-dealing` | `handleCreateMoneyDealingCapital` | Register a money-dealing capital instance |
| GET | `/v1/merchant/money-dealing` | `handleListMoneyDealingCapitals` | Returns `[]` not `null` |
| GET | `/v1/merchant/money-dealing/{id}` | `handleGetMoneyDealingCapital` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch19MoneyDealingCapital.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch19", volume: 3, part: 4, circuitNode: ["M", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `MoneyDealingCapital`, `MoneyOperation`, `MoneyCircuit`
- `web/src/api.ts`: `createMoneyDealingCapital`, `listMoneyDealingCapitals`, `getMoneyDealingCapital`

### docs/architecture.md
- Flip Ch. 19 row from `Pending` to `Done`
- Add `### Ch. 19 — Money-Dealing Capital` section

## Amendment: capital-simulator#596

- `NewMoneyDealingCircuit(moneyAdvanced, generalRateBP)` derives `MoneyReturned` from the general rate; a dealer's M–M′ cannot state a gain of its own.
