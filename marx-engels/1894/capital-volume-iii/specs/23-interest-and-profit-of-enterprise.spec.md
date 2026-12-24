---
chapter: 23
title: "Interest and Profit of Enterprise"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/23-interest-and-profit-of-enterprise.md
---

# Ch. 23 — Interest and Profit of Enterprise

## Summary

The total profit of capital (= average profit) is divided into two qualitatively distinct categories: interest (paid to the money-capitalist as owner) and profit of enterprise (retained by the functioning capitalist as active user). This division appears as if interest is the natural fruit of capital-ownership and profit of enterprise is the reward of management — an ideological inversion that conceals the surplus-value relation. The chapter analyses how this qualitative split arises from the quantitative division of surplus-value, and how it mystifies the capital relation: the functioning capitalist now appears to work, while the money-capitalist merely owns. Wages of superintendence are distinguished from profit of enterprise.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Profit of enterprise | `ProfitOfEnterprise` | `credit` | Total profit minus interest; retained by functioning capitalist; basis points |
| Profit of enterprise ID | `ProfitOfEnterpriseID` | `credit` | `string`; 96-bit hex via `NewProfitOfEnterpriseID()` |
| Profit division | `ProfitDivision` | `credit` | Splits total profit into interest + profit of enterprise |
| Profit division ID | `ProfitDivisionID` | `credit` | `string`; 96-bit hex via `NewProfitDivisionID()` |
| Wages of superintendence | `WagesOfSuperintendence` | `credit` | Labour component of the functioning capitalist's income; `LabourMinutes int64` |
| Capital ownership form | `CapitalOwnershipForm` | `credit` | `int` enum: `FormOwnerOperator=1`, `FormSeparated=2` — whether lender and functioning capitalist are the same person |
| Mystification index | `MystificationIndex` | `credit` | Degree to which interest conceals surplus-value origin; `int64` 0–10000 bp |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Own capital, no separation | `AverageProfitRateBP=2000`, `InterestRateBP=0`, `ProfitOfEnterpriseBP=2000` — owner and functioning capitalist identical; no interest paid | Ch. 23 |
| Borrowed capital | `AverageProfitRateBP=2000`, `InterestRateBP=500`, `ProfitOfEnterpriseBP=1500` — functioning capitalist pays 5% to money-capitalist | Ch. 23 |
| Wages of superintendence | Large joint-stock companies have salaried managers; their income = wages of skilled labour, not profit of enterprise | Ch. 23 |

## Invariants

1. `ProfitDivision.TotalProfitBP == ProfitDivision.InterestBP + ProfitDivision.ProfitOfEnterpriseBP`.
2. `ProfitDivision.InterestBP >= 0` and `ProfitDivision.ProfitOfEnterpriseBP >= 0`.
3. `ProfitDivision.InterestBP < ProfitDivision.TotalProfitBP` — interest is always a portion, not the whole.
4. `CapitalOwnershipForm` must be one of the two defined constants.

## Scope

### New domain files
- `services/finance-service/internal/credit/profit_of_enterprise.go` — `ProfitOfEnterprise`, `ProfitOfEnterpriseID`, `NewProfitOfEnterpriseID()`, `ProfitDivision`, `ProfitDivisionID`, `NewProfitDivisionID()`, `WagesOfSuperintendence`, `CapitalOwnershipForm` consts, `MystificationIndex`

### New store methods
```go
CreateProfitDivision(ctx, *ProfitDivision) error
GetProfitDivision(ctx, ProfitDivisionID) (*ProfitDivision, error)
ListProfitDivisions(ctx) ([]*ProfitDivision, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00030_v3_ch23_profit_of_enterprise.sql`
- `services/finance-service/internal/store/migrations/00031_v3_ch23_seed.sql` — seed ID prefix `5eed000000000000002300`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/profit-division` | `handleCreateProfitDivision` | Split total profit into interest + enterprise profit |
| GET | `/v1/credit/profit-division` | `handleListProfitDivisions` | Returns `[]` not `null` |
| GET | `/v1/credit/profit-division/{id}` | `handleGetProfitDivision` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch23ProfitOfEnterprise.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch23", volume: 3, part: 5, circuitNode: ["M", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `ProfitDivision`, `WagesOfSuperintendence`
- `web/src/api.ts`: `createProfitDivision`, `listProfitDivisions`, `getProfitDivision`

### docs/architecture.md
- Flip Ch. 23 row from `Pending` to `Done`
- Add `### Ch. 23 — Interest and Profit of Enterprise` section

## Amendment: capital-simulator#596

- `MystificationIndex` outside 0–10000 and negative wages of superintendence are refused.
- A `ProfitDivision` may read `InterestBP` from a stored `RateOfInterest` (`rate_of_interest_id`).
- The split and its mystification do not depend on the ownership form; the seeds carry the same index for both.
