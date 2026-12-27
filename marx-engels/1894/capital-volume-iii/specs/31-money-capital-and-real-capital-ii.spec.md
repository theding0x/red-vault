---
chapter: 31
title: "Money-Capital and Real Capital. II (Continuation)"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/31-money-capital-and-real-capital-ii.md
---

# Ch. 31 — Money-Capital and Real Capital. II (Continuation)

## Summary

Two distinct sources of loanable money-capital are identified: (1) the simple transformation of money into loan capital — including idle industrial capital after a crisis and economies from the banking system — which, after a crisis, is inversely related to actual accumulation (while banking technique makes loan capital grow independently of it, and the surplus of the improvement accompanies it without causing it); and (2) the transformation of capital or revenue into money that then becomes loan capital, which accompanies actual accumulation. The chapter shows how bill-brokers (Lombard Street) act as redistribution nodes, channelling surplus rural deposits to manufacturing districts through rediscounting. The mass of loanable capital differs from the quantity of monetary circulation: the same £20 can represent £100 of loan capital if lent five times.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Floating capital | `FloatingCapital` | `credit` | Short-term loan capital; reserve fluctuations; bank reserves; pence |
| Floating capital ID | `FloatingCapitalID` | `credit` | `string`; 96-bit hex via `NewFloatingCapitalID()` |
| Bill-broker | `BillBroker` | `credit` | Intermediary between regional banks and London money market; rediscounts bills |
| Bill-broker ID | `BillBrokerID` | `credit` | `string`; 96-bit hex via `NewBillBrokerID()` |
| Rediscount | `Rediscount` | `credit` | Bill-broker discounts already-discounted bill; creates chain of loan capital |
| Loan capital velocity | `LoanCapitalVelocity` | `credit` | Same money lent n times = n × MoneyAmount of loan capital; `TimesLent int64` |
| Loan capital velocity ID | `LoanCapitalVelocityID` | `credit` | `string`; 96-bit hex via `NewLoanCapitalVelocityID()` |
| Circulation reserve saving | `CirculationReserveSaving` | `credit` | Banking system reduces required reserve; pence saved; forms loanable capital |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Ipswich farmers | Farmer deposits quadrupled 1847–1857; flowed to Lombard Street; rediscounted by bill-brokers against dock warrants and bills of lading | Ch. 31 |
| £20 lent 5 times | `MoneyAmount=2000` p (£20), `TimesLent=5`; `LoanCapitalCreated=10000` p (£100) | Ch. 31 |
| Bank of England reserve Nov 1857 | `MetalReserve=58075` p×10 (£580,751); `TotalDeposits=2250000` p×10 (£22,500,000); reserve < 3% of deposits — illustrates fictitious nature | Ch. 31 |

## Invariants

1. `LoanCapitalVelocity.LoanCapitalCreated == MoneyAmount × TimesLent`.
2. `LoanCapitalVelocity.TimesLent >= 1`.
3. `FloatingCapital.Amount >= 0`.
4. `CirculationReserveSaving.Amount >= 0`.

## Scope

### New domain files
- `services/finance-service/internal/credit/floating_capital.go` — `FloatingCapital`, `FloatingCapitalID`, `NewFloatingCapitalID()`, `BillBroker`, `BillBrokerID`, `NewBillBrokerID()`, `Rediscount`, `LoanCapitalVelocity`, `LoanCapitalVelocityID`, `NewLoanCapitalVelocityID()`, `CirculationReserveSaving`

### New store methods
```go
CreateFloatingCapital(ctx, *FloatingCapital) error
GetFloatingCapital(ctx, FloatingCapitalID) (*FloatingCapital, error)
ListFloatingCapitals(ctx) ([]*FloatingCapital, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00046_v3_ch31_floating_capital.sql`
- `services/finance-service/internal/store/migrations/00047_v3_ch31_seed.sql` — seed ID prefix `5eed000000000000003100`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/floating-capital` | `handleCreateFloatingCapital` | Record a floating capital observation |
| GET | `/v1/credit/floating-capital` | `handleListFloatingCapitals` | Returns `[]` not `null` |
| GET | `/v1/credit/floating-capital/{id}` | `handleGetFloatingCapital` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch31MoneyRealCapitalII.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch31", volume: 3, part: 5, circuitNode: ["M", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `FloatingCapital`, `LoanCapitalVelocity`
- `web/src/api.ts`: `createFloatingCapital`, `listFloatingCapitals`, `getFloatingCapital`

### docs/architecture.md
- Flip Ch. 31 row from `Pending` to `Done`
- Add `### Ch. 31 — Money-Capital and Real Capital II` section

## Amendment: capital-simulator#630

- `FloatingCapitalSource`: 1 idle industrial capital after a crisis (inverse); 2 conversion of capital/revenue (accompanies); 3 banking technique (independent); 4 surplus in the improvement (accompanies, not its cause).
- The 12 November 1857 deposits are source 3.
