---
chapter: "47"
title: "Chapter 47. Genesis of Capitalist Ground-Rent"
volume: 3
part: "Part VI: Transformation of Surplus-Profit into Ground-Rent"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/47-genesis-of-capitalist-ground-rent.md
---

## Summary

Traces the historical evolution of rent from pre-capitalist forms to the fully developed capitalist ground-rent. Three successive forms: (I) **Labour-rent** — the direct producer (serf) works part of the week on his own land (necessary labour) and part on the lord's land (surplus-labour); the two portions are spatially and temporally separate; coercion is direct, personal, extra-economic. (II) **Product-rent** — serf works on his own plot and delivers a portion of the product to the lord; more developed; surplus-labour is objectified in the product rather than in direct service, but remains a personal tribute. (III) **Money-rent** — the product is sold and rent paid as a money sum; the serf becomes a producer for the market; this is the crucial transitional form — it dissolves the personal bond, creates space for the peasant to accumulate, and may eventually allow purchase of the land outright or move to a capitalist lease. The transition to **capitalist ground-rent** requires: (a) separation of the producer from the land (expropriation); (b) emergence of wage-labour in agriculture; (c) generalisation of the capitalist mode of production. The chapter also analyses the *small peasant proprietor* who is simultaneously labourer, capitalist, and landowner — in this case ground-rent, profit, and wages are confused into an undifferentiated income; Ricardo's theory of rent cannot be applied here without distortion.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Rent historical form | `RentHistoricalForm` | `rent` | Which stage of rent development |
| Rent form stage | `RentFormStage` | `rent` | Enum: Labour / Product / Money / Capitalist |
| Historical rent transition | `HistoricalRentTransition` | `rent` | Movement from one form to the next; preconditions and driving forces |
| Small peasant production | `SmallPeasantProduction` | `rent` | Undifferentiated income conflating rent+profit+wages; cannot yield pure ground-rent |

```go
type RentFormStage int

const (
    RentFormLabour      RentFormStage = 1 // direct labour service on lord's land
    RentFormProduct     RentFormStage = 2 // delivery of portion of product
    RentFormMoney       RentFormStage = 3 // money payment; transitional to capitalism
    RentFormCapitalist  RentFormStage = 4 // fully developed capitalist ground-rent
)

type RentHistoricalForm struct {
    ID              string        `json:"id"`
    Stage           RentFormStage `json:"stage"`
    Name            string        `json:"name"`            // "labour-rent", "product-rent", etc.
    CoercionKind    string        `json:"coercion_kind"`   // "extra-economic", "economic", "contractual"
    SurplusForm     string        `json:"surplus_form"`    // "direct_labour", "product", "money", "surplus_profit" (stage 4)
    ExampleRegion   string        `json:"example_region"`
    ExamplePeriod   string        `json:"example_period"`
}

type HistoricalRentTransition struct {
    ID              string        `json:"id"`
    FromStage       RentFormStage `json:"from_stage"`
    ToStage         RentFormStage `json:"to_stage"`
    Preconditions   string        `json:"preconditions"`  // brief description of structural requirements
    DrivingForce    string        `json:"driving_force"`  // e.g. "market integration", "capital accumulation"
    OutcomeBranch   string        `json:"outcome_branch"` // "capitalist_tenancy" | "peasant_freehold" | ""
}

type SmallPeasantProduction struct {
    ID                      string `json:"id"`
    ParcelID                string `json:"parcel_id"`
    TotalIncomeBP           int64  `json:"total_income_bp"`
    RentComponentBP         int64  `json:"rent_component_bp"`   // analytically separated rent
    ProfitComponentBP       int64  `json:"profit_component_bp"`
    WagesComponentBP        int64  `json:"wages_component_bp"`
    IsConflated             bool   `json:"is_conflated"`        // derived: true iff the three IDs are one person
    LandownerID             string `json:"landowner_id"`
    CapitalistID            string `json:"capitalist_id"`
    LabourerID              string `json:"labourer_id"`
}
```

## Fixtures

