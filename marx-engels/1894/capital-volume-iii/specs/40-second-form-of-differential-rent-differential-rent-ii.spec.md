---
chapter: "40"
title: "Chapter 40. Second Form of Differential Rent (Differential Rent II)"
volume: 3
part: "Part VI: Transformation of Surplus-Profit into Ground-Rent"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/40-second-form-of-differential-rent-differential-rent-ii.md
---

## Summary

Differential Rent II (DR II) arises from successive capital investments in the same plot of land with unequal productivities. While the formation of surplus-profit is identical in law to DR I (same capital invested on equivalent areas produces different outputs), the transformation of surplus-profit into rent is more complicated under DR II because the lease term creates a lag. The tenant captures the surplus-profit until the lease expires; only at renewal can the landlord appropriate it as higher rent. DR II always presupposes DR I as its historical and logical foundation. The chapter also establishes that with doubled capital in better soils, the rent per acre rises even if the rate of surplus-profit stays the same — because the per-acre measure is fixed while output grows. Key distinction: DR I arises from extensive cultivation (more acres); DR II arises from intensive cultivation (more capital per acre).

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Successive capital investment | `SuccessiveInvestment` | `rent` | Multiple capital outlays on the same parcel, with distinct productivity |
| DR II entry | `DifferentialRentIIEntry` | `rent` | One investment tranche: capital, yield, surplus-profit fraction |
| DR II table | `DifferentialRentIITable` | `rent` | Aggregate for one parcel across all investment tranches |
| Lease term | `LeaseTerm` | `rent` | Contract period; delays rent appropriation of DR II surplus-profit |

```go
type SuccessiveInvestment struct {
    ID              string `json:"id"`
    ParcelID        string `json:"parcel_id"`
    TrancheNumber   int    `json:"tranche_number"`   // 1 = first outlay, 2 = second, etc.
    CapitalBP       int64  `json:"capital_bp"`
    OutputQuarters  int64  `json:"output_quarters"`  // in 1/100 quarters
    SurplusProfitBP int64  `json:"surplus_profit_bp"` // derived from the DR I table
}

type DifferentialRentIITable struct {
    ID                  string `json:"id"`
    ParcelID            string `json:"parcel_id"`
    TotalCapitalBP      int64  `json:"total_capital_bp"`
    TotalOutputQuarters int64  `json:"total_output_quarters"`
    TotalSurplusProfitBP  int64 `json:"total_surplus_profit_bp"`
    TotalRentBP         int64  `json:"total_rent_bp"`
    TenantSurplusProfitBP int64 `json:"tenant_surplus_profit_bp"`
    LeaseTermID         string `json:"lease_term_id,omitempty"`
    RentPerAcreBP       int64  `json:"rent_per_acre_bp"`
}

type LeaseTerm struct {
    ID            string `json:"id"`
    ParcelID      string `json:"parcel_id"`
    StartYear     int    `json:"start_year"`
    DurationYears int    `json:"duration_years"`
    FixedRentBP   int64  `json:"fixed_rent_bp"` // rent locked in at lease signing
}
```

## Fixtures

Soil D with successive investments (from Ch. 40 analysis):
- First £2.5 in D: 4 qrs output, surplus-profit 3 qrs = £9.
- Second £2.5 in D (decreasing yield): 1 qr output, no surplus-profit above A-level — mirrors investing in A.
- Doubled investment in D (Table II analogy): 8 qrs, rent = 6 qrs = £18.

Lease example: Morton's England — tenant capitalises improvement during lease; landlord raises rent at renewal.

Seed IDs: `5eed000000000000004000` (DifferentialRentIITable for D), `5eed000000000000004001` (SuccessiveInvestment tranche 1), `5eed000000000000004002` (SuccessiveInvestment tranche 2), `5eed000000000000004003` (LeaseTerm).

## Invariants

- With no lease running, `TotalRentBP == TotalSurplusProfitBP == sum of SurplusProfitBP across all tranches`. While one runs, `TotalRentBP == LeaseTerm.FixedRentBP` and `TenantSurplusProfitBP == TotalSurplusProfitBP − TotalRentBP`.
- `RentPerAcreBP` increases when capital invested in rent-bearing soil increases, even if rate of surplus-profit falls (per-acre measure with fixed denominator).
- DR II always requires DR I as its foundation: the regulating baseline for surplus-profit is still the worst cultivated soil.
- During the lease term, `LeaseTerm.FixedRentBP` is locked; the tenant captures any newly formed surplus-profit.

## Scope

- **In**: `SuccessiveInvestment`, `DifferentialRentIITable`, `LeaseTerm` domain types; store CRUD; `POST /v1/rent/successive-investments`, `GET /v1/rent/dr2-tables/{parcel_id}`; seed with D-soil tranches.
- **Out**: cases of constant/falling/rising price of production under DR II (Ch. 41–43); absolute rent (Ch. 45).
- **Migrations**: `00064_v3_ch40_dr2_schema.sql`, `00065_v3_ch40_dr2_seed.sql`.

## Amendment: capital-simulator#631

- `POST /v1/rent/successive-investments` requires `dr1_table_id`: the surplus-profit is (output − the regulating soil's output for the same capital) × its price. A figure sent by the caller must agree. A tranche less productive than the regulating soil is refused (a rising price is Ch. 43).
- A lease runs in years `[StartYear, StartYear + DurationYears)`. `GET /v1/rent/dr2-tables/{parcel_id}?year=N` applies the lease running in year N (the latest-begun if several); with no year, the parcel's latest-begun lease.
- Seeded parcel: surplus-profit £18, lease rent £9 → rent £9, tenant £9.
