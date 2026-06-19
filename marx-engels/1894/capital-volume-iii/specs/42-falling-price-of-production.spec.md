---
chapter: "42"
title: "Chapter 42. Differential Rent II — Second Case: Falling Price of Production"
volume: 3
part: "Part VI: Transformation of Surplus-Profit into Ground-Rent"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/42-falling-price-of-production.md
---

## Summary

Price of production falls when additional capital in superior soils produces enough output to exclude the worst soil (A) from cultivation, so that B (or better) becomes the new regulator. Three variants are analysed: (I) constant productivity of additional capital — soil A excluded, B regulates at 30s/qr; total money-rent may fall while grain-rent rises or stays the same (Table IV vs Table I). (II) Decreasing productivity — same exclusion mechanism; Table V. (III) Rising productivity of additional capital — here soil A itself can benefit, its average per-acre yield becomes the new normal, and "differential rent resolves itself into an average." The key law: even with falling prices, additional capital investment in superior soils can leave total money-rent unchanged or even higher, because the doubled or trebled grain-rent compensates for the lower price. Engels's footnote corrects arithmetic errors in the German 1894 edition. The chapter closes with the observation that the normal minimum investment per acre shifts upward as cultivation intensifies, and this new minimum appears as a property of the soil itself.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Falling-price variant | `FallingPriceVariant` | `rent` | Enum for three sub-cases |
| Soil exclusion event | `SoilExclusionEvent` | `rent` | Records when a soil grade is driven from cultivation |
| Falling-price DR II outcome | `FallingPriceDR2Outcome` | `rent` | Rental, grain-rent, price of production after exclusion |
| Normal capital per acre | `NormalCapitalPerAcre` | `rent` | Standard capital investment that becomes normal after intensification |

```go
type FallingPriceVariant int

const (
    FallingPriceConstantProductivity  FallingPriceVariant = 1 // Variant I
    FallingPriceDecreasingProductivity FallingPriceVariant = 2 // Variant II
    FallingPriceRisingProductivity    FallingPriceVariant = 3 // Variant III
)

type SoilExclusionEvent struct {
    ID                  string    `json:"id"`
    ExcludedGrade       SoilGrade `json:"excluded_grade"`
    NewRegulatingGrade  SoilGrade `json:"new_regulating_grade"`
    NewPriceOfProductionBP int64  `json:"new_price_of_production_bp"`
}

type FallingPriceDR2Outcome struct {
    ID                  string              `json:"id"`
    Variant             FallingPriceVariant `json:"variant"`
    ExclusionEventID    string              `json:"exclusion_event_id"`
    TotalMoneyRentalBP  int64               `json:"total_money_rental_bp"`
    TotalGrainRentQtrs  int64               `json:"total_grain_rent_qtrs"`
    TotalOutputQuarters int64               `json:"total_output_quarters"`
    TotalCapitalBP      int64               `json:"total_capital_bp"`
}

type NormalCapitalPerAcre struct {
    ID            string `json:"id"`
    PeriodLabel   string `json:"period_label"` // e.g. "England pre-1848", "England post-1848"
    CapitalPerAcreBP int64 `json:"capital_per_acre_bp"` // e.g. £8 pre-1848, £12 post-1848
}
```

## Fixtures

**Table I** (baseline): A/B/C/D at £2.5 each, 1/2/3/4 qrs, total rental £18, price £3/qr.

**Table IV** (Variant I — A excluded, B regulates at 30s/qr): B yields 4 qrs (rent 0), C yields 6 qrs (rent £4.50), D yields 8 qrs (rent £9). Total rental £13.50, falls from £18.

**Table IVd** (additional capital in D only): grain-rent doubles to 12 qrs, money-rent = £18 (unchanged), price = 30s/qr — demonstrates compensation law.

**England normal capital**: Pre-1848 = £8/acre; post-1848 = £12/acre (Engels/Morton).

Seed IDs: `5eed000000000000004200` (SoilExclusionEvent A→B), `5eed000000000000004201` (FallingPriceDR2Outcome Table IV), `5eed000000000000004202` (FallingPriceDR2Outcome Table IVd), `5eed000000000000004203` (NormalCapitalPerAcre pre-1848), `5eed000000000000004204` (NormalCapitalPerAcre post-1848).

## Invariants

- After soil exclusion: `SoilExclusionEvent.NewRegulatingGrade > ExcludedGrade`.
- `FallingPriceDR2Outcome.TotalGrainRentQtrs × NewPriceOfProductionBP` may equal, exceed, or fall short of original money-rental — all three are possible.
- In Variant I: `TotalGrainRentQtrs` can stay the same (Table IVd) while `TotalMoneyRentalBP` falls in proportion to the price drop.
- Compensation law: `TotalMoneyRentalBP == OldMoneyRentalBP` iff `GrainRentIncreaseFactor == PriceFallFactor`.
- `NormalCapitalPerAcre` is a snapshot in time; it rises as intensive cultivation generalises.

## Scope

- **In**: `FallingPriceVariant`, `SoilExclusionEvent`, `FallingPriceDR2Outcome`, `NormalCapitalPerAcre` domain types; store CRUD; `POST /v1/rent/exclusion-events`, `POST /v1/rent/dr2-falling-outcomes`, `GET /v1/rent/dr2-falling-outcomes`; function `ComputeFallingPriceDR2(variant FallingPriceVariant, exclusion SoilExclusionEvent, investments []SuccessiveInvestment) FallingPriceDR2Outcome`; seed with Table IV and Table IVd entries.
- **Out**: rising price of production (Ch. 43); absolute rent (Ch. 45).
- **Migrations**: `00068_v3_ch42_dr2_falling_schema.sql`, `00069_v3_ch42_dr2_falling_seed.sql`.
