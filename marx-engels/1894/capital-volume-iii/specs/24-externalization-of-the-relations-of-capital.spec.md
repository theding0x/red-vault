---
chapter: 24
title: "Externalization of the Relations of Capital in the Form of Interest-Bearing Capital"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/24-externalization-of-the-relations-of-capital-in-the-form-of-interest-bearing-capital.md
---

# Ch. 24 — Externalization of the Relations of Capital in the Form of Interest-Bearing Capital

## Summary

Interest-bearing capital is the most fetishised, most "externalised" form of capital. In M—M' the process of production and circulation disappears entirely; capital appears as a self-valorising thing — money breeding money. This is the purest fetish form: value appears to grow automatically, as a property of the thing (money) rather than as a result of exploiting labour. The chapter critiques compound interest fantasies (Dr. Price, Pitt's sinking fund) that mistake the mathematical formula `s = c(1+i)^n` for an economic law, and explains how the identity of surplus-value and surplus-labour sets qualitative limits on accumulation that compound-interest logic ignores.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Capital fetish | `CapitalFetish` | `credit` | M—M' as purely automatic self-expansion; no visible production process |
| Capital fetish ID | `CapitalFetishID` | `credit` | `string`; 96-bit hex via `NewCapitalFetishID()` |
| Compound interest schedule | `CompoundInterestSchedule` | `credit` | `Principal`, `RateBP`, `PeriodYears`, `FinalValue`; all `int64` |
| Compound interest ID | `CompoundInterestID` | `credit` | `string`; 96-bit hex via `NewCompoundInterestID()` |
| Fetish form | `FetishForm` | `credit` | `int` enum: `FormSimpleInterest=1`, `FormCompoundInterest=2`, `FormMM=3` |
| Price's fantasy | `PricesFantasy` | `credit` | Compound interest computed over centuries; used as seed to illustrate mystification |
| Accumulation limit | `AccumulationLimit` | `credit` | Qualitative limit: total working day caps surplus-labour regardless of interest formula |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Dr. Price — 1 penny at 5% compound | `Principal=1` (pence), `RateBP=500`, `PeriodYears=1776`; result exceeds value of 150 million earths in gold — illustrates absurdity | Ch. 24 |
| Pitt's sinking fund | £250,000 accumulated at compound interest to reach £4,000,000; formula `s = c(1+i)^n` treated as actual economic law | Ch. 24 |
| Capital as cellar wine | £1,000 → £1,100 after period: "just as wine stored in a cellar improves its use-value" — Marx's critique of the fetish | Ch. 24 |

## Invariants

1. `CompoundInterestSchedule.FinalValue == Principal × (1 + RateBP/10000)^PeriodYears` (integer approximation using fixed-point arithmetic).
2. `CompoundInterestSchedule.RateBP > 0` and `PeriodYears > 0`.
3. `AccumulationLimit.WorkdayMinutes >= 0` — real accumulation constrained by living labour.
4. `CapitalFetish.NewValueCreated == 0` — fetish form obscures but does not eliminate the zero-value-creation character of money as such.

## Scope

### New domain files
- `services/finance-service/internal/credit/fetish_capital.go` — `CapitalFetish`, `CapitalFetishID`, `NewCapitalFetishID()`, `CompoundInterestSchedule`, `CompoundInterestID`, `NewCompoundInterestID()`, `FetishForm` consts, `PricesFantasy`, `AccumulationLimit`

### New store methods
```go
CreateCompoundInterestSchedule(ctx, *CompoundInterestSchedule) error
GetCompoundInterestSchedule(ctx, CompoundInterestID) (*CompoundInterestSchedule, error)
ListCompoundInterestSchedules(ctx) ([]*CompoundInterestSchedule, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00032_v3_ch24_fetish_capital.sql`
- `services/finance-service/internal/store/migrations/00033_v3_ch24_seed.sql` — seed ID prefix `5eed000000000000002400`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/compound-interest` | `handleCreateCompoundInterestSchedule` | Compute compound interest schedule |
| GET | `/v1/credit/compound-interest` | `handleListCompoundInterestSchedules` | Returns `[]` not `null` |
| GET | `/v1/credit/compound-interest/{id}` | `handleGetCompoundInterestSchedule` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch24FetishCapital.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch24", volume: 3, part: 5, circuitNode: ["M", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `CompoundInterestSchedule`, `CapitalFetish`
- `web/src/api.ts`: `createCompoundInterestSchedule`, `listCompoundInterestSchedules`, `getCompoundInterestSchedule`

### docs/architecture.md
- Flip Ch. 24 row from `Pending` to `Done`
- Add `### Ch. 24 — Externalization / Fetish Capital` section

## Amendment: capital-simulator#596

- `FormSimpleInterest` charges the principal only; the other forms compound.
- `AccumulationLimit` = (`WorkdayMinutes` − `NecessaryMinutes`) × `Labourers` × `WorkingDays`: the surplus-labour of all the simultaneously exploitable working days bounds the period's claim.
- Money columns are decimal pence: Pitt's £250,000 is 25,000,000.
