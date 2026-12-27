---
chapter: 28
title: "Medium of Circulation and Capital. Views of Tooke and Fullarton"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/28-medium-of-circulation-and-capital-views-of-tooke-and-fullarton.md
---

# Ch. 28 — Medium of Circulation and Capital. Views of Tooke and Fullarton

## Summary

Tooke and Fullarton confuse three distinct categories — money as medium of circulation (coin), money as money-capital (transfer of productive capital), and interest-bearing capital (moneyed capital). The chapter disentangles these by showing that the same money functions differently depending on whether it circulates as revenue expenditure (coin function, serving consumers and retail merchants) or as the transfer of capital (capital function, moving between capitalists). This distinction is obscured in the credit system but is fundamental to understanding how the amount of currency in circulation relates to the general state of business.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Currency function | `CurrencyFunction` | `credit` | `int` enum: `FunctionCoin=1` (revenue expenditure), `FunctionCapitalTransfer=2` (productive capital movement) |
| Currency observation | `CurrencyObservation` | `credit` | Records amount of currency fulfilling each function at a given time |
| Currency observation ID | `CurrencyObservationID` | `credit` | `string`; 96-bit hex via `NewCurrencyObservationID()` |
| Tooke-Fullarton distinction | `TookeFullartonAnalysis` | `credit` | Documents the three categories they conflate vs. the correct distinction |
| Reserve fund | `ReserveFund` | `credit` | Cash reserve held against demand; pence; minimum necessary for circulation |
| Revenue expenditure circuit | `RevenueExpenditureCircuit` | `credit` | Money circulating as coin between consumers and retail merchants |
| Capital transfer circuit | `CapitalTransferCircuit` | `credit` | Money circulating to move productive capital between capitalists |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Bank of issue | `CurrencyOutstanding=2000000000` p (£20m notes in circulation), `ReserveFund=800000000` p (£8m banking-department reserve out of £28m issuable); any coin/capital split is illustrative | Ch. 29 |
| Scottish circulation | "with £100, to effect the same quantity of monetary transactions, which in England it requires £420 to accomplish" (technical side only; not a Ch. 28 currency split) | Ch. 27 fn. 1 |

## Invariants

1. `CurrencyObservation.CoinFunctionAmount + CurrencyObservation.CapitalTransferAmount <= CurrencyObservation.TotalCurrencyOutstanding`.
2. `ReserveFund.Amount >= 0`.
3. `CurrencyFunction` must be one of the two defined constants.
4. `CurrencyObservation.TotalCurrencyOutstanding > 0`.

## Scope

### New domain files
- `services/finance-service/internal/credit/medium_of_circulation.go` — `CurrencyFunction` consts, `CurrencyObservation`, `CurrencyObservationID`, `NewCurrencyObservationID()`, `TookeFullartonAnalysis`, `ReserveFund`, `RevenueExpenditureCircuit`, `CapitalTransferCircuit`

### New store methods
```go
CreateCurrencyObservation(ctx, *CurrencyObservation) error
GetCurrencyObservation(ctx, CurrencyObservationID) (*CurrencyObservation, error)
ListCurrencyObservations(ctx) ([]*CurrencyObservation, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00040_v3_ch28_medium_of_circulation.sql`
- `services/finance-service/internal/store/migrations/00041_v3_ch28_seed.sql` — seed ID prefix `5eed000000000000002800`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/currency-observations` | `handleCreateCurrencyObservation` | Record currency function split |
| GET | `/v1/credit/currency-observations` | `handleListCurrencyObservations` | Returns `[]` not `null` |
| GET | `/v1/credit/currency-observations/{id}` | `handleGetCurrencyObservation` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch28MediumOfCirculation.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch28", volume: 3, part: 5, circuitNode: ["M", "C"], status: "pending" }`
- `web/src/types.ts`: mirror `CurrencyObservation`, `ReserveFund`
- `web/src/api.ts`: `createCurrencyObservation`, `listCurrencyObservations`, `getCurrencyObservation`

### docs/architecture.md
- Flip Ch. 28 row from `Pending` to `Done`
- Add `### Ch. 28 — Medium of Circulation and Capital` section

## Amendment: capital-simulator#596

- No invented thresholds: `ClassifyCurrency` compares the two amounts.
- `PredominantCurrencyDemand(phase)`: consumer demand predominates in prosperity, capitalist demand in depression (crisis and inactivity); other phases are not ruled on.

## Amendment: capital-simulator#630

- The £20m / £8m pair is the Ch. 29 example. The 1847 £8m was held in the issue department.
- "£100 Scottish = £420 English" is quoted by Marx in Ch. 27, not in Ch. 28.
