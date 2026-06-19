---
chapter: 26
title: "Accumulation of Money-Capital. Its Influence on the Interest Rate"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/26-accumulation-of-money-capital-its-influence-on-the-interest-rate.md
---

# Ch. 26 — Accumulation of Money-Capital. Its Influence on the Interest Rate

## Summary

Accumulation of loanable money-capital does not straightforwardly indicate real accumulation of productive capital. After crises, idle industrial capital pools as loanable capital — interest rates fall but this signals contraction, not growth. The chapter traces how the industrial cycle governs the interest rate: post-crisis stagnation → low interest from idle loanable capital; revival → low interest coincides with genuine expansion (the only healthy phase); over-production → rate rises; crisis peak → rate at maximum with acute scarcity of means of payment. Real accumulation and accumulation of loanable money-capital move in opposite directions through most of the cycle.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Money-capital accumulation | `MoneyCapitalAccumulation` | `credit` | Buildup of loanable capital; may or may not reflect real accumulation |
| Money-capital accumulation ID | `MoneyCapitalAccumulationID` | `credit` | `string`; 96-bit hex via `NewMoneyCapitalAccumulationID()` |
| Loanable capital supply | `LoanableCapitalSupply` | `credit` | Aggregate available for lending at a given phase; pence |
| Interest-cycle observation | `InterestCycleObservation` | `credit` | Records interest rate at a specific cycle phase |
| Interest-cycle observation ID | `InterestCycleObservationID` | `credit` | `string`; 96-bit hex via `NewInterestCycleObservationID()` |
| Idle industrial capital | `IdleIndustrialCapital` | `credit` | Productive capital blocked in reproduction; temporarily flows to money market |
| Real vs money accumulation gap | `AccumulationGap` | `credit` | Divergence between money-capital accumulation and real capital accumulation; basis points |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Post-1847 crisis | `Phase=PhaseStagnation`, `InterestRateBP=100` (≈1%), `LoanableCapitalAbundant=true`, `RealCapitalExpanding=false` — abundance of idle money, not real growth | Ch. 26 |
| Revival phase | `Phase=PhaseRevival`, `InterestRateBP=300` (moderate), `LoanableCapitalAbundant=true`, `RealCapitalExpanding=true` — only period where both coincide | Ch. 26 |
| Crisis peak 1847 | `Phase=PhaseCrisis`, `InterestRateBP=1000` (10%+), `LoanableCapitalAbundant=false`, `RealCapitalExpanding=false` | Ch. 26 |

## Invariants

1. `InterestCycleObservation.Phase` must be one of the `IndustrialCyclePhase` constants (defined in Ch. 22).
2. `InterestCycleObservation.InterestRateBP >= 0`.
3. `AccumulationGap.GapBP` may be positive or negative — money-capital may exceed or lag real accumulation.
4. `IdleIndustrialCapital.Amount >= 0`.

## Scope

### New domain files
- `services/finance-service/internal/credit/money_capital_accumulation.go` — `MoneyCapitalAccumulation`, `MoneyCapitalAccumulationID`, `NewMoneyCapitalAccumulationID()`, `LoanableCapitalSupply`, `InterestCycleObservation`, `InterestCycleObservationID`, `NewInterestCycleObservationID()`, `IdleIndustrialCapital`, `AccumulationGap`

### New store methods
```go
CreateMoneyCapitalAccumulation(ctx, *MoneyCapitalAccumulation) error
GetMoneyCapitalAccumulation(ctx, MoneyCapitalAccumulationID) (*MoneyCapitalAccumulation, error)
ListMoneyCapitalAccumulations(ctx) ([]*MoneyCapitalAccumulation, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00036_v3_ch26_money_capital_accumulation.sql`
- `services/finance-service/internal/store/migrations/00037_v3_ch26_seed.sql` — seed ID prefix `5eed000000000000002600`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/money-capital-accumulation` | `handleCreateMoneyCapitalAccumulation` | Record accumulation observation |
| GET | `/v1/credit/money-capital-accumulation` | `handleListMoneyCapitalAccumulations` | Returns `[]` not `null` |
| GET | `/v1/credit/money-capital-accumulation/{id}` | `handleGetMoneyCapitalAccumulation` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch26MoneyCapitalAccumulation.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch26", volume: 3, part: 5, circuitNode: ["M", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `MoneyCapitalAccumulation`, `InterestCycleObservation`, `AccumulationGap`
- `web/src/api.ts`: `createMoneyCapitalAccumulation`, `listMoneyCapitalAccumulations`, `getMoneyCapitalAccumulation`

### docs/architecture.md
- Flip Ch. 26 row from `Pending` to `Done`
- Add `### Ch. 26 — Accumulation of Money-Capital` section
