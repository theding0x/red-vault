---
chapter: 35
title: "Precious Metal and Rate of Exchange"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/35-precious-metal-and-rate-of-exchange.md
---

# Ch. 35 — Precious Metal and Rate of Exchange

## Summary

The chapter analyses gold as the foundation of the international monetary system and the rate of exchange as the mechanism of international adjustment. Gold movements signal imbalances in the balance of payments (not the balance of trade). The Bank of England's gold reserve is the pivot of the entire credit system: when it falls, interest rates rise to attract gold back; when it rises, rates fall. The Bank Act of 1844 proved that a crisis can drive note demand beyond the legal maximum (£488,830 above limit in Nov. 1857). Gold functions simultaneously as world money, reserve fund, and adjustment mechanism — and hoarding of notes in crisis is the modern form of primitive bullion-hoarding.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Gold reserve | `GoldReserve` | `credit` | National/bank gold hoard; basis for note issue; pence |
| Gold reserve ID | `GoldReserveID` | `credit` | `string`; 96-bit hex via `NewGoldReserveID()` |
| Rate of exchange | `RateOfExchange` | `credit` | International currency exchange rate; basis points deviation from par |
| Rate of exchange ID | `RateOfExchangeID` | `credit` | `string`; 96-bit hex via `NewRateOfExchangeID()` |
| Balance of payments | `BalanceOfPayments` | `credit` | Current obligations due vs claims; `Favourable bool`; pence deficit/surplus |
| Balance of payments ID | `BalanceOfPaymentsID` | `credit` | `string`; 96-bit hex via `NewBalanceOfPaymentsID()` |
| Gold flow | `GoldFlow` | `credit` | International movement of gold; `Direction` enum `FlowInward=1`, `FlowOutward=2`; `Amount` pence |
| Gold flow ID | `GoldFlowID` | `credit` | `string`; 96-bit hex via `NewGoldFlowID()` |
| World money function | `WorldMoneyFunction` | `credit` | `int` enum: `FunctionWorldMoney=1`, `FunctionReserveFund=2`, `FunctionAdjustment=3` |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Bank of England Nov 1857 | `GoldReserve` in issue dept.; legal max notes £14,475,000; actual in circulation exceeded max by £488,830 daily average (Nov 13-30); `Regime=RegimeSuspended` | Ch. 35 |
| Gold drain to India/China 1850s | `FlowOutward`, `Amount` large; caused by Chinese Civil War blocking English fabrics + silk worm disease in Europe; silver sent instead of commodities | Ch. 35 |
| 1847 crisis — gold abroad | English obligations to continent settled partly by bankruptcy, partly by bullion export; after crisis gold reflowed as England sold assets below par | Ch. 35 |

## Invariants

1. `GoldReserve.Amount >= 0`.
2. `RateOfExchange.DeviationBP` may be positive (favourable) or negative (unfavourable).
3. `GoldFlow.Direction` must be one of the two defined constants.
4. `WorldMoneyFunction` must be one of the three defined constants.
5. `BalanceOfPayments.Favourable == true` iff `BalanceOfPayments.NetBalance > 0`.

## Scope

### New domain files
- `services/finance-service/internal/credit/precious_metal.go` — `GoldReserve`, `GoldReserveID`, `NewGoldReserveID()`, `RateOfExchange`, `RateOfExchangeID`, `NewRateOfExchangeID()`, `BalanceOfPayments`, `BalanceOfPaymentsID`, `NewBalanceOfPaymentsID()`, `GoldFlow`, `GoldFlowID`, `NewGoldFlowID()`, `WorldMoneyFunction` consts

### New store methods
```go
CreateGoldReserve(ctx, *GoldReserve) error
GetGoldReserve(ctx, GoldReserveID) (*GoldReserve, error)
ListGoldReserves(ctx) ([]*GoldReserve, error)
CreateRateOfExchange(ctx, *RateOfExchange) error
GetRateOfExchange(ctx, RateOfExchangeID) (*RateOfExchange, error)
ListRatesOfExchange(ctx) ([]*RateOfExchange, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00054_v3_ch35_precious_metal.sql`
- `services/finance-service/internal/store/migrations/00055_v3_ch35_seed.sql` — seed ID prefix `5eed000000000000003500`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/gold-reserves` | `handleCreateGoldReserve` | Record gold reserve level |
| GET | `/v1/credit/gold-reserves` | `handleListGoldReserves` | Returns `[]` not `null` |
| GET | `/v1/credit/gold-reserves/{id}` | `handleGetGoldReserve` | 404 on missing |
| POST | `/v1/credit/rates-of-exchange` | `handleCreateRateOfExchange` | Record international exchange rate |
| GET | `/v1/credit/rates-of-exchange` | `handleListRatesOfExchange` | Returns `[]` not `null` |
| GET | `/v1/credit/rates-of-exchange/{id}` | `handleGetRateOfExchange` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch35PreciousMetal.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch35", volume: 3, part: 5, circuitNode: ["M"], status: "pending" }`
- `web/src/types.ts`: mirror `GoldReserve`, `RateOfExchange`, `BalanceOfPayments`, `GoldFlow`
- `web/src/api.ts`: `createGoldReserve`, `listGoldReserves`, `getGoldReserve`, `createRateOfExchange`, `listRatesOfExchange`, `getRateOfExchange`

### docs/architecture.md
- Flip Ch. 35 row from `Pending` to `Done`
- Add `### Ch. 35 — Precious Metal and Rate of Exchange` section
