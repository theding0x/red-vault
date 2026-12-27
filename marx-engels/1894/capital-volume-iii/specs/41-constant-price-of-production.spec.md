---
chapter: "41"
title: "Chapter 41. Differential Rent II — First Case: Constant Price of Production"
volume: 3
part: "Part VI: Transformation of Surplus-Profit into Ground-Rent"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/41-constant-price-of-production.md
---

## Summary

Analyses four sub-cases of DR II when the regulating price of production remains constant (soil A continues to regulate). Case I: additional capital yields only average profit on A-level soil → no new rent formed. Case II: additional capital proportional to yield increase in each soil → rent per acre rises proportionally with capital (Table II). Case III: additional capital with decreasing surplus-profit rate but rising absolute surplus-profit → rent per acre rises absolutely even as rate falls. Case IV: additional capital with increasing productivity (improvements) → rent rises faster than capital. The general law: under constant price of production, additional investment of capital in better soils (B–D) always increases the absolute rent per acre, regardless of whether the rate of productivity of the additional capital remains constant, falls, or rises. Concentration of capital on a smaller area raises rent per acre more than dispersal over more acres at the same total investment.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Capital productivity case | `CapitalProductivityCase` | `rent` | Which of the four sub-cases applies |
| DR II outcome | `DifferentialRentIIOutcome` | `rent` | Results of additional capital investment: new rent per acre, total rental |
| Intensive vs extensive comparison | `IntensiveExtensiveComparison` | `rent` | Demonstrates higher rent per acre from concentration vs dispersion |

```go
type CapitalProductivityCase int

const (
    CaseAverageOnly      CapitalProductivityCase = 1 // yields only average profit → no new rent
    CaseProportional     CapitalProductivityCase = 2 // output rises in proportion to capital
    CaseDecreasingRate   CapitalProductivityCase = 3 // surplus-profit rate falls but absolute rises
    CaseIncreasingReturn CapitalProductivityCase = 4 // improvements → output rises faster than capital
)

type DifferentialRentIIOutcome struct {
    ID                  string                  `json:"id"`
    ParcelID            string                  `json:"parcel_id"`
    Case                CapitalProductivityCase `json:"case"`
    AdditionalCapitalBP int64                   `json:"additional_capital_bp"`
    NewRentPerAcreBP    int64                   `json:"new_rent_per_acre_bp"`
    TotalRentalBP       int64                   `json:"total_rental_bp"`
    RateOfSurplusProfitBP int64                 `json:"rate_of_surplus_profit_bp"`
}

type IntensiveExtensiveComparison struct {
    ID                 string `json:"id"`
    IntensiveRentPerAcreBP  int64 `json:"intensive_rent_per_acre_bp"`
    ExtensiveRentPerAcreBP  int64 `json:"extensive_rent_per_acre_bp"`
    TotalCapitalBP          int64 `json:"total_capital_bp"`
    TotalRentalSameBP       int64 `json:"total_rental_same_bp"`
}
```

## Fixtures

Table II (Case II — proportional): doubled capital (£5 per soil) → B yields 4 qrs (rent £6), C yields 6 qrs (rent £12), D yields 8 qrs (rent £18); total rental £36. Rate of rent unchanged; per-acre rent doubled.

Table III (Case III — decreasing rate): second £2.5 in B → 3.5 qrs (rent £4.50), C → 5 qrs (rent £9), D → 7 qrs (rent £15). Rate of surplus-profit falls but absolute rental rises.

Seed IDs: `5eed000000000000004100` (Outcome Case II, D), `5eed000000000000004101` (Outcome Case III, D), `5eed000000000000004102` (IntensiveExtensiveComparison).

## Invariants

- For `CaseAverageOnly`: `NewRentPerAcreBP == 0` for soil A; existing rents from B–D unchanged.
- For `CaseProportional`: `NewRentPerAcreBP == OldRentPerAcreBP × (NewCapital / OldCapital)` for each soil.
- For `CaseDecreasingRate`: `TotalRentalBP > OldTotalRentalBP` even though `RateOfSurplusProfitBP` falls.
- Concentration invariant: same total capital, same total rental — but per-acre rent is higher in intensive case.

## Scope

- **In**: `CapitalProductivityCase`, `DifferentialRentIIOutcome`, `IntensiveExtensiveComparison` domain types; store CRUD; `POST /v1/rent/dr2-outcomes`, `GET /v1/rent/dr2-outcomes`; function `ComputeDR2Outcome(case CapitalProductivityCase, entries []SuccessiveInvestment) (DifferentialRentIIOutcome, error)`; seed with Table II and Table III entries.
- **Out**: falling price of production (Ch. 42); absolute rent (Ch. 45).
- **Migrations**: `00066_v3_ch41_dr2_constant_schema.sql`, `00067_v3_ch41_dr2_constant_seed.sql`.

## Amendment: capital-simulator#631

- The tranches must be the case they are labelled (`CheckDR2Case`), each additional investment against the first: I, no surplus-profit; II, the same surplus-profit per unit of capital; III, lower but positive; IV, higher. Outcomes need a first and at least one additional investment on one parcel; otherwise HTTP 422.
- Table III, soil D: surplus-profit £9 and £6 → total rental £15, rate 300%. The seed (`00213`) is corrected from £13.50.
