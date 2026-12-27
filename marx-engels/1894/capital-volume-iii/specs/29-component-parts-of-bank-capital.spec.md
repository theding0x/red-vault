---
chapter: 29
title: "Component Parts of Bank Capital"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/29-component-parts-of-bank-capital.md
---

# Ch. 29 — Component Parts of Bank Capital

## Summary

Bank capital consists of: (1) cash (gold or bank-notes); (2) securities — subdivided into commercial paper (bills of exchange) and public securities (government bonds, stocks, mortgages). The greater portion of bank capital is fictitious: deposits are book entries; government bonds represent consumed capital; stocks are titles to future surplus-value. Fictitious capital has its own laws of motion — its market value fluctuates inversely with the interest rate (capitalisation formula: capital-value = annual-income / interest-rate). The chapter explains how even labour-power can be "capitalised" as a thought experiment, exposing the absurdity of vulgar economics.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Bank capital | `BankCapital` | `credit` | Aggregate of bank's assets: cash + securities |
| Bank capital ID | `BankCapitalID` | `credit` | `string`; 96-bit hex via `NewBankCapitalID()` |
| Bank capital component kind | `BankCapitalComponentKind` | `credit` | `int` enum: `KindCash=1`, `KindBillOfExchange=2`, `KindGovernmentBond=3`, `KindStock=4`, `KindMortgage=5` |
| Bank capital component | `BankCapitalComponent` | `credit` | One line of bank's asset portfolio; `Amount` pence, `Kind BankCapitalComponentKind` |
| Fictitious capital valuation | `FictitiousCapitalValuation` | `credit` | Market value of fictitious capital = `AnnualIncome × 10000 / InterestRateBP`; pence |
| Fictitious capital valuation ID | `FictitiousCapitalValuationID` | `credit` | `string`; 96-bit hex via `NewFictitiousCapitalValuationID()` |
| Deposit entry | `DepositEntry` | `credit` | Book-entry deposit; may have no corresponding cash; pence |
| Deposit entry ID | `DepositEntryID` | `credit` | `string`; 96-bit hex via `NewDepositEntryID()` |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Government bond £100 at 5% | `NominalValue=10000` p (£100), `AnnualIncome=500` p (£5), `InterestRateBP=500` (5%); `MarketValue=10000` p; if rate falls to 250 bp (2.5%): `MarketValue=20000` p (£200) | Ch. 29 |
| Government bond at higher rate | Same bond; if rate rises to 1000 bp (10%): `MarketValue=5000` p (£50) — inversely related | Ch. 29 |
| Stock yielding 10% | `NominalValue=10000` p, `DividendRateBP=1000`, `InterestRateBP=500`; `MarketValue=20000` p (£200) — price rises when yield > interest | Ch. 29 |
| Scotland: £3m currency, £27m deposits | `DepositBase.Currency=300000000` p (£3m), `DepositBase.Deposits=2700000000` p (£27m); £24m (8889 bp) of deposits exceed all the currency; "nine-tenths" is the quotation's remark on the United Kingdom as a whole | Ch. 29 |

## Invariants

1. `FictitiousCapitalValuation.MarketValue == AnnualIncome × 10000 / InterestRateBP` (integer pence).
2. `BankCapital.CashAmount + BankCapital.SecuritiesAmount == BankCapital.TotalCapital`.
3. `BankCapitalComponentKind` must be one of the five defined constants.
4. `FictitiousCapitalValuation.MarketValue` and `InterestRateBP` move in opposite directions: as rate rises, market value falls.
5. `DepositEntry.Amount >= 0`.

## Scope

### New domain files
- `services/finance-service/internal/credit/bank_capital.go` — `BankCapital`, `BankCapitalID`, `NewBankCapitalID()`, `BankCapitalComponentKind` consts, `BankCapitalComponent`, `FictitiousCapitalValuation`, `FictitiousCapitalValuationID`, `NewFictitiousCapitalValuationID()`, `DepositEntry`, `DepositEntryID`, `NewDepositEntryID()`

### New store methods
```go
CreateBankCapital(ctx, *BankCapital) error
GetBankCapital(ctx, BankCapitalID) (*BankCapital, error)
ListBankCapitals(ctx) ([]*BankCapital, error)
CreateFictitiousCapitalValuation(ctx, *FictitiousCapitalValuation) error
GetFictitiousCapitalValuation(ctx, FictitiousCapitalValuationID) (*FictitiousCapitalValuation, error)
ListFictitiousCapitalValuations(ctx) ([]*FictitiousCapitalValuation, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00042_v3_ch29_bank_capital.sql`
- `services/finance-service/internal/store/migrations/00043_v3_ch29_seed.sql` — seed ID prefix `5eed000000000000002900`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/bank-capital` | `handleCreateBankCapital` | Create a bank capital record |
| GET | `/v1/credit/bank-capital` | `handleListBankCapitals` | Returns `[]` not `null` |
| GET | `/v1/credit/bank-capital/{id}` | `handleGetBankCapital` | 404 on missing |
| POST | `/v1/credit/fictitious-capital-valuation` | `handleCreateFictitiousCapitalValuation` | Compute market value of fictitious capital |
| GET | `/v1/credit/fictitious-capital-valuation` | `handleListFictitiousCapitalValuations` | Returns `[]` not `null` |
| GET | `/v1/credit/fictitious-capital-valuation/{id}` | `handleGetFictitiousCapitalValuation` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch29BankCapital.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch29", volume: 3, part: 5, circuitNode: ["M", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `BankCapital`, `BankCapitalComponent`, `FictitiousCapitalValuation`, `DepositEntry`
- `web/src/api.ts`: `createBankCapital`, `listBankCapitals`, `getBankCapital`, `createFictitiousCapitalValuation`, `listFictitiousCapitalValuations`

### docs/architecture.md
- Flip Ch. 29 row from `Pending` to `Done`
- Add `### Ch. 29 — Component Parts of Bank Capital` section

## Amendment: capital-simulator#630

- `DepositBase{Currency, Deposits}` carries the Scottish figures; they are not one bank's assets.
- `IssueAccount` carries the Bank of England example: £14m + £14m metal, £20m circulating, reserve £8m, £6m drain leaves £2m.
- Components, when given, sum to `CashAmount` (cash) and `SecuritiesAmount` (all other kinds); amounts are non-negative.
