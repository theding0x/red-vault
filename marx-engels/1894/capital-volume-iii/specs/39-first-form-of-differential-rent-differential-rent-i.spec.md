---
chapter: "39"
title: "Chapter 39. First Form of Differential Rent (Differential Rent I)"
volume: 3
part: "Part VI: Transformation of Surplus-Profit into Ground-Rent"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/39-first-form-of-differential-rent-differential-rent-i.md
---

## Summary

Differential Rent I (DR I) arises from the simultaneous cultivation, side by side, of soils of unequal fertility or location with equal capital investments. The market price is regulated by the worst (least fertile) soil that must still be cultivated to satisfy demand — that soil yields no rent. All better soils yield surplus-profit proportional to the difference in their output from the worst soil; this surplus-profit is appropriated by the landowner as differential rent. The chapter presents the canonical four-soil Table I: A (1 qr/£2.5 capital, no rent), B (2 qrs, rent = 1 qr = £3), C (3 qrs, rent = 2 qrs = £6), D (4 qrs, rent = 3 qrs = £9), with regulating price of production £3/qr. Total rental = £18. DR I can arise from differences in natural fertility OR from differences in location (transport costs). The chapter also analyses the effects of falling, rising, and constant price of production under DR I.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Soil grade | `SoilGrade` | `rent` | `int` enum A–D for fertility rank |
| DR I parcel entry | `DifferentialRentIEntry` | `rent` | Output, surplus-product, and rent for one soil type at Table I |
| DR I table | `DifferentialRentITable` | `rent` | Aggregate of all soil entries; total rental |
| Location rent factor | `LocationRentFactor` | `rent` | Transport-cost differential that creates rent analogous to fertility |

```go
type SoilGrade int

const (
    SoilGradeA SoilGrade = 1 // worst, regulates market price
    SoilGradeB SoilGrade = 2
    SoilGradeC SoilGrade = 3
    SoilGradeD SoilGrade = 4 // best
)

type DifferentialRentIEntry struct {
    ID                  string    `json:"id"`
    TableID             string    `json:"table_id"`
    Grade               SoilGrade `json:"grade"`
    CapitalAdvancedBP   int64     `json:"capital_advanced_bp"`   // hundredths of a pound: 250 = £2½
    OutputQuarters      int64     `json:"output_quarters"`        // in 1/100 quarters
    PriceOfProductionBP int64     `json:"price_of_production_bp"` // regulating price basis points
    SurplusProductQtrs  int64     `json:"surplus_product_qtrs"`   // quarters above worst-soil output
    MoneyRentBP         int64     `json:"money_rent_bp"`
}

type DifferentialRentITable struct {
    ID              string `json:"id"`
    Description     string `json:"description"`
    TotalRentalBP   int64  `json:"total_rental_bp"`
    RegulatingGrade SoilGrade `json:"regulating_grade"`
}

type LocationRentFactor struct {
    ID              string `json:"id"`
    ParcelID        string `json:"parcel_id"`
    TransportCostBP int64  `json:"transport_cost_bp"` // cost differential vs best-located parcel
    RentEquivalentBP int64 `json:"rent_equivalent_bp"`
}
```

## Fixtures

Marx's canonical Table I (Chapter 39):

| Soil | Capital (£) | Output (qrs) | Price of production (£/qr) | Surplus-product (qrs) | Money-rent (£) |
|------|------------|--------------|--------------------------|----------------------|----------------|
| A    | 2.5        | 1            | 3 (regulating)           | 0                    | 0              |
| B    | 2.5        | 2            | 3                        | 1                    | 3              |
| C    | 2.5        | 3            | 3                        | 2                    | 6              |
| D    | 2.5        | 4            | 3                        | 3                    | 9              |

Total capital invested: £10. Total output: 10 qrs. Total rental: £18.

Seed IDs: `5eed000000000000003900` (Table), `5eed000000000000003901` (Entry A), `5eed000000000000003902` (Entry B), `5eed000000000000003903` (Entry C), `5eed000000000000003904` (Entry D).

## Invariants

- `DifferentialRentIEntry` for regulating soil: `SurplusProductQtrs == 0`, `MoneyRentBP == 0`.
- `MoneyRentBP == SurplusProductQtrs × PriceOfProductionBP` for each better soil.
- `TotalRentalBP == sum of all MoneyRentBP entries`.
- `RegulatingGrade` entry has no rent; all entries with higher grade yield positive rent.
- `SurplusProductQtrs == OutputQuarters - RegulatingOutput` for each grade.

## Scope

- **In**: `SoilGrade`, `DifferentialRentIEntry`, `DifferentialRentITable`, `LocationRentFactor` domain types; store CRUD; `POST /v1/rent/dr1-tables`, `GET /v1/rent/dr1-tables/{id}`, `GET /v1/rent/dr1-tables/{id}/entries`; seed with Table I; function `ComputeDifferentialRentI(entries []DifferentialRentIEntry) (DifferentialRentITable, []DifferentialRentIEntry, error)`.
- **Out**: successive capital investments in same parcel (Ch. 40); absolute rent (Ch. 45).
- **Migrations**: `00062_v3_ch39_dr1_schema.sql`, `00063_v3_ch39_dr1_seed.sql`.

## Amendment: capital-simulator#631

- DR I compares equal capitals selling at one regulating price. Unequal `CapitalAdvancedBP` → `ErrDR1UnequalCapital`; differing `PriceOfProductionBP` → `ErrDR1MixedPrice` (HTTP 422). The regulating soil's price is used for every row.
