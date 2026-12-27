---
chapter: "46"
title: "Chapter 46. Building Site Rent. Rent in Mining. Price of Land"
volume: 3
part: "Part VI: Transformation of Surplus-Profit into Ground-Rent"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/46-building-site-rent-rent-in-mining-price-of-land.md
---

## Summary

Extends the rent framework beyond agriculture to building sites and mines. Differential rent applies universally wherever a monopolisable natural force exists — rich mine veins, favourable building locations, famous vineyards. Building site rent is dominated by *location* (not fertility); the landlord is completely passive, contributing nothing to production while appropriating the rising social-development rent. Mining rent follows exactly the same laws as agricultural DR (best mine = DR I basis). A new category: *monopoly price rent* — where products (e.g. exceptional wine) are sold above their value because buyer willingness to pay, not production cost, determines price; this entire excess above value becomes rent. Three scenarios for price-of-land movement: (I) price rises without rent rising — via falling interest rate, or capital improvements; (II) price rises with rent — product price rise, new superior soils, or increased capital mass on existing land; (III) price rises even when agricultural product price falls — if differential rent rises due to soil exclusion, or if output increase outweighs price fall. The ratio of rent to land area is fundamentally "irrational" (surplus-value vs. square feet) yet governs all land transactions. Cited: Edward Capps (1857 Bank Acts Committee) on building speculation — profit from improved ground-rent, not from buildings. After 99-year leases, land reverts to original landlord.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Building site rent | `BuildingSiteRent` | `rent` | Location-driven differential rent; no fertility component |
| Mining rent | `MiningRent` | `rent` | Differential rent from mine quality/richness gradient |
| Monopoly price rent | `MonopolyPriceRent` | `rent` | Excess of sale price above value; determined by buyer's willingness to pay |
| Land price scenario | `LandPriceScenario` | `rent` | Records conditions under which price of land rises |
| Land price scenario kind | `LandPriceScenarioKind` | `rent` | Enum: FallingInterestRate / RentRising / ProductPriceFalling |

```go
type LandPriceScenarioKind int

const (
    LandPriceFallingInterestRate  LandPriceScenarioKind = 1 // price rises, rent unchanged
    LandPriceCapitalImprovements  LandPriceScenarioKind = 2 // price rises, rent unchanged — capital incorporated
    LandPriceRentRisesWithProduct LandPriceScenarioKind = 3 // product price rises → rent rises
    LandPriceRentRisesMoreCapital LandPriceScenarioKind = 4 // same productivity, more capital → more rent mass
    LandPriceRentRisesPriceFalls  LandPriceScenarioKind = 5 // product price falls but DR rises enough to compensate
)

type BuildingSiteRent struct {
    ID                  string `json:"id"`
    ParcelID            string `json:"parcel_id"`
    LocationGrade       int    `json:"location_grade"`       // 1 = worst location, higher = better
    AnnualRentLabourMinutes int64 `json:"annual_rent_labour_minutes"`
    LeaseTermYears      int    `json:"lease_term_years"`     // typically 99
}

type MiningRent struct {
    ID                  string `json:"id"`
    ParcelID            string `json:"parcel_id"`
    OreGrade            int    `json:"ore_grade"`            // richness of vein, 1 = worst (no differential rent)
    AnnualRentLabourMinutes int64 `json:"annual_rent_labour_minutes"`
    SurplusProfitBP     int64  `json:"surplus_profit_bp"`
}

type MonopolyPriceRent struct {
    ID                      string `json:"id"`
    ParcelID                string `json:"parcel_id"`
    ProductKind             string `json:"product_kind"`             // e.g. "burgundy_grand_cru"
    ValueLabourMinutes      int64  `json:"value_labour_minutes"`
    MonopolySalePriceLabourMinutes int64 `json:"monopoly_sale_price_labour_minutes"`
    MonopolyRentLabourMinutes int64 `json:"monopoly_rent_labour_minutes"` // sale price - value
}

type LandPriceScenario struct {
    ID                  string                `json:"id"`
    Kind                LandPriceScenarioKind `json:"kind"`
    ParcelID            string                `json:"parcel_id"`
    OldAnnualRentBP     int64                 `json:"old_annual_rent_bp"`
    NewAnnualRentBP     int64                 `json:"new_annual_rent_bp"`
    OldInterestRateBP   int64                 `json:"old_interest_rate_bp"`
    NewInterestRateBP   int64                 `json:"new_interest_rate_bp"`
    OldLandPriceBP      int64                 `json:"old_land_price_bp"`
    NewLandPriceBP      int64                 `json:"new_land_price_bp"` // (AnnualRent + IncorporatedInterest) / InterestRate
}
```

