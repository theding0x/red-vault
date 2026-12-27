---
chapter: "37"
title: "Chapter 37. Introduction"
volume: 3
part: "Part VI: Transformation of Surplus-Profit into Ground-Rent"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/37-introduction.md
---

## Summary

Opens Part VI by establishing the capitalist framework for analysing ground-rent. Agriculture is assumed to be dominated by the capitalist mode of production — a farmer-capitalist employs wage-labourers, rents land from a landowner, and produces commodities at their price of production. The three-class structure (capitalist/farmer, landowner, worker) is the social skeleton of the analysis. Ground-rent is the portion of surplus-value that falls to the landowner by virtue of monopoly over a portion of the earth. The chapter distinguishes absolute rent from differential rent and establishes that landed property itself creates no new value — it merely redirects already-produced surplus-value.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Land parcel | `LandParcel` | `rent` | Bounded unit of land with fertility grade and location |
| Agricultural capitalist (farmer) | `AgriculturalCapitalist` | `rent` | Leases land, employs labour, pockets average profit |
| Landowner | `Landowner` | `rent` | Holds title; receives ground-rent as part of surplus-value |
| Ground-rent | `GroundRent` | `rent` | Surplus-value portion paid to landowner; `AmountLabourMinutes int64` |
| Rent form | `RentForm` | `rent` | `int` enum distinguishing rent types |

```go
const (
    RentFormDifferential RentForm = 1
    RentFormAbsolute     RentForm = 2
    RentFormMonopoly     RentForm = 3
)

type LandParcel struct {
    ID          string     `json:"id"`
    OwnerID     string     `json:"owner_id"`
    FertilityGrade int    `json:"fertility_grade"` // 1=A (worst) … 4=D (best)
    AreaHectares   int64  `json:"area_hectares"`
    Location    string     `json:"location"`
}

type AgriculturalCapitalist struct {
    ID          string `json:"id"`
    CapitalAdvanced int64 `json:"capital_advanced"` // LabourMinutes equivalent
    LeaseParcelID string `json:"lease_parcel_id"`
}

type Landowner struct {
    ID   string `json:"id"`
    Name string `json:"name"`
}

type GroundRent struct {
    ID              string   `json:"id"`
    ParcelID        string   `json:"parcel_id"`
    CapitalistID    string   `json:"capitalist_id"`
    LandOwnerID     string   `json:"land_owner_id"`
    Form            RentForm `json:"form"`
    AmountLabourMinutes int64 `json:"amount_labour_minutes"`
    PeriodYears     int      `json:"period_years"`
}
```

## Fixtures

- `an annual ground-rent of £200` → `GroundRent.AmountLabourMinutes` 480000 at £1 = 2,400 LM. The chapter states no capital advanced and names no landlord or farm; the seeded £1,000 advance, landowner and parcel are illustrative.
- Three-class contrast: feudal serf (producer = owner = labourer) vs capitalist agriculture (farmer ≠ owner ≠ worker).
- Seed IDs: `5eed000000000000003700` (LandParcel), `5eed000000000000003701` (Landowner), `5eed000000000000003702` (AgriculturalCapitalist), `5eed000000000000003703` (GroundRent).

## Invariants

- `GroundRent.AmountLabourMinutes >= 0` — rent cannot be negative.
- `GroundRent.LandOwnerID != GroundRent.CapitalistID` — landowner and farmer are distinct (except when the same person wears both hats, which is a degenerate case the analysis explicitly sets aside).
- Rent is a deduction from surplus-value produced by the farmer's labourers — it does not arise from the land itself.

## Scope

- **In**: `LandParcel`, `AgriculturalCapitalist`, `Landowner`, `GroundRent` domain types; store CRUD; `POST /v1/rent/parcels`, `GET /v1/rent/parcels/{id}`, `POST /v1/rent/rents`, `GET /v1/rent/rents`; api-gateway proxy `/v1/rent/` → `finance-service:8085`; seed migration with named fixtures.
- **Out**: specific rent calculation algorithms (those appear in Ch. 38–47); feudal rent forms; share-cropping.
- **Migrations**: `00058_v3_ch37_rent_schema.sql`, `00059_v3_ch37_rent_seed.sql`.

## Amendment: capital-simulator#596

A ground rent may name a `money_circuit_id`. The rent (minutes, rounded up to the decimal penny) is then a deduction from the surplus-value realised in that circuit, shared with interest, the money-dealer's profit and the merchant's share. Differential and absolute rent records decompose a ground rent and are not counted again.

## Amendment: capital-simulator#631

Seed migration `00212_v3_ch37_seed_chapter_rent.sql` replaces the earlier unsourced magnitudes (a rent of one pound, an advance of two, and a named duke).
