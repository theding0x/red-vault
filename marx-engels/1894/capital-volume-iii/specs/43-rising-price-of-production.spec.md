---
chapter: "43"
title: "Chapter 43. Differential Rent II — Third Case: Rising Price of Production"
volume: 3
part: "Part VI: Transformation of Surplus-Profit into Ground-Rent"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/43-rising-price-of-production.md
---

## Summary

Engels-completed chapter (the manuscript contained only the title). Price of production rises when additional capital invested in any soil requires a price above the existing regulating price to yield at least average profit — either because productivity of subsequent investments decreases below soil-A level, or because a new inferior soil (a) must be brought under cultivation. Two eventualities: (A) soil A remains rentless and regulates, requiring decreased productivity of the first investment; (B) inferior soil `a` enters, soil A yields rent. Engels presents Tables VII–XXIV across 13 cases and subcases spanning Ch. 41–43. General law (Engels): in 10 out of 13 cases total rent either doubles or more than doubles when capital is doubled; it stays the same only when the lowest soil is excluded and the next grade becomes the rentless regulator. Absolute conclusion: the more capital invested in land, the more immense the tribute paid to big landlords — accounting for the "amazing vitality" of the landed aristocracy. The chapter closes with an analytical outline (§A/B/C/D) for the full rent analysis and three numbered conclusions about the behaviour of surplus-profit under successive investments.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Rising-price variant | `RisingPriceVariant` | `rent` | Enum for two eventualities × productivity sub-variants |
| Rising-price DR II outcome | `RisingPriceDR2Outcome` | `rent` | Tabulated results: total rent, per-acre rent, output, capital |
| Rent sequence | `RentSequence` | `rent` | Arithmetic progression of rents across soil grades (n, n+m, n+2m, n+3m …) |
| Engels table entry | `EngelsTableEntry` | `rent` | One row from Tables XI–XXIV; soil grade, yield in bushels, rent in shillings |

```go
type RisingPriceVariant int

const (
    RisingPriceEventualityA_Variant1 RisingPriceVariant = 1 // A regulates, constant productivity 2nd investment
    RisingPriceEventualityA_Variant2 RisingPriceVariant = 2 // A regulates, falling productivity 2nd investment
    RisingPriceEventualityB_Variant1 RisingPriceVariant = 3 // Inferior soil 'a' regulates, constant productivity
    RisingPriceEventualityB_Variant2 RisingPriceVariant = 4 // Inferior soil 'a' regulates, falling productivity
    RisingPriceEventualityB_Variant3 RisingPriceVariant = 5 // Inferior soil 'a' regulates, rising productivity
    RisingPriceEventualityAVariant3 RisingPriceVariant = 6 // A regulates, rising productivity on 2nd investment
)

type RisingPriceDR2Outcome struct {
    ID                   string             `json:"id"`
    Variant              RisingPriceVariant `json:"variant"`
    TotalCapitalShillings int64             `json:"total_capital_shillings"`
    TotalRentPence       int64              `json:"total_rent_pence"`
    TotalOutputBushels   int64              `json:"total_output_bushels"`
    PricePerBushelPence   int64            `json:"price_per_bushel_pence"` // 12 to the shilling, since 7½s is not whole
}

type RentSequence struct {
    ID          string `json:"id"`
    BaseRent    int64  `json:"base_rent"`    // rent from A (= n, in labour-minutes)
    Increment   int64  `json:"increment"`    // m — added per grade
    NumGrades   int    `json:"num_grades"`   // total soils in sequence
}

type EngelsTableEntry struct {
    ID              string `json:"id"`
    TableNumber     int    `json:"table_number"` // XI–XXIV
    SoilGradeLabel  string `json:"soil_grade_label"` // "A", "B", "C", "D", "E", "a"
    OutputBushels   int64  `json:"output_bushels"`
    RentPence       int64  `json:"rent_pence"`
    CapitalShillings int64 `json:"capital_shillings"`
}
```

## Fixtures

Engels's Table XI (baseline, 5 soils, first capital 50s each):

