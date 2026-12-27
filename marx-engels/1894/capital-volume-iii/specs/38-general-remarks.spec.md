---
chapter: "38"
title: "Chapter 38. Differential Rent: General Remarks"
volume: 3
part: "Part VI: Transformation of Surplus-Profit into Ground-Rent"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/38-general-remarks.md
---

## Summary

Establishes the general concept of differential rent via the waterfall/steam-engine analogy. All capitals sell at the same regulating market price of production. A factory using a natural waterfall (cost-price £90 vs average £100) earns a surplus-profit of £10/yr at the market price of £115. This surplus-profit arises from a monopolisable natural force — not from capital as such. When the waterfall is owned by a landlord, the surplus-profit is appropriated by the landlord as ground-rent. The price of the waterfall is simply the capitalised rent: £10 at 5% = £200. Five numbered conclusions follow: (1) differential rent ≠ general average profit deviation; (2) it is not from absolute productivity but relative; (3) natural force is only the natural basis, not the source; (4) private ownership does not create the surplus-profit but captures it; (5) price of the waterfall is irrational (no labour value) — it is capitalised rent.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Surplus-profit | `SurplusProfit` | `rent` | Excess of individual over general price of production; `AmountBP int64` basis points |
| Natural monopoly force | `MonopolisedNaturalForce` | `rent` | Non-reproducible natural agent that yields differential rent |
| Differential rent (general) | `DifferentialRent` | `rent` | Surplus-profit transformed into rent by landed property |
| Capitalised rent price | `CapitalisedRentPrice` | `rent` | Market price of land = annual rent / interest rate |

```go
type SurplusProfit struct {
    ID                    string `json:"id"`
    CapitalID             string `json:"capital_id"`
    GeneralPriceOfProductionBP int64 `json:"general_price_of_production_bp"`
    IndividualPriceOfProductionBP int64 `json:"individual_price_of_production_bp"`
    SurplusProfitBP       int64 `json:"surplus_profit_bp"` // difference × 10000
}

type MonopolisedNaturalForce struct {
    ID          string `json:"id"`
    Kind        string `json:"kind"` // "waterfall", "fertile_land", "mine"
    IsMonopolisable bool `json:"is_monopolisable"`
    ParcelID    string `json:"parcel_id"`
}

type DifferentialRent struct {
    ID              string `json:"id"`
    ParcelID        string `json:"parcel_id"`
    SurplusProfitBP int64  `json:"surplus_profit_bp"`
    AnnualRentLabourMinutes int64 `json:"annual_rent_labour_minutes"`
}

type CapitalisedRentPrice struct {
    ID                  string `json:"id"`
    ParcelID            string `json:"parcel_id"`
    AnnualRentLabourMinutes int64 `json:"annual_rent_labour_minutes"`
    InterestRateBP      int64  `json:"interest_rate_bp"` // e.g. 500 = 5%
    CapitalisedPriceLabourMinutes int64 `json:"capitalised_price_labour_minutes"`
}
```

## Fixtures

- **Steam factory**: GeneralCostPrice=100, GeneralPriceOfProduction=115, Profit=15%.
- **Waterfall factory**: IndividualCostPrice=90, MarketPrice=115, IndividualProfit=25%, SurplusProfit=£10/yr.
- **Waterfall price**: AnnualRent=£10, InterestRate=5% (500 bp) → CapitalisedPrice=£200.
- Seed IDs: `5eed000000000000003800` (MonopolisedNaturalForce "waterfall"), `5eed000000000000003801` (DifferentialRent), `5eed000000000000003802` (CapitalisedRentPrice £200).

## Invariants

- `DifferentialRent.SurplusProfitBP == GeneralPriceOfProductionBP - IndividualPriceOfProductionBP` (in basis-point terms relative to cost).
- `CapitalisedRentPrice.CapitalisedPriceLabourMinutes == AnnualRentLabourMinutes * 10000 / InterestRateBP`.
- Differential rent always arises from the difference between individual and general price of production — it never exceeds that difference.
- Natural force is not the source of surplus-value; it is only the natural basis that allows labour to be more productive.

## Scope

- **In**: `SurplusProfit`, `MonopolisedNaturalForce`, `DifferentialRent`, `CapitalisedRentPrice` domain types; store CRUD; `POST /v1/rent/surplus-profits`, `GET /v1/rent/differential-rents`; seed with waterfall fixtures.
- **Out**: specific soil-type tables (Ch. 39); absolute rent (Ch. 45); mining/building-site rent (Ch. 46).
- **Migrations**: `00060_v3_ch38_differential_rent_schema.sql`, `00061_v3_ch38_differential_rent_seed.sql`.

## Amendment: capital-simulator#631

- The text gives the waterfall capital's individual price of production as 103½ (cost-price £90 and 15% profit: `IndividualPriceOfProduction(9000, 1350) = 10350`), and also a surplus-profit of £10, which is 115 − (90 + 15). The two do not agree. The simulator follows the £10, since the rent and the £200 land price rest on it.
