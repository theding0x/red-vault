---
chapter: "48"
title: Chapter 48. The Trinity Formula
volume: 3
part: "Part VII: Revenues and Their Sources"
status: done
primary_service: finance-service
text_path: marx-engels/1894/capital-volume-iii/texts/48-the-trinity-formula.md
---

## Summary

Opens Part VII with a critique of the ideological synthesis of all bourgeois economics: the Trinity Formula — **Capital → Interest (profit of enterprise + interest), Land → Ground-rent, Labour → Wages**. This formula appears to identify three independent, co-ordinate sources of social wealth, each naturally yielding its specific revenue. Marx shows each term is a "prima facie impossible combination": land has no value yet is paired with rent (use-value vs. exchange-value); capital-interest makes value produce more value (£100 = £110); labour-wages is irrational because labour is the substance of value, not a commodity distinct from labour-power. The real relationship: capital pumps surplus-labour from workers → all surplus-value (profit + interest + rent) derives from this extraction alone. Landed property and wage-labour do not independently generate value; they only claim portions of already-produced surplus-value. The mystification deepens historically as surplus-value transforms: s → profit → average profit → profit of enterprise + interest, with rent added as a further "independent" deduction. Classical economics partially dissolves the illusion (reducing rent and interest to surplus-value), but remains trapped within bourgeois categories. The famous §III passage: freedom begins beyond the realm of material necessity; shortening the working day is the basic prerequisite. The chapter contains two manuscript breaks (§II and §III break off mid-sentence).

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---|---|---|---|
| Trinity formula | `TrinityFormula` | `revenue` | The ideological surface: three sources and three revenues |
| Revenue stream | `RevenueStream` | `revenue` | One branch of the formula: source → revenue |
| Revenue source kind | `RevenueSourceKind` | `revenue` | Enum: Capital / Land / Labour |
| Fetish form | `RevenueFetishForm` | `revenue` | The mystified appearance; contrasted with real underlying relation |

```go
type RevenueSourceKind int

const (
    RevenueSourceCapital RevenueSourceKind = 1 // yields interest (profit of enterprise + interest)
    RevenueSourceLand    RevenueSourceKind = 2 // yields ground-rent
    RevenueSourceLabour  RevenueSourceKind = 3 // yields wages
)

type RevenueStream struct {
    ID              string            `json:"id"`
    Source          RevenueSourceKind `json:"source"`
    ApparentRevenueBP int64           `json:"apparent_revenue_bp"` // the fetishized "yield"
    ActualSourceBP  int64             `json:"actual_source_bp"`    // portion of surplus-value it really represents
    IsFetishised    bool              `json:"is_fetishised"`       // true = surface appearance hides real relation
}

type TrinityFormula struct {
    ID              string `json:"id"`
    CapitalStreamID string `json:"capital_stream_id"`
    LandStreamID    string `json:"land_stream_id"`
    LabourStreamID  string `json:"labour_stream_id"`
    TotalSurplusValueBP int64 `json:"total_surplus_value_bp"` // actual undivided s
    TotalApparentRevenueBP int64 `json:"total_apparent_revenue_bp"`
}

type RevenueFetishForm struct {
    ID              string            `json:"id"`
    Source          RevenueSourceKind `json:"source"`
    SurfaceFormula  string            `json:"surface_formula"`  // e.g. "Capital — Interest"
    RealRelation    string            `json:"real_relation"`    // e.g. "Capital extracts surplus-labour from wage-workers"
    MystificationKind string          `json:"mystification_kind"` // e.g. "incommensurable magnitudes", "value = value+increment"
}
```

## Fixtures

**Full trinity** (100 invested, 20% average profit, 5% interest rate, remaining 15% profit of enterprise, ground-rent = 3%):
- Capital stream: apparent = interest 5% + profit of enterprise 15% = 20%; actual = surplus-value (labour extraction).
- Land stream: apparent = ground-rent 3% deducted from profit; actual = portion of surplus-value redirected to landlord.
- Labour stream: apparent = wages 80 (variable capital); actual = price of labour-power, not of labour itself.

Realm of necessity / freedom: if necessary labour = 3hrs, surplus-labour = 3hrs → total day = 6hrs, rate of surplus-labour = 100%. If necessary = 9hrs, surplus = 3hrs → rate = 33⅓%.

Seed IDs: `5eed000000000000004800` (TrinityFormula), `5eed000000000000004801` (RevenueStream Capital), `5eed000000000000004802` (RevenueStream Land), `5eed000000000000004803` (RevenueStream Labour), `5eed000000000000004804` (RevenueFetishForm "Capital—Interest").

## Invariants
- `TrinityFormula.TotalApparentRevenueBP == sum of all RevenueStream.ApparentRevenueBP`.
- `TrinityFormula.TotalSurplusValueBP == sum of all RevenueStream.ActualSourceBP` — total surplus-value is partitioned, not created anew, by the formula.
- `TotalApparentRevenueBP - (TotalSurplusValueBP + VariableCapitalBP) == RentBP` — the apparent revenues **overshoot** newly-created value (v + s) by exactly the ground-rent. Capital's apparent yield is shown pre-rent (the full average profit, 20) and ground-rent (3) appears again as land's "independent" income, so the same rent is counted twice; the overshoot is the *measure of that fetish*, not extra value. Implemented as `CheckConservation`: `FetishOvershoot == Rent`. (The earlier reading `apparent <= v + s` is the one the fetish is designed to violate; it held only while the seed double-counted s as 23 — corrected to 20 by migration `00105` / #377. Reconciled per issue #403.)
- Wages (`RevenueSourceLabour`) recover only the variable capital (v); they are not surplus-value.
- `RevenueFetishForm.IsFetishised == true` for all three surface relations.

## Scope
- **In**: `RevenueSourceKind`, `RevenueStream`, `TrinityFormula`, `RevenueFetishForm` domain types; store CRUD; `POST /v1/revenue/trinity-formulas`, `GET /v1/revenue/trinity-formulas/{id}`, `GET /v1/revenue/fetish-forms`; api-gateway proxy `/v1/revenue/` → `finance-service:8085`; seed with full trinity fixture.
- **Out**: revenue component analysis (Ch. 49); distribution relations (Ch. 51).
- **Migrations**: `00095_v3_ch48_trinity_schema.sql`, `00096_v3_ch48_trinity_seed.sql`, and `00105_v3_ch48_trinity_conservation_fix.sql` (#377 — corrects the seed's rent double-count: capital stream `actual` 20→17, formula `total_surplus_value_bp` 23→20, so Σ actual = profit 17 + rent 3 = s = 20).