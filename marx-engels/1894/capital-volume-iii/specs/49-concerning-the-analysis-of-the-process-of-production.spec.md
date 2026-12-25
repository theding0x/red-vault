---
chapter: "49"
title: "Chapter 49. Concerning the Analysis of the Process of Production"
volume: 3
part: "Part VII: Revenues and Their Sources"
status: pending
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/49-concerning-the-analysis-of-the-process-of-production.md
---

## Summary

Analyses the value composition of the annual product and demolishes Adam Smith's "adding-up" doctrine. The value of any commodity = c + v + s (constant capital transferred, variable capital reproduced, surplus-value newly created). Only v + s constitute newly created value; c is transferred from previously produced means of production. The total surplus-value (s) is the limit from which profit (profit of enterprise + interest) and rent are deducted — they cannot together exceed s. Smith's error: he resolves the entire commodity value into wages + profit + rent, omitting c — as if constant capital needed no replacement. Marx shows that at the level of the total social capital this is impossible: the constant capital of Department I (means of production) must be reproduced, not consumed as revenue. A portion of the annual product must always return to production, not be distributed as wages/profit/rent. The chapter also treats the "annual product" abstraction — ignoring individual prices of production vs. value since they cancel out at the social aggregate level. Introduces the "constituent parts of social annual product" framework that underpins reproduction scheme analysis.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Annual value composition | `AnnualValueComposition` | `revenue` | c + v + s breakdown for the total social product |
| Revenue limit | `RevenueLimit` | `revenue` | Maximum distributable revenue = v + s; c must be reproduced, not consumed |
| Smith's error record | `SmithsAddingUpError` | `revenue` | Documents the omission of constant capital from price resolution |
| Surplus-value partition | `SurplusValuePartition` | `revenue` | Division of s into profit (enterprise+interest) and rent |

```go
type AnnualValueComposition struct {
    ID                        string `json:"id"`
    ConstantCapitalLabourMinutes int64 `json:"constant_capital_labour_minutes"` // c: transferred
    VariableCapitalLabourMinutes int64 `json:"variable_capital_labour_minutes"` // v: reproduced as wages
    SurplusValueLabourMinutes  int64  `json:"surplus_value_labour_minutes"`     // s: newly created
    TotalValueLabourMinutes    int64  `json:"total_value_labour_minutes"`       // c+v+s
    NewValueLabourMinutes      int64  `json:"new_value_labour_minutes"`         // v+s only
}

type RevenueLimit struct {
    ID                      string `json:"id"`
    CompositionID           string `json:"composition_id"`
    MaxDistributableRevenueLM int64 `json:"max_distributable_revenue_lm"` // = v + s
    ConstantCapitalReplacement int64 `json:"constant_capital_replacement"` // must be reproduced
}

type SurplusValuePartition struct {
    ID                   string `json:"id"`
    CompositionID        string `json:"composition_id"`
    TotalSurplusValueLM  int64  `json:"total_surplus_value_lm"`     // s
    ProfitEnterpriseLM   int64  `json:"profit_enterprise_lm"`
    InterestLM           int64  `json:"interest_lm"`
    GroundRentLM         int64  `json:"ground_rent_lm"`
    ResidualSurplusLM    int64  `json:"residual_surplus_lm"`       // any uncaptured surplus
}
```

## Fixtures

Aggregate annual social capital: c=6000, v=1500, s=1500. Total value=9000. New value=3000 (v+s). Revenue limit = 3000. Constant capital 6000 must be reproduced entirely; 3000 distributable as wages (1500) + profit+rent (1500).

Surplus-value partition (illustrative; Marx gives no split): s=1500 → profit of enterprise=900, interest=300, ground-rent=300. Total = 1500 ✓.

Smith's error: resolves 9000 into wages+profit+rent without accounting for c=6000 replacement → error of 6000.

Seed IDs: `5eed000000000000004900` (AnnualValueComposition), `5eed000000000000004901` (RevenueLimit), `5eed000000000000004902` (SurplusValuePartition).

## Invariants

- `AnnualValueComposition.TotalValueLabourMinutes == ConstantCapitalLabourMinutes + VariableCapitalLabourMinutes + SurplusValueLabourMinutes`.
- `AnnualValueComposition.NewValueLabourMinutes == VariableCapitalLabourMinutes + SurplusValueLabourMinutes`.
- `RevenueLimit.MaxDistributableRevenueLM == composition.NewValueLabourMinutes`.
- `SurplusValuePartition.TotalSurplusValueLM == ProfitEnterpriseLM + InterestLM + GroundRentLM + ResidualSurplusLM`.
- `SurplusValuePartition.TotalSurplusValueLM <= AnnualValueComposition.SurplusValueLabourMinutes`.
- Constant capital cannot be consumed as revenue — `ConstantCapitalReplacement` must equal `ConstantCapitalLabourMinutes`.

## Scope

- **In**: `AnnualValueComposition`, `RevenueLimit`, `SurplusValuePartition` domain types; store CRUD; `POST /v1/revenue/annual-compositions`, `GET /v1/revenue/annual-compositions/{id}`, `POST /v1/revenue/surplus-partitions`; function `ValidateRevenueLimit(comp AnnualValueComposition, partition SurplusValuePartition) error`; seed with 6000/1500/1500 example.
- **Out**: competition illusions (Ch. 50); distribution relations (Ch. 51).
- **Migrations**: `00082_v3_ch49_revenue_composition_schema.sql`, `00083_v3_ch49_revenue_composition_seed.sql`.
