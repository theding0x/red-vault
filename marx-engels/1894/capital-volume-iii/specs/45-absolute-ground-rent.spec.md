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
    AgriculturalCompositionID string `json:"agricultural_composition_id"`
    SurplusValueLabourMinutes  int64 `json:"surplus_value_labour_minutes"`
    AverageProfitLabourMinutes int64 `json:"average_profit_labour_minutes"`
    AbsoluteRentLabourMinutes  int64 `json:"absolute_rent_labour_minutes"` // the excess, or a part of it
}

type AbsoluteRentLimit struct {
    ID                    string `json:"id"`
    MaxRentLabourMinutes    int64 `json:"max_rent_labour_minutes"` // = ValuePriceGap
    ActualRentLabourMinutes int64 `json:"actual_rent_labour_minutes"` // <= max
    IsAtLimit               bool  `json:"is_at_limit"`
}
```

## Fixtures

The chapter's example: social capital 85c + 15v, agricultural capital 75c + 25v, s′ = 100%. Value of the agricultural product = 125; price of production = 100 + 15 = 115. Value–price gap = 10. Absolute rent = 10 per 100 of capital, if landed property takes the whole excess. (An earlier version of this spec used 60c + 40v against 80c + 20v, which is not the chapter's example.)

`forms the excess of value over the price of production, or a part of it` → with the same capital a rent of 6 is accepted and is not at the limit; the other 4 enter the general equalisation. A rent of 11 → `ErrAbsoluteRentAboveGap`: beyond the value the rent could rest only `upon an actual monopoly price` (Ch. 46).

Industrial comparison (at average composition): C=85, V=15, S=15. Value = 115 = price of production. No gap → no absolute rent possible: `If the average composition of agricultural capital were equal to, or higher than, that of the average social capital, then absolute rent ... would disappear`.

Historical: as agricultural machinery (combines, tractors) replaces labour, V falls, C rises → composition rises → gap narrows → absolute rent falls.

Seed IDs: `5eed000000000000004500` (AgriculturalComposition 75c/25v against 85c/15v), `5eed000000000000004501` (ValuePriceGap 125−115), `5eed000000000000004502` (AbsoluteRent 10), `5eed000000000000004503` (AbsoluteRentLimit 10).

## Invariants

- `0 <= AbsoluteRentLabourMinutes <= max(0, SurplusValueLabourMinutes - AverageProfitLabourMinutes)`. The upper end is the whole excess, and the default when no part is stated; how much of it is taken `will depend wholly on the relation between supply and demand and on the area of land newly taken under cultivation`.
- `AbsoluteRentLabourMinutes <= ValuePriceGap.GapLabourMinutes`: the referenced gap is loaded and a rent above it rejected.
- `AbsoluteRentLimit.ActualRentLabourMinutes <= MaxRentLabourMinutes`, and `IsAtLimit == (ActualRentLabourMinutes == MaxRentLabourMinutes)`.
- `AgriculturalComposition.IsBelowAverage == (CompositionRatioBP < SocialAverageRatioBP)`.
- When `CompositionRatioBP >= SocialAverageRatioBP`: `AbsoluteRentLabourMinutes == 0` — only DR remains.
- Landed property is the necessary *condition* for absolute rent to be extracted; the organic composition gap is the *source*.

## Scope

- **In**: `AgriculturalComposition`, `ValuePriceGap`, `AbsoluteRent`, `AbsoluteRentLimit` domain types; store CRUD; `POST /v1/rent/absolute-rents`, `GET /v1/rent/absolute-rents`, `GET /v1/rent/absolute-rents/{id}`; function `ComputeAbsoluteRent(composition AgriculturalComposition, surplusValue, averageProfit int64) int64`, the whole excess, from which `AbsoluteRent` is built; seed with the chapter's 75c/25v example.
- **Out**: building-site and mining applications of absolute rent (Ch. 46); historical genesis (Ch. 47).
- **Migrations**: `00089_v3_ch45_absolute_rent_schema.sql`, `00090_v3_ch45_absolute_rent_seed.sql`, `00154_v3_ch45_absolute_rent_composition.sql` (#618 — `agricultural_composition_id` on `absolute_rents`).

## Amendment: capital-simulator#631

- `AbsoluteRentLimit` is in labour-minutes, the unit of the gap: `max_rent_labour_minutes`, `actual_rent_labour_minutes`. Composition shares are basis points (7500/2500).
- `POST /v1/rent/general-rate-exclusions`: the general rate is (ΣS + s_agri − rent)/(ΣC + C_agri). With 85/15 and 75/25 it is 20% when no rent is taken and 15% when the whole 10 is taken. Stateless; nothing is stored.
