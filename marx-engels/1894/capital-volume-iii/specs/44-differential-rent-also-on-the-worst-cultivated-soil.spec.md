---
chapter: "44"
title: "Chapter 44. Differential Rent Also on the Worst Cultivated Soil"
volume: 3
part: "Part VI: Transformation of Surplus-Profit into Ground-Rent"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/44-differential-rent-also-on-the-worst-cultivated-soil.md
---

## Summary

Demonstrates three routes by which differential rent may appear on the hitherto rentless worst soil A. (1) When additional capital in a *better* soil (B) becomes the price-regulating investment at a higher price of production (say £3.50/qr instead of £3), all other soils including A yield rent as a positive gap opens between their individual production price and the new regulating price. (2) When additional capital in A itself has *increasing* productivity — the average price of A's output falls, shifting the regulating price downward and redistributing surplus-profit across all soils. (3) When additional capital in A has *decreasing* productivity — A's individual average price rises toward the regulating price until a new investment of capital must be made at a higher cost, causing the price to rise and A to yield rent. The chapter also distinguishes "differential rent as interest on incorporated capital" — when permanent soil improvements (drainage, levelling) give one parcel advantages that others naturally possess, the rent is formally interest on invested capital, but dissolves back into pure differential rent once the investment is amortised. Liebig's soil exhaustion analysis underpins the chemistry of decreasing successive-capital productivity.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Rent on worst soil | `RentOnWorstSoil` | `rent` | Tracks the mechanism by which soil A acquires rent |
| Rent emergence mechanism | `RentEmergenceMechanism` | `rent` | Enum: better-soil-regulates, increasing-productivity, decreasing-productivity |
| Soil improvement capital | `SoilImprovementCapital` | `rent` | Capital incorporated in the soil (drainage, levelling); amortisation schedule |
| Regulating price shift | `RegulatingPriceShift` | `rent` | Records movement of regulating price of production and which soil now regulates |

```go
type RentEmergenceMechanism int

const (
    MechanismBetterSoilRegulates    RentEmergenceMechanism = 1 // better soil's under-productive investment sets new price
    MechanismIncreasingProductivity RentEmergenceMechanism = 2 // A's average price falls → new lower regulating price
    MechanismDecreasingProductivity RentEmergenceMechanism = 3 // A's average price rises → rent emerges on A
)

type RentOnWorstSoil struct {
    ID              string                 `json:"id"`
    ParcelID        string                 `json:"parcel_id"` // ID of grade-A parcel
    Mechanism       RentEmergenceMechanism `json:"mechanism"`
    OldPriceOfProductionBP int64           `json:"old_price_of_production_bp"` // £3 = 30000 bp (pence basis)
    NewPriceOfProductionBP int64           `json:"new_price_of_production_bp"` // e.g. £3.5
    RentPerAcreBP   int64                  `json:"rent_per_acre_bp"`
}

type SoilImprovementCapital struct {
    ID                  string `json:"id"`
    ParcelID            string `json:"parcel_id"`
    CapitalInvestedBP   int64  `json:"capital_invested_bp"`
    ProductivityGainBP  int64  `json:"productivity_gain_bp"` // extra output per acre in bp
    AmortisationYears   int    `json:"amortisation_years"`
    AmortisedYears      int    `json:"amortised_years"`      // after this, improvement = natural advantage
}

type RegulatingPriceShift struct {
    ID                   string    `json:"id"`
    FromGrade            SoilGrade `json:"from_grade"`
    ToGrade              SoilGrade `json:"to_grade"`
    OldPriceBP           int64     `json:"old_price_bp"`
    NewPriceBP           int64     `json:"new_price_bp"`
}
```

## Fixtures

**Mechanism 1** (better soil regulates): B's additional investment at £3.5/qr becomes regulating → A yields rent £0.50/acre; B (as hitherto rentless) now yields £4.50 instead of £4.50, but calculation shifts.

**Mechanism 2** (A increasing productivity): First £2.5 in A → 1 qr at £3; second £2.5 → 2 qrs at £1.50 each; average = £2/qr → regulating price falls to £2 → all differential rents recalibrated.

**Soil improvement**: Drainage of fenland — capital £30/acre, amortised over 15 years. After amortisation, improved yield (equivalent to grade-B soil) becomes the parcel's new "natural" fertility → pure DR.

Seed IDs: `5eed000000000000004400` (RentOnWorstSoil Mechanism 1), `5eed000000000000004401` (RentOnWorstSoil Mechanism 3), `5eed000000000000004402` (SoilImprovementCapital drainage), `5eed000000000000004403` (RegulatingPriceShift A→B).

## Invariants

- `RentOnWorstSoil.RentPerAcreBP == NewPriceOfProductionBP - OldPriceOfProductionBP` (in Mechanism 1).
- `SoilImprovementCapital`: once `AmortisedYears >= AmortisationYears`, the improvement is indistinguishable from natural fertility — rent becomes pure DR, not interest.
- `RegulatingPriceShift.NewPriceBP > OldPriceBP` in rising-price cases; `< OldPriceBP` in falling-price cases.
- The transformation of surplus-profit into rent (landed property) limits additional investment in the same parcel more tightly than in an unowned natural resource — the "barrier" effect.

## Scope

- **In**: `RentEmergenceMechanism`, `RentOnWorstSoil`, `SoilImprovementCapital`, `RegulatingPriceShift` domain types; store CRUD; `POST /v1/rent/worst-soil-rents`, `POST /v1/rent/soil-improvements`, `GET /v1/rent/worst-soil-rents`; seed with Mechanisms 1 and 3 and drainage improvement.
- **Out**: absolute rent (Ch. 45); price of land (Ch. 46).
- **Migrations**: `00072_v3_ch44_worst_soil_rent_schema.sql`, `00073_v3_ch44_worst_soil_rent_seed.sql`.

## Amendment: capital-simulator#631

- Mechanism 2 (rising productivity on A) works with the price unchanged or lower: rent = max(0, A's total output × price − A's total price of production). Three quarters at £3 against £6 give £3; at A's average of £2 the rent is nil. It requires `total_output_quarters` and `total_price_of_production_bp`.
- Mechanism 3 seed: the price rises from £3 to £3¾, rent £¾.
- The drainage seed is £30. Marx gives no drainage figures, so the sum, the gain and the 15 years are illustrative (migration `00216`).
