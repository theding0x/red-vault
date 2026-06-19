---
chapter: "45"
title: "Chapter 45. Absolute Ground-Rent"
volume: 3
part: "Part VI: Transformation of Surplus-Profit into Ground-Rent"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/45-absolute-ground-rent.md
---

## Summary

Explains why even the *worst* cultivated soil yields rent — the phenomenon of absolute ground-rent. Under differential rent analysis the worst soil yields zero rent; but in practice every parcel yields rent because landed property itself withholds land from free competition, preventing the equalisation of agricultural prices of production to the social average. The source: agriculture historically has a *lower organic composition of capital* (more variable capital relative to constant) than the social average, so agricultural products sell above their price of production — near their value — generating surplus-value in excess of average profit. This excess is the potential absolute rent. Landed property captures it by blocking capital from entering rentless land. The magnitude of absolute rent is bounded by: (1) the value–price-of-production gap in agriculture, and (2) the difference between the surplus-value produced and the average profit. If agricultural composition ever rose to equal the social average, absolute rent would vanish and only differential rent would remain. Historically, agricultural composition does tend to rise with mechanisation, so absolute rent tends to shrink. The chapter also resolves the Ricardo vs. physiocrats controversy: Ricardo denied absolute rent (all rent = differential) because he equated value with price of production; the physiocrats grasped a real phenomenon (agriculture produces a net surplus), but could not explain it scientifically.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Absolute rent | `AbsoluteRent` | `rent` | Rent extracted even from worst soil; source = value–price-of-production gap |
| Agricultural organic composition | `AgriculturalComposition` | `rent` | C:V ratio in agriculture vs. social average; basis of absolute rent |
| Value–price gap | `ValuePriceGap` | `rent` | Difference: value of agricultural output minus price of production |
| Absolute rent limit | `AbsoluteRentLimit` | `rent` | Maximum extractable absolute rent = surplus-value minus average profit |

```go
type AgriculturalComposition struct {
    ID                    string `json:"id"`
    ConstantCapitalBP     int64  `json:"constant_capital_bp"`
    VariableCapitalBP     int64  `json:"variable_capital_bp"`
    CompositionRatioBP    int64  `json:"composition_ratio_bp"` // C/V × 10000
    SocialAverageRatioBP  int64  `json:"social_average_ratio_bp"`
    IsBelowAverage        bool   `json:"is_below_average"`
}

type ValuePriceGap struct {
    ID                        string `json:"id"`
    ProductID                 string `json:"product_id"`
    ValueLabourMinutes        int64  `json:"value_labour_minutes"`
    PriceOfProductionLabourMinutes int64 `json:"price_of_production_labour_minutes"`
    GapLabourMinutes          int64  `json:"gap_labour_minutes"` // Value - PriceOfProduction
}

type AbsoluteRent struct {
    ID                    string `json:"id"`
    ParcelID              string `json:"parcel_id"`
    ValuePriceGapID       string `json:"value_price_gap_id"`
    SurplusValueBP        int64  `json:"surplus_value_bp"`
    AverageProfitBP       int64  `json:"average_profit_bp"`
    AbsoluteRentBP        int64  `json:"absolute_rent_bp"` // SurplusValue - AverageProfit
}

type AbsoluteRentLimit struct {
    ID                    string `json:"id"`
    MaxRentBP             int64  `json:"max_rent_bp"` // bounded by ValuePriceGap
    ActualRentBP          int64  `json:"actual_rent_bp"`
    IsAtLimit             bool   `json:"is_at_limit"`
}
```

## Fixtures

Marx's core numerical example: Agricultural capital — C=60, V=40, S=40 (rate of surplus-value = 100%). Value = 140. General rate of profit on C+V=100 at average composition (C=80, V=20) → average profit = 20%. Price of production for agricultural output = 100 + 20 = 120. Value–price gap = 140-120 = 20. Absolute rent = 20 per 100 of invested capital.

Industrial comparison (at average composition): C=80, V=20, S=20. Value=120 = price of production. No gap → no absolute rent possible.

Historical: as agricultural machinery (combines, tractors) replaces labour, V falls, C rises → composition rises → gap narrows → absolute rent falls.

Seed IDs: `5eed000000000000004500` (AgriculturalComposition C=60/V=40), `5eed000000000000004501` (ValuePriceGap 140-120), `5eed000000000000004502` (AbsoluteRent 20bp), `5eed000000000000004503` (AbsoluteRentLimit).

## Invariants

- `AbsoluteRent.AbsoluteRentBP == SurplusValueBP - AverageProfitBP`.
- `AbsoluteRent.AbsoluteRentBP <= ValuePriceGap.GapLabourMinutes` (expressed in same units).
- `AbsoluteRent.AbsoluteRentBP >= 0` — absolute rent cannot be negative.
- `AgriculturalComposition.IsBelowAverage == (CompositionRatioBP < SocialAverageRatioBP)`.
- When `CompositionRatioBP == SocialAverageRatioBP`: `AbsoluteRent.AbsoluteRentBP == 0` — only DR remains.
- Landed property is the necessary *condition* for absolute rent to be extracted; the organic composition gap is the *source*.

## Scope

- **In**: `AgriculturalComposition`, `ValuePriceGap`, `AbsoluteRent`, `AbsoluteRentLimit` domain types; store CRUD; `POST /v1/rent/absolute-rents`, `GET /v1/rent/absolute-rents`, `GET /v1/rent/absolute-rents/{id}`; function `ComputeAbsoluteRent(composition AgriculturalComposition, surplusValue, averageProfit int64) AbsoluteRent`; seed with core C=60/V=40 example.
- **Out**: building-site and mining applications of absolute rent (Ch. 46); historical genesis (Ch. 47).
- **Migrations**: `00074_v3_ch45_absolute_rent_schema.sql`, `00075_v3_ch45_absolute_rent_seed.sql`.
