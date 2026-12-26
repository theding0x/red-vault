---
chapter: "52"
title: "Chapter 52. Classes"
volume: 3
part: "Part VII: Revenues and Their Sources"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/52-classes.md
---

## Summary

The final, incomplete chapter of *Capital* — the manuscript breaks off after two manuscript pages. Marx identifies the three great classes of modern capitalist society: **wage-labourers** (source: wages), **capitalists** (source: profit), **landowners** (source: ground-rent). England is the most "classically developed" case, yet even there intermediate strata blur the lines. The law of capitalist development: ever-greater concentration of means of production, separation of labour from those means (expropriation), consolidation of landed property into its capitalist form. This tendency polarises society toward the three pure class positions. Marx poses the defining question: **What constitutes a class?** — not merely identical source of income (physicians and officials both have defined income sources but do not constitute separate classes in Marx's sense). The manuscript then breaks off. The answer was never written: a class is defined by a shared *relation to the means of production*, not by the form of income alone. The chapter is both a summary of the whole of Volume III and a pointer to the unfinished class theory of Volume IV (Theories of Surplus-Value).

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Social class | `SocialClass` | `revenue` | One of the three great classes; defined by relation to means of production |
| Class income source | `ClassIncomeSource` | `revenue` | The specific form of revenue that flows to the class |
| Class tendency | `ClassTendency` | `revenue` | Observed direction of capitalist development for each class |
| Class ambiguity | `ClassAmbiguity` | `revenue` | Records the intermediate strata that blur class lines |

```go
type SocialClass struct {
    ID              string `json:"id"`
    Name            string `json:"name"`               // "wage-labourers", "capitalists", "landowners"
    RelationToMeansOfProduction string `json:"relation_to_means_of_production"` // the defining relation
    PrimaryRevenueForm string `json:"primary_revenue_form"` // "wages", "profit", "rent"
    HistoricalPrecondition string `json:"historical_precondition"` // e.g. "separation from land"
}

type ClassIncomeSource struct {
    ID          string `json:"id"`
    ClassID     string `json:"class_id"`
    RevenueForm string `json:"revenue_form"` // "wages", "profit", "rent"
    SurplusValueComponentBP int64 `json:"surplus_value_component_bp"` // 0 for wages (v), >0 for profit/rent (s)
}

type ClassTendency struct {
    ID          string `json:"id"`
    ClassID     string `json:"class_id"`
    Description string `json:"description"` // e.g. "proletarianisation of middle peasants"
    Direction   string `json:"direction"`   // "concentration", "dissolution", "expansion"
}

type ClassAmbiguity struct {
    ID              string `json:"id"`
    IntermediateGroup string `json:"intermediate_group"` // e.g. "small peasants", "middle classes", "officials"
    IncomeSource    string `json:"income_source"`
    WhyNotAClass    string `json:"why_not_a_class"` // Marx's answer (unanswered in manuscript)
}
```

## Fixtures

**Wage-labourers**: RelationToMeansOfProduction="separated from means of production; sell labour-power as commodity". PrimaryRevenueForm="wages". HistoricalPrecondition="primitive accumulation — expropriation of peasants from land".

**Capitalists**: RelationToMeansOfProduction="own means of production as capital confronting living labour". PrimaryRevenueForm="profit". HistoricalPrecondition="accumulation of money capital; concentration of means of production".

**Landowners**: RelationToMeansOfProduction="monopoly ownership of the earth; collect tribute without producing". PrimaryRevenueForm="rent". HistoricalPrecondition="private ownership of land historically established".

**Class tendency**: Wage-labourers — Direction="expansion" (more workers expropriated). Capitalists — Direction="concentration" (fewer, larger). Landowners — Direction="subordination to capital" (land takes capitalist form).

**Class ambiguity** (Ch. 52 fragment): physicians and officials — "IntermediateGroup=officials, IncomeSource=salary, WhyNotAClass=manuscript_breaks_off".

Seed IDs: `5eed000000000000005200` (SocialClass wage-labourers), `5eed000000000000005201` (SocialClass capitalists), `5eed000000000000005202` (SocialClass landowners), `5eed000000000000005203` (ClassTendency concentration), `5eed000000000000005204` (ClassAmbiguity officials), `5eed000000000000005205` (ClassIncomeSource wages).

## Invariants

- Three and only three `SocialClass` records for the pure class positions.
- `ClassIncomeSource.SurplusValueComponentBP == 0` for wages (wage-labourers receive v, not s).
- `ClassIncomeSource.SurplusValueComponentBP > 0` for capitalists and landowners (their revenues are portions of s).
- `ClassTendency.Direction` ∈ {"expansion", "concentration", "dissolution", "subordination"}.
- `ClassAmbiguity.WhyNotAClass` records the unanswered question — seeded with "manuscript_breaks_off" to mark incompleteness faithfully.
- Together the three class income sources partition v + s: wages = v; profit + rent = s.
- `ValidateClassPartition` requires exactly one source each of wages, profit and rent. The wages magnitude is not recorded, so `wages = v` is stated, not checked. The stores validate each income source and tendency direction on write (#611); the partition itself is checked by no endpoint, since none writes sources or records s.

## Scope

- **In**: `SocialClass`, `ClassIncomeSource`, `ClassTendency`, `ClassAmbiguity` domain types; store CRUD; `GET /v1/revenue/classes`, `GET /v1/revenue/classes/{id}`, `GET /v1/revenue/class-ambiguities`; seed with three classes, three income sources, tendencies, and the officials ambiguity; update `docs/architecture.md` Part VII row and Vol. III registry rows to `Done`.
- **Out**: nothing — this is the final chapter of Capital Volume III.
- **Migrations**: `00088_v3_ch52_classes_schema.sql`, `00089_v3_ch52_classes_seed.sql`.