**Labour-rent** (feudal Western Europe, ~900–1300 CE): serf works 3 days/week on lord's demesne, 3 days on own strips. Coercion = extra-economic (personal bondage). Surplus form = direct labour. ExampleRegion = "Normandy, England". ExamplePeriod = "10th–13th century".

**Product-rent** (Eastern Europe, 13th–17th CE): share of grain harvest delivered. CoercionKind = "extra-economic (diminished)". ExampleRegion = "Poland, Russia". ExamplePeriod = "14th–17th century".

**Money-rent** (England, 15th–17th CE): fixed money sum paid annually; peasant sells produce on market. DrivingForce = "market integration, urban demand". ExampleRegion = "England, France". ExamplePeriod = "15th–17th century".

**Capitalist rent** (England, 18th–19th CE): farmer-capitalist leases land, employs wage-labourers; landlord receives pure ground-rent. `it descends to a mere excess of this surplus-labour over that portion of it appropriated by the exploiting capitalist in the form of profit` → SurplusForm = "surplus_profit". ExampleRegion = "England". ExamplePeriod = "18th century onward".

**Small peasant** (France, 19th CE): peasant owns 5-acre plot; income = undifferentiated — illustrative split (Marx gives no figures) rent 3333 / profit 1667 / wages 5000 bp; one person is landowner, capitalist and labourer, so IsConflated = true.

Seed IDs: `5eed000000000000004700` (RentHistoricalForm Labour), `5eed000000000000004701` (RentHistoricalForm Product), `5eed000000000000004702` (RentHistoricalForm Money), `5eed000000000000004703` (RentHistoricalForm Capitalist), `5eed000000000000004704` (HistoricalRentTransition Labour→Product), `5eed000000000000004705` (HistoricalRentTransition Money→Capitalist), `5eed000000000000004706` (SmallPeasantProduction France), `5eed000000000000004707` (HistoricalRentTransition Money→peasant freehold).

## Invariants

- `RentHistoricalForm` stage sequence: `1 < 2 < 3 < 4` — stages are historically ordered.
- Transitions between rent forms are progressive (`FromStage < ToStage`). Money-rent (3) forks (section IV): `capitalist_tenancy` to stage 4, or `peasant_freehold` with `ToStage == 0` (no further rent form). No other transition has an `OutcomeBranch`.
- `SmallPeasantProduction.TotalIncomeBP == RentComponentBP + ProfitComponentBP + WagesComponentBP`.
- The components are basis points of total income: each >= 0 and `TotalIncomeBP == 10000`.
- `SmallPeasantProduction.IsConflated == true` iff peasant is simultaneously owner, capitalist, and labourer.
- Capitalist ground-rent (`RentFormStage == 4`) requires: landowner ≠ capitalist ≠ worker (three-class separation).
- Capitalist ground-rent (`RentFormStage == 4`) has `SurplusForm == "surplus_profit"`: it is an excess over the average profit, not a deduction from it. A payment that cuts into the average profit `does not constitute rent, but a deduction from profit` (section I); Ch. 45 says the same of the rent of the worst soil, `neither a deduction from wages nor from the average profit of capital`.

## Scope

- **In**: `RentFormStage`, `RentHistoricalForm`, `HistoricalRentTransition`, `SmallPeasantProduction` domain types; store CRUD; `GET /v1/rent/historical-forms`, `GET /v1/rent/historical-transitions`, `POST /v1/rent/small-peasant-productions`; seed with four rent stages, three transitions, and French peasant example; update `docs/architecture.md` Part VI row to `Done`.
- **Out**: Part VII revenue analysis (Ch. 48–52).
- **Migrations**: `00093_v3_ch47_rent_genesis_schema.sql`, `00094_v3_ch47_rent_genesis_seed.sql`, `00153_v3_ch47_rent_surplus_profit.sql` (#624 — the seeded capitalist stage's `surplus_form` from `profit_deduction` to `surplus_profit`), `00185_v3_ch47_outcome_branch_money_rent_only.sql`, `00186_v3_ch47_seed_peasant_freehold.sql`, `00187_v3_ch47_small_peasant_parties.sql`.
