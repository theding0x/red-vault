---
chapter: 30
title: "Money-Capital and Real Capital. I"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/30-money-capital-and-real-capital-i.md
---

# Ch. 30 — Money-Capital and Real Capital. I

## Summary

The chapter poses the central question of Part V: does the accumulation of money-capital (loanable capital) correspond to real capital accumulation, and does scarcity of money-capital indicate scarcity of real capital? The answer is: not necessarily. The analysis begins with commercial credit — bills of exchange circulating between producers — as the foundation of the entire credit system. Commercial credit is tied to the reproduction process; its expansion mirrors real capital activity. Crisis reveals the limit: when returns are blocked and confidence fails, commercial credit contracts regardless of money-capital supply. The ultimate cause of all real crises is restricted consumption by the masses against over-extended capitalist production.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Real capital accumulation | `RealCapitalAccumulation` | `credit` | Expansion of productive capital and reproduction on extended scale |
| Real capital accumulation ID | `RealCapitalAccumulationID` | `credit` | `string`; 96-bit hex via `NewRealCapitalAccumulationID()` |
| Commercial credit circuit | `CommercialCreditCircuit` | `credit` | Chain of bills: spinner → weaver → manufacturer → exporter → importer |
| Commercial credit circuit ID | `CommercialCreditCircuitID` | `credit` | `string`; 96-bit hex via `NewCommercialCreditCircuitID()` |
| Accumulation correspondence | `AccumulationCorrespondence` | `credit` | Whether money-capital accumulation reflects real accumulation; boolean + explanation |
| Credit limit | `CreditLimit` | `credit` | Maximum commercial credit determined by reserve capital + return-flow reliability |
| Return flow | `ReturnFlow` | `credit` | C→M realisation enabling bill settlement; `ExpectedDays int64`, `ActualDays int64` |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Cotton → yarn → cloth circuit | Spinner A draws on broker B for cotton; weaver draws on A for yarn; manufacturer draws on weaver for cloth; exporter draws on manufacturer — bills cancel within trade chain without money | Ch. 30 |
| Crisis of 1847 | `Phase=PhaseCrisis`, `CommercialCreditContracts=true`, `CauseIsMoneyScarcity=false`; cause = blocked returns + loss of confidence, not actual money shortage | Ch. 30 |
| Over-production in all countries | Balance of payments unfavourable to all simultaneously during general crisis; gold drain sequential (volley firing) | Ch. 30 |

## Invariants

1. `CommercialCreditCircuit.TotalBillsAmount > 0` — must have at least one bill.
2. `ReturnFlow.ActualDays >= 0`.
3. `AccumulationCorrespondence.MoneyCapitalGrowth` and `AccumulationCorrespondence.RealCapitalGrowth` may diverge (no equality invariant).
4. `CreditLimit.ReserveCapital >= 0`.

## Scope

### New domain files
- `services/finance-service/internal/credit/money_real_capital.go` — `RealCapitalAccumulation`, `RealCapitalAccumulationID`, `NewRealCapitalAccumulationID()`, `CommercialCreditCircuit`, `CommercialCreditCircuitID`, `NewCommercialCreditCircuitID()`, `AccumulationCorrespondence`, `CreditLimit`, `ReturnFlow`

### New store methods
```go
CreateRealCapitalAccumulation(ctx, *RealCapitalAccumulation) error
GetRealCapitalAccumulation(ctx, RealCapitalAccumulationID) (*RealCapitalAccumulation, error)
ListRealCapitalAccumulations(ctx) ([]*RealCapitalAccumulation, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00044_v3_ch30_money_real_capital.sql`
- `services/finance-service/internal/store/migrations/00045_v3_ch30_seed.sql` — seed ID prefix `5eed000000000000003000`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/real-capital-accumulation` | `handleCreateRealCapitalAccumulation` | Record real vs money capital comparison |
| GET | `/v1/credit/real-capital-accumulation` | `handleListRealCapitalAccumulations` | Returns `[]` not `null` |
| GET | `/v1/credit/real-capital-accumulation/{id}` | `handleGetRealCapitalAccumulation` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch30MoneyRealCapital.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch30", volume: 3, part: 5, circuitNode: ["M", "C", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `RealCapitalAccumulation`, `CommercialCreditCircuit`, `AccumulationCorrespondence`
- `web/src/api.ts`: `createRealCapitalAccumulation`, `listRealCapitalAccumulations`, `getRealCapitalAccumulation`

### docs/architecture.md
- Flip Ch. 30 row from `Pending` to `Done`
- Add `### Ch. 30 — Money-Capital and Real Capital I` section

## Amendment: capital-simulator#596

- `CreditLimit` holds both limits of the text: the drawers' own reserve capital (`ReserveCapital`) and the returns (`Returns ReturnFlow`). It is not the Bank of England's reserve.

## Amendment: capital-simulator#630

- `Corresponds` may be true only when money-capital and real-capital growth have the same sign.
