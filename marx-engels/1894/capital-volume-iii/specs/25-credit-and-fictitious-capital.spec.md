---
chapter: 25
title: "Credit and Fictitious Capital"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/25-credit-and-fictitious-capital.md
---

# Ch. 25 — Credit and Fictitious Capital

## Summary

The credit system develops from money's function as a means of payment, with bills of exchange as commercial money circulating before their due date. Banking concentrates loanable capital and organises two functions: (1) collecting and distributing capital; (2) administering income circulation. Fictitious capital arises when income streams are capitalised at the prevailing rate of interest — government bonds represent consumed (non-existent) capital; stocks represent titles to future surplus-value, not the underlying real capital. The chapter describes the 1847 crisis as the product of credit-driven over-speculation and fictitious consignment trade in East India.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Commercial credit | `CommercialCredit` | `credit` | Trade credit between producers/merchants; backed by bills of exchange |
| Commercial credit ID | `CommercialCreditID` | `credit` | `string`; 96-bit hex via `NewCommercialCreditID()` |
| Bill of exchange | `BillOfExchange` | `credit` | Promissory note with fixed maturity; circulates as commercial money |
| Bill of exchange ID | `BillOfExchangeID` | `credit` | `string`; 96-bit hex via `NewBillOfExchangeID()` |
| Bank credit | `BankCredit` | `credit` | Loans made by banker from concentrated loanable capital |
| Bank credit ID | `BankCreditID` | `credit` | `string`; 96-bit hex via `NewBankCreditID()` |
| Fictitious capital | `FictitiousCapital` | `credit` | Capitalised income stream with no corresponding real capital; government bonds, stocks |
| Fictitious capital ID | `FictitiousCapitalID` | `credit` | `string`; 96-bit hex via `NewFictitiousCapitalID()` |
| Capitalisation | `Capitalisation` | `credit` | `AnnualIncome / (InterestRateBP / 10000)` = fictitious capital value; pence |
| Credit function | `CreditFunction` | `credit` | `int` enum: `FunctionCapitalCirculation=1`, `FunctionIncomeCirculation=2` |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| 1839 UK bills of exchange | `TotalBillsOutstanding=132123460` pence×100 (£132m); `TotalAnnualVolume=528493842` pence×100 (£528m); makes up majority of UK currency | Ch. 25 |
| Clearing house | £3,000,000 settled daily with only £200,000 actual money (1840s) | Ch. 25 |
| Government bond capitalisation | `AnnualIncome=500` p (£5), `InterestRateBP=500` (5%) → `CapitalisedValue=10000` p (£100); original £100 loan is spent — real capital gone | Ch. 25 |

## Invariants

1. `Capitalisation.CapitalisedValue == AnnualIncome × 10000 / InterestRateBP` (integer division; pence).
2. `FictitiousCapital.RealCapitalExists == false` for government bonds (consumed); `== true` for stock companies (productive investment exists).
3. `BillOfExchange.MaturityDays > 0`.
4. `CommercialCredit.Amount > 0`.
5. `CreditFunction` must be one of the two defined constants.
6. Only public debt and shares are capitalised. `NewFictitiousCapital` refuses bills (which run for a period and are discounted) and bank-notes (which yield no income), and unknown kinds. Discounting, and the `fictitious and mere accommodation paper` among bills, are not modelled.

## Scope

### New domain files
- `services/finance-service/internal/credit/credit_system.go` — `CommercialCredit`, `CommercialCreditID`, `NewCommercialCreditID()`, `BillOfExchange`, `BillOfExchangeID`, `NewBillOfExchangeID()`, `BankCredit`, `BankCreditID`, `NewBankCreditID()`, `FictitiousCapital`, `FictitiousCapitalID`, `NewFictitiousCapitalID()`, `Capitalisation`, `CreditFunction` consts

### New store methods
```go
CreateBillOfExchange(ctx, *BillOfExchange) error
GetBillOfExchange(ctx, BillOfExchangeID) (*BillOfExchange, error)
ListBillsOfExchange(ctx) ([]*BillOfExchange, error)
CreateFictitiousCapital(ctx, *FictitiousCapital) error
GetFictitiousCapital(ctx, FictitiousCapitalID) (*FictitiousCapital, error)
ListFictitiousCapitals(ctx) ([]*FictitiousCapital, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00034_v3_ch25_credit_fictitious.sql`
- `services/finance-service/internal/store/migrations/00035_v3_ch25_seed.sql` — seed ID prefix `5eed000000000000002500`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/bills-of-exchange` | `handleCreateBillOfExchange` | Create a bill of exchange |
| GET | `/v1/credit/bills-of-exchange` | `handleListBillsOfExchange` | Returns `[]` not `null` |
| GET | `/v1/credit/bills-of-exchange/{id}` | `handleGetBillOfExchange` | 404 on missing |
| POST | `/v1/credit/fictitious-capital` | `handleCreateFictitiousCapital` | Create a fictitious capital entry |
| GET | `/v1/credit/fictitious-capital` | `handleListFictitiousCapitals` | Returns `[]` not `null` |
| GET | `/v1/credit/fictitious-capital/{id}` | `handleGetFictitiousCapital` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch25CreditFictitiousCapital.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch25", volume: 3, part: 5, circuitNode: ["M", "C", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `BillOfExchange`, `FictitiousCapital`, `Capitalisation`, `CommercialCredit`
- `web/src/api.ts`: `createBillOfExchange`, `listBillsOfExchange`, `getBillOfExchange`, `createFictitiousCapital`, `listFictitiousCapitals`, `getFictitiousCapital`

### docs/architecture.md
- Flip Ch. 25 row from `Pending` to `Done`
- Add `### Ch. 25 — Credit and Fictitious Capital` section