| Soil | Yield (bu) | Price of prod. (s/bu) | Rent (s) |
|------|------------|----------------------|----------|
| A    | 10         | 6                    | 0        |
| B    | 12         | 6                    | 12       |
| C    | 14         | 6                    | 24       |
| D    | 16         | 6                    | 36       |
| E    | 18         | 6                    | 48       |

Total rental = 120 shillings. Regulating price = 6s/bushel.

Five cases where total rent doubles (Table XII, XVIII, XIX, XX, XXI); four where it more-than-doubles (Tables XV, XXII, XXIII, XXIV); one where it rises but not double (Table XIV); three where it stays the same (Tables XIII, XVI, XVII).

Eventuality B: Inferior soil `a` enters and regulates; A yields rent n, B yields n+m, etc. RentSequence: n:n+m:n+2m:n+3m.

Table XXII (Eventuality B, Variant 1: second 50s on every soil, same productivity as the first). `Table XXII, rent = 15 × 30 = 450 shillings` → n = m = 30s. The vault text has lost the table itself, so its rows are worked out from that sum: price of production per acre 2 × 60 = 120s; A yields 20 bu and rent 30s, so the price is (120 + 30) ÷ 20 = 7½s, and a yields 120 ÷ 7½ = 16 bu.

| Soil | Capital (s) | Yield (bu) | Price (s/bu) | Rent (s) |
|------|-------------|------------|--------------|----------|
| a    | 100         | 16         | 7½           | 0        |
| A    | 100         | 20         | 7½           | 30       |
| B    | 100         | 24         | 7½           | 60       |
| C    | 100         | 28         | 7½           | 90       |
| D    | 100         | 32         | 7½           | 120      |
| E    | 100         | 36         | 7½           | 150      |

→ RisingPriceDR2Outcome{Variant 3, capital 600s, rent 450s, output 156 bu, price 90d}. The price has risen from 72d (6s).

Seed IDs: `5eed000000000000004300`–`4304` (Table XI entries A to E), `5eed000000000000004305` (RentSequence Table XI), `5eed000000000000004306` (RisingPriceDR2Outcome Eventuality B Variant 1, Table XXII).

## Invariants

- `RentSequence`: rent at grade g = BaseRent + (g-1) × Increment; rent is never determined by absolute yield but by yield *differences* from the rentless regulating soil.
- `TotalRentPence` ≥ original rental for all cases except when the poorest soil is excluded (A/B ejected → their positive rents vanish).
- In the fixture (not checked on input, since other prices need not be whole pence): proceeds (output × price) == price of production (capital + 20%) + rent; Table XXII: 156 × 7½ = 1170 = 720 + 450.
- `EngelsTableEntry` with `SoilGradeLabel == "A"` and no inferior soil: `RentPence == 0`.
- Compensation: in cases where price rises, money-rent × output is constant (price and quantity are inversely proportional when productivity decreases at the same rate).

## Scope

- **In**: `RisingPriceVariant`, `RisingPriceDR2Outcome`, `RentSequence`, `EngelsTableEntry` domain types; store CRUD; `POST /v1/rent/rising-price-outcomes`, `GET /v1/rent/engels-tables`; function `ComputeRentSequence(baseRent, increment int64, numGrades int) []int64`; seed with Table XI and the totals of Table XXII.
- **Out**: absolute rent (Ch. 45); price of land (Ch. 46).
- **Migrations**: `00085_v3_ch43_dr2_rising_schema.sql`, `00086_v3_ch43_dr2_rising_seed.sql`, `00156_v3_ch43_dr2_table_xxii.sql` (#625).

## Amendment: capital-simulator#631

- A third variant under eventuality A (rising productivity of the second investment) is `RisingPriceEventualityAVariant3 = 6`. This is an inference: the text promises all three variants and names Tables XIX–XXI, but sets out only two subheads under A.
- Rent is kept in pence, 12 to the shilling (`total_rent_pence`, `rent_pence`), since Table XXIV sums to 581¼s. Migration `00215` converts the stored figures.
- `ComputeRisingPriceRents(soils, regulatingLabel, pricePence)`: rent = (output − the regulator's output for the same capital) × price. An outcome may send `soils`, from which the totals are derived; stated totals must agree. The regulator is `A` under eventuality A and `a` under B.
