---
chapter: "51"
title: "Chapter 51. Distribution Relations and Production Relations"
volume: 3
part: "Part VII: Revenues and Their Sources"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/51-distribution-relations-and-production-relations.md
---

## Summary

Establishes the dialectical identity of distribution and production relations: distribution relations are not a separate sphere that mediates between production and consumption, but are the "other side" of production relations and share their historically transitory character. The bourgeois view treats distribution as adjustable/improvable while treating production relations (private ownership, wage-labour) as natural and eternal — this is the core error. Marx distinguishes two senses of "distribution": (1) distribution of the conditions of production (ownership of capital, land, labour-power) — this is the *premise* of production; (2) distribution of the product among wages, profit, rent — this is the *result* of production. The former is what primitive accumulation established; the latter flows automatically from it. Capitalist production has two distinctive features: (1) products are commodities — labour-power itself is sold as a commodity; (2) surplus-value is the direct aim of production — profit drives investment decisions, regulates the distribution of capital among spheres, and shapes the development of productive forces. Distribution relations (wages, profit, rent) are expressions of specific production relations; they change as those production relations change. A crisis occurs when the development of productive forces contradicts the existing social form (production relations). This contradiction is what signals the historical limit of the capitalist mode of production.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Distribution relation | `DistributionRelation` | `revenue` | A specific form (wages/profit/rent) with its production-relation basis |
| Production relation basis | `ProductionRelationBasis` | `revenue` | The underlying social form that determines the distribution relation |
| Historical transience record | `HistoricalTransience` | `revenue` | Documents that a distribution form is historically specific, not natural |
| Productive-forces contradiction | `ProductiveForceContradiction` | `revenue` | Tension between productive forces and social form → crisis/transition |

```go
type ProductionRelationBasis struct {
    ID              string `json:"id"`
    Name            string `json:"name"`            // e.g. "wage-labour", "capital", "landed_property"
    CharacteristicFeature string `json:"characteristic_feature"` // e.g. "labour-power sold as commodity"
    IsHistoricallySpecific bool  `json:"is_historically_specific"` // always true under capitalism
}

type DistributionRelation struct {
    ID                     string `json:"id"`
    Form                   string `json:"form"`               // "wages", "profit", "rent"
    ProductionBasisID      string `json:"production_basis_id"`
    ApparentCharacter      string `json:"apparent_character"` // what it looks like (natural, eternal)
    RealCharacter          string `json:"real_character"`     // historically determined, transitory
    CorrespondsToSurplusForm string `json:"corresponds_to_surplus_form"` // v, s(profit), s(rent)
}

type HistoricalTransience struct {
    ID                  string `json:"id"`
    DistributionFormID  string `json:"distribution_form_id"`
    ModeOfProduction    string `json:"mode_of_production"` // e.g. "capitalist"
    Precondition        string `json:"precondition"`       // e.g. "expropriation of direct producers"
    SucceedingForm      string `json:"succeeding_form"`    // what replaces it when conditions change
}

type ProductiveForceContradiction struct {
    ID                    string `json:"id"`
    ProductiveForce       string `json:"productive_force"`   // e.g. "socialised large-scale industry"
    SocialForm            string `json:"social_form"`        // e.g. "private ownership of means of production"
    ContradictionNature   string `json:"contradiction_nature"`
    CrisisSignal          string `json:"crisis_signal"`      // symptom of the contradiction
}
```

## Fixtures

**Wages**: Form="wages", ProductionBasis="wage-labour" (labour-power sold as commodity). RealCharacter="price of labour-power; historically specific to capitalism; disappears with wage-labour". CorrespondsToSurplusForm="v".

**Profit**: Form="profit", ProductionBasis="capital" (means of production confronting workers as an alien power). RealCharacter="portion of surplus-value falling to capitalist; regulates investment distribution; historically specific". CorrespondsToSurplusForm="s(profit)".

**Ground-rent**: Form="rent", ProductionBasis="landed_property" (monopoly of earth). RealCharacter="portion of surplus-value transferred to landlord by barrier to free capital investment; historically specific". CorrespondsToSurplusForm="s(rent)".

**Productive-forces contradiction**: ProductiveForce="steam-powered social production, credit system, joint-stock companies". SocialForm="private property, anarchy of market, wage-labour". CrisisSignal="the depth and breadth of the contradictions between the distribution relations, with their production relations, and the productive forces". The chapter: `The moment of arrival of such a crisis is disclosed by the depth and breadth attained by the contradictions and antagonisms between the distribution relations`; it names no commercial crises or dates (#611).

Seed IDs: `5eed000000000000005100` (ProductionRelationBasis wage-labour), `5eed000000000000005101` (DistributionRelation wages), `5eed000000000000005102` (DistributionRelation profit), `5eed000000000000005103` (DistributionRelation rent), `5eed000000000000005104` (HistoricalTransience wages→post-capitalist), `5eed000000000000005105` (ProductiveForceContradiction).

## Invariants

- `DistributionRelation.IsHistoricallySpecific == true` for all capitalist distribution forms.
- `DistributionRelation.ProductionBasisID` must reference an existing `ProductionRelationBasis` — distribution always has a production relation as its basis.
- `ProductiveForceContradiction` has no negative surplus-value: the contradiction is social-form vs. productive capacity, not a value calculation.
- Distribution forms (wages/profit/rent) partition the new value (v+s); together they equal the annual new value — no double-counting with constant capital.

## Scope

- **In**: `ProductionRelationBasis`, `DistributionRelation`, `HistoricalTransience`, `ProductiveForceContradiction` domain types; store CRUD; `GET /v1/revenue/distribution-relations`, `GET /v1/revenue/production-bases`, `POST /v1/revenue/productive-force-contradictions`; seed with three distribution forms and crisis fixture.
- **Out**: three-class structure (Ch. 52).
- **Migrations**: `00086_v3_ch51_distribution_relations_schema.sql`, `00087_v3_ch51_distribution_relations_seed.sql`.
