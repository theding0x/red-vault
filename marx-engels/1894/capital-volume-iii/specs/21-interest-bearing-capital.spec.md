---
chapter: 21
title: "Interest-Bearing Capital"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/21-interest-bearing-capital.md
---

# Ch. 21 — Interest-Bearing Capital

## Summary

Interest-bearing capital is money loaned out to return as M + ΔM (interest), enabling the owner to appropriate a portion of surplus-value without personally engaging in production or commerce. The money-lender sells the "use-value" of capital — its capacity to produce profit — for a definite period. This creates a specific class of money-capitalists standing alongside the functioning (industrial/commercial) capitalist. Interest is a portion of the average profit paid by the borrower to the lender. The chapter establishes the fundamental M—M' circuit and the concept of loanable capital as a commodity sui generis.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Interest-bearing capital | `InterestBearingCapital` | `credit` | Money lent to earn interest; M—M' circuit |
| Interest-bearing capital ID | `InterestBearingCapitalID` | `credit` | `string`; 96-bit hex via `NewInterestBearingCapitalID()` |
| Loanable capital | `LoanableCapital` | `credit` | Money advanced as a loan; becomes capital in borrower's hands |
| Interest | `Interest` | `credit` | Portion of surplus-value paid to money-lender; `LabourMinutes int64` or pence |
| Loan term | `LoanTerm` | `credit` | Duration of loan in days; `int64` |
| M—M' circuit | `MoneyCapitalCircuit` | `credit` | `MoneyAdvanced`, `InterestEarned`, `MoneyReturned`; all pence |
| Money-capitalist | `MoneyCapitalist` | `credit` | Lender who supplies loanable capital; passive owner |
| Functioning capitalist | `FunctioningCapitalist` | `credit` | Borrower who employs capital productively |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| £1,000 at 5% for one year | `MoneyAdvanced=100000` p, `InterestRateBP=500` (5%), `LoanTermDays=365`, `InterestEarned=5000` p, `MoneyReturned=105000` p | Ch. 21 |
| Capital as commodity | Money of £1,000 has "use-value" as capital = its capacity to generate average profit; this use-value is sold for interest | Ch. 21 |

## Invariants

1. `MoneyCapitalCircuit.InterestEarned == MoneyAdvanced × InterestRateBP / 10000` (per period).
2. `MoneyCapitalCircuit.MoneyReturned == MoneyAdvanced + InterestEarned`.
3. `Interest.Value < AverageProfitOnCapital.Value` — interest is always a portion of profit, not the whole.
4. `LoanTerm.Days > 0` — loan must have positive duration.
5. `InterestBearingCapital.NewValueCreated == 0` — interest-bearing capital as such creates no new value.

## Scope

### New domain package
`services/finance-service/internal/credit/` (new for Part V)

### New domain files
- `services/finance-service/internal/credit/interest_bearing_capital.go` — `InterestBearingCapital`, `InterestBearingCapitalID`, `NewInterestBearingCapitalID()`, `LoanableCapital`, `Interest`, `LoanTerm`, `MoneyCapitalCircuit`, `MoneyCapitalist`, `FunctioningCapitalist`

### New store methods
```go
CreateInterestBearingCapital(ctx, *InterestBearingCapital) error
GetInterestBearingCapital(ctx, InterestBearingCapitalID) (*InterestBearingCapital, error)
ListInterestBearingCapitals(ctx) ([]*InterestBearingCapital, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00026_v3_ch21_interest_bearing_capital.sql`
- `services/finance-service/internal/store/migrations/00027_v3_ch21_seed.sql` — seed ID prefix `5eed000000000000002100`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/interest-bearing-capital` | `handleCreateInterestBearingCapital` | Create a loan instance |
| GET | `/v1/credit/interest-bearing-capital` | `handleListInterestBearingCapitals` | Returns `[]` not `null` |
| GET | `/v1/credit/interest-bearing-capital/{id}` | `handleGetInterestBearingCapital` | 404 on missing |

### New api-gateway proxy rules
- `/v1/credit/` → `finance-service:8085` *(add once for all of Part V)*

### New React
- `web/src/chapters/vol3/Ch21InterestBearingCapital.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch21", volume: 3, part: 5, circuitNode: ["M", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `InterestBearingCapital`, `MoneyCapitalCircuit`
- `web/src/api.ts`: `createInterestBearingCapital`, `listInterestBearingCapitals`, `getInterestBearingCapital`

### docs/architecture.md
- Flip Ch. 21 row from `Pending` to `Done`
- Add `### Ch. 21 — Interest-Bearing Capital` section