## Fixtures

**Building site** (London, Edward Capps 1857): Ground lease £300/yr; improvements allow landlord to raise to £400-450/yr; improved ground-rent = £100-150/yr. Lease 99 years → reversion to original landlord.

**Mining** (Scotland, Adam Smith): Worst coal mine — yield barely covers wages and profit, no rent; landlord cannot let it to anyone willing to pay rent. `They afford some profit to the undertaker of the work, but no rent to the landlord` → OreGrade 1, AnnualRentLabourMinutes 0; a positive rent on grade 1 → `ErrMarginalMineRent`.

**Monopoly price rent** (extraordinary wine; the chapter gives no district or figures, so these are illustrative): value 200, sold at 400 → monopoly rent = 200.

**Land price scenario** (Scenario 1, on Ch. 37's rent): £200/yr, interest rate falls 5%→4% → land price rises from £4,000 to £5,000, rent unchanged.

Seed IDs: `5eed000000000000004600` (BuildingSiteRent, London ground lease), `5eed000000000000004601` (MiningRent, Scottish coal — zero rent), `5eed000000000000004602` (MonopolyPriceRent, extraordinary wine), `5eed000000000000004603` (LandPriceScenario, falling interest rate).

## Invariants

- `MonopolyPriceRent.MonopolyRentLabourMinutes == MonopolySalePriceLabourMinutes - ValueLabourMinutes` (must be ≥ 0).
- `LandPriceScenario.NewLandPriceBP == (NewAnnualRentBP + NewIncorporatedInterestBP) × 10000 / NewInterestRateBP` (capitalised-rent formula).
- `BuildingSiteRent.LeaseTermYears` default 99 (English convention); after expiry land + buildings revert to landlord.
- `MiningRent.AnnualRentLabourMinutes == 0` for the worst (marginal) mine — same law as worst agricultural soil. `MiningRent` is differential rent only; an absolute rent on such a mine (Ch. 45) is recorded as an `AbsoluteRent`.
- `MiningRent.AnnualRentLabourMinutes > 0` requires `SurplusProfitBP > 0`: the proprietor `will wrest this surplus-profit from functioning capital in the form of rent`, so without a surplus-profit there is no differential rent. The magnitudes are not compared, because the rent is in labour-minutes and the surplus-profit in basis points.
- Building site rent is a form of differential rent: determined by location differences, not absolute site value.

## Scope

- **In**: `LandPriceScenarioKind`, `BuildingSiteRent`, `MiningRent`, `MonopolyPriceRent`, `LandPriceScenario` domain types; store CRUD; `POST /v1/rent/building-rents`, `POST /v1/rent/mining-rents`, `POST /v1/rent/monopoly-rents`, `POST /v1/rent/land-price-scenarios`, `GET /v1/rent/land-price-scenarios`; function `CapitalisedLandPrice(annualRent, interestRateBP int64) int64`; seed with London building lease, Scottish coal mine, extraordinary wine.
- **Out**: historical genesis (Ch. 47); revenue and trinity formula (Part VII).
- **Migrations**: `00091_v3_ch46_land_price_schema.sql`, `00092_v3_ch46_land_price_seed.sql`.

## Amendment: capital-simulator#631

- `BuildingSiteRent` may record `improved_annual_rent_labour_minutes`, never below the rent agreed. Capps: £300 a year made to yield £400 or £450; the seed takes £400 (720000 and 960000 LM).
- The chapter's extraordinary wine names no district and gives no figures; the 200 and 400 of the monopoly fixture are illustrative, and any "Burgundy" attribution is withdrawn.
- A land-price scenario is checked against its kind: 1, the rate falls and nothing else moves; 2, interest on incorporated capital rises; 3, rent rises with the product price; 4, rent rises with more capital; 5, rent rises as the product price falls. Both prices are computed by the server from (rent + incorporated interest) ÷ rate, and the new must exceed the old. New fields: old/new `incorporated_interest_bp`, `product_price_bp`, `capital_bp`.
- Money is in hundredths of a pound. The seed uses Ch. 37's rent: £200 is £4,000 at 5% and £5,000 at 4% (`00218`).
