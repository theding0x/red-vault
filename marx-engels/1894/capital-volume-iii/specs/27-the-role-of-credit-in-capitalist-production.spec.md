---
chapter: 27
title: "The Role of Credit in Capitalist Production"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/27-the-role-of-credit-in-capitalist-production.md
---

# Ch. 27 — The Role of Credit in Capitalist Production

## Summary

Credit performs three historical roles in capitalist production: (I) equalises the rate of profit by enabling capital to flow across spheres; (II) reduces costs of circulation by economising on money through credit-money substitutes and accelerating metamorphoses; (III) enables stock companies (joint-stock enterprises), which represent the abolition of private capital within capitalism itself. Stock companies transform the functioning capitalist into a mere salaried manager and the owner into a pure money-capitalist receiving interest. Co-operative factories are positive sprouts of the new mode of production. Credit is simultaneously the engine of capitalist development and the chief lever of over-production and speculation.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Credit role | `CreditRole` | `credit` | `int` enum: `RoleEqualiseProfitRate=1`, `RoleReduceCirculationCosts=2`, `RoleStockCompanies=3` |
| Stock company | `StockCompany` | `credit` | Joint-stock enterprise; capital pooled from associated individuals. `AnnualDividend` (pence, 0 = unstated) is the profit `received only in the form of interest`; `DividendRateBP` is derived on `TotalCapital`, half up. Its exclusion from the general rate is Ch. 14 `KindStockCapital`, not linked to these records |
| Stock company ID | `StockCompanyID` | `credit` | `string`; 96-bit hex via `NewStockCompanyID()` |
| Manager | `Manager` | `credit` | Salaried superintendent; labour ≠ capital ownership; `WageMinutes int64` |
| Cooperative factory | `CooperativeFactory` | `credit` | Workers as their own capitalists; transitional form; positive sprout |
| Cooperative factory ID | `CooperativeFactoryID` | `credit` | `string`; 96-bit hex via `NewCooperativeFactoryID()` |
| Credit function analysis | `CreditFunctionAnalysis` | `credit` | Compute-only record of one role; `NewCreditFunctionAnalysis` refuses an undefined role. Role I (equalisation) is not modelled |
| Credit function analysis ID | `CreditFunctionAnalysisID` | `credit` | `string`; 96-bit hex via `NewCreditFunctionAnalysisID()` |
| Circulation cost saving | `CirculationCostSaving` | `credit` | Pence saved by credit substituting for money; `SavingLabourMinutes int64` is the same magnitude at the MELT |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| United Alkali Trust | `Name="United Alkali Trust"`, `FixedCapital=500000000` p (£5m), `FloatingCapital=100000000` p (£1m), `TotalCapital=600000000` p — 30+ plants merged into one stock company | Ch. 27 |
| Scottish circulation | `ComputeCirculationCostSaving(42000, 10000)`: `with £100, to effect the same quantity of monetary transactions, which in England it requires £420 to accomplish` → saving 32000 p (£320), 768000 labour-minutes | Ch. 27, note 1 |
| Other seeded rows (illustrative figures) | Railway company (£9m + £1m, dividend £400,000 = 400 bp) and two co-operative factories (28 workers, £28; 120 workers, £5,000). The chapter names no co-operative factory | not from the text |

## Invariants

1. `StockCompany.TotalCapital == StockCompany.FixedCapital + StockCompany.FloatingCapital`.
2. `Manager.WageMinutes > 0` — manager receives wages of skilled labour, not profit of enterprise.
3. `CooperativeFactory.WorkerOwned == true`.
4. `CreditRole` must be one of the three defined constants.

## Scope

### New domain files
- `services/finance-service/internal/credit/credit_role.go` — `CreditRole` consts, `StockCompany`, `StockCompanyID`, `NewStockCompanyID()`, `Manager`, `CooperativeFactory`, `CooperativeFactoryID`, `NewCooperativeFactoryID()`, `CreditFunctionAnalysis`, `CreditFunctionAnalysisID`, `NewCreditFunctionAnalysisID()`, `CirculationCostSaving`

### New store methods
```go
CreateStockCompany(ctx, *StockCompany) error
GetStockCompany(ctx, StockCompanyID) (*StockCompany, error)
ListStockCompanies(ctx) ([]*StockCompany, error)
CreateCooperativeFactory(ctx, *CooperativeFactory) error
GetCooperativeFactory(ctx, CooperativeFactoryID) (*CooperativeFactory, error)
ListCooperativeFactories(ctx) ([]*CooperativeFactory, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00038_v3_ch27_credit_role.sql`
- `services/finance-service/internal/store/migrations/00039_v3_ch27_seed.sql` — seed ID prefix `5eed000000000000002700`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/stock-companies` | `handleCreateStockCompany` | Create a joint-stock company |
| GET | `/v1/credit/stock-companies` | `handleListStockCompanies` | Returns `[]` not `null` |
| GET | `/v1/credit/stock-companies/{id}` | `handleGetStockCompany` | 404 on missing |
| POST | `/v1/credit/cooperative-factories` | `handleCreateCooperativeFactory` | Create a cooperative factory entry |
| GET | `/v1/credit/cooperative-factories` | `handleListCooperativeFactories` | Returns `[]` not `null` |

### New React
- `web/src/chapters/vol3/Ch27CreditRole.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch27", volume: 3, part: 5, circuitNode: ["M", "C", "P", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `StockCompany`, `CooperativeFactory`, `CreditFunctionAnalysis`
- `web/src/api.ts`: `createStockCompany`, `listStockCompanies`, `getStockCompany`, `createCooperativeFactory`, `listCooperativeFactories`

### docs/architecture.md
- Flip Ch. 27 row from `Pending` to `Done`
- Add `### Ch. 27 — Role of Credit in Capitalist Production` section
