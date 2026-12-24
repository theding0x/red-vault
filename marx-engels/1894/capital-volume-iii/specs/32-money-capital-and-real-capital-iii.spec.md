---
chapter: 32
title: "Money-Capital and Real Capital. III (Conclusion)"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/32-money-capital-and-real-capital-iii.md
---

# Ch. 32 — Money-Capital and Real Capital. III (Conclusion)

## Summary

The conclusion of the trilogy shows that accumulated loanable money-capital always overstates real accumulation: revenue intended for consumption passes temporarily through a money form, appearing as loanable capital even though it represents no new productive capital. Capital released by falling input prices, merchants' idle money, and the growing rentier class all swell loan capital independently of real expansion. The chapter refutes the notion that money-capital saved represents abstinence or productive thrift — in fact, money-capitalists exploit other people's savings. In times of crisis, demand for loan capital is demand for means of payment (convertibility), not for productive capital; the distinction collapses banking theory that confuses the two.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Revenue loan-capital conversion | `RevenueLoanCapitalConversion` | `credit` | Revenue temporarily in money form appears as loan capital; `RevenueAmount` pence |
| Revenue loan-capital conversion ID | `RevenueLoanCapitalConversionID` | `credit` | `string`; 96-bit hex via `NewRevenueLoanCapitalConversionID()` |
| Capital release | `CapitalRelease` | `credit` | Capital freed by input price fall; flows to loan market; pence |
| Capital release ID | `CapitalReleaseID` | `credit` | `string`; 96-bit hex via `NewCapitalReleaseID()` |
| Means of payment demand | `MeansOfPaymentDemand` | `credit` | Crisis demand for convertible money; ≠ demand for productive capital |
| Means of payment demand ID | `MeansOfPaymentDemandID` | `credit` | `string`; 96-bit hex via `NewMeansOfPaymentDemandID()` |
| Rentier | `Rentier` | `credit` | Capitalist living off interest; withdraws from productive investment; growing class |
| Loan capital overstatement | `LoanCapitalOverstatement` | `credit` | Gap between apparent and real accumulation; `OverstatementPct int64` (basis points) |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Revenue as loan capital | Spinner realises yarn proceeds as money; portion set aside as revenue; deposited in bank → becomes loan capital for period; no new productive capital | Ch. 32 |
| Capital release from price fall | Raw material prices fall; capital freed; temporarily lent out; represents real accumulation only when reinvested | Ch. 32 |
| Crisis 1857 demand for payment | `Phase=PhaseCrisis`; demand for loan capital = demand for convertibility into gold, not expansion of productive capacity | Ch. 32 |

## Invariants

1. `RevenueLoanCapitalConversion.RevenueAmount > 0`.
2. `CapitalRelease.ReleasedAmount >= 0`.
3. `MeansOfPaymentDemand.IsProductiveCapitalDemand == false` — in crisis, demand is for means of payment only.
4. `LoanCapitalOverstatement.OverstatementPct >= 0` — loan capital never understates real accumulation in the long run.

## Scope

### New domain files
- `services/finance-service/internal/credit/real_capital_conclusion.go` — `RevenueLoanCapitalConversion`, `RevenueLoanCapitalConversionID`, `NewRevenueLoanCapitalConversionID()`, `CapitalRelease`, `CapitalReleaseID`, `NewCapitalReleaseID()`, `MeansOfPaymentDemand`, `MeansOfPaymentDemandID`, `NewMeansOfPaymentDemandID()`, `Rentier`, `LoanCapitalOverstatement`

### New store methods
```go
CreateCapitalRelease(ctx, *CapitalRelease) error
GetCapitalRelease(ctx, CapitalReleaseID) (*CapitalRelease, error)
ListCapitalReleases(ctx) ([]*CapitalRelease, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00048_v3_ch32_real_capital_conclusion.sql`
- `services/finance-service/internal/store/migrations/00049_v3_ch32_seed.sql` — seed ID prefix `5eed000000000000003200`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/capital-release` | `handleCreateCapitalRelease` | Record a capital release event |
| GET | `/v1/credit/capital-release` | `handleListCapitalReleases` | Returns `[]` not `null` |
| GET | `/v1/credit/capital-release/{id}` | `handleGetCapitalRelease` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch32MoneyRealCapitalIII.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch32", volume: 3, part: 5, circuitNode: ["M", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `CapitalRelease`, `MeansOfPaymentDemand`, `LoanCapitalOverstatement`
- `web/src/api.ts`: `createCapitalRelease`, `listCapitalReleases`, `getCapitalRelease`

### docs/architecture.md
- Flip Ch. 32 row from `Pending` to `Done`
- Add `### Ch. 32 — Money-Capital and Real Capital III` section

## Amendment: capital-simulator#596

- `CauseRevenuePassthrough` never reads as real accumulation, whether or not `Reinvested` is set: revenue awaiting consumption "does not by any means become capital". This supersedes any "Reinvested reading" for that cause.
