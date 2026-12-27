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
    ApparentRevenue int64           `json:"apparent_revenue"` // the revenue as it appears, a "yield" of its source; capital's is after rent
    ActualSource  int64             `json:"actual_source"`    // portion of surplus-value it really represents
    IsFetishised    bool              `json:"is_fetishised"`       // true = surface appearance hides real relation
}

type TrinityFormula struct {
    ID              string `json:"id"`
    CapitalStreamID string `json:"capital_stream_id"`
    LandStreamID    string `json:"land_stream_id"`
    LabourStreamID  string `json:"labour_stream_id"`
    TotalSurplusValue int64 `json:"total_surplus_value"` // actual undivided s
    TotalApparentRevenue int64 `json:"total_apparent_revenue"`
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

**Full trinity** (new value v + s = 100: v = 80, s = 20; ground-rent 3, interest 5, profit of enterprise 12; the magnitudes are illustrative, the chapter gives none):
- `we mean average profit (equal to profit of enterprise plus interest) which is already limited by the deduction of rent from the aggregate profit (identical in mass with aggregate surplus-value); the deduction of rent is assumed` → capital stream: apparent = interest 5 + profit of enterprise 12 = 17; actual = 17 of surplus-value.
- `Profit of capital (profit of enterprise plus interest) and ground-rent are thus no more than particular components of surplus-value` → land stream: apparent = ground-rent 3; actual = 3 of surplus-value, redirected to the landlord.
- Labour stream: apparent = wages 80 (variable capital); actual = 0 of surplus-value. Wages are the price of labour-power, not of labour itself.
- `Added together, these form the sum of social surplus-value` → 17 + 3 = 20 = s; and as `three portions of total value annually produced`, 17 + 3 + 80 = 100 = v + s.
- Double count: capital 20 + land 3 + labour 80 = 103 against s = 20 → `ErrSurplusNotConserved`, whether capital's actual source is put at 17 or at 20.

Realm of necessity / freedom: if necessary labour = 3hrs, surplus-labour = 3hrs → total day = 6hrs, rate of surplus-labour = 100%. If necessary = 9hrs, surplus = 3hrs → rate = 33⅓%.

These fields hold magnitudes of value (s = 20, wages 80), not rates; #611 renamed them and their columns from `*_bp` (migrations `00177`, `00178`).

Seed IDs: `5eed000000000000004800` (TrinityFormula), `5eed000000000000004801` (RevenueStream Capital), `5eed000000000000004802` (RevenueStream Land), `5eed000000000000004803` (RevenueStream Labour), `5eed000000000000004804` (RevenueFetishForm "Capital—Interest").

## Invariants
- `TrinityFormula.TotalApparentRevenue == sum of all RevenueStream.ApparentRevenue`.
- `TrinityFormula.TotalSurplusValue == sum of all RevenueStream.ActualSource` — total surplus-value is partitioned, not created anew, by the formula. `TotalSurplusValue` is stated by the caller as the surplus-value produced, and the parts are checked against it: the parts alone cannot show whether 20 + 3 is a surplus-value of 23 or one of 20 with the rent counted twice.
- For capital and for land, `ApparentRevenue == ActualSource`: each revenue is as large as the part of surplus-value it really is.
- `TotalApparentRevenue == TotalSurplusValue + VariableCapital` — the three revenues are together the newly-created value, v + s, and no more. Capital's revenue is profit after rent. The fetish is not in the sum. It is that three parts of one value appear to arise from three independent sources, capital, land and labour. Implemented as `CheckConservation`. (Issue #403. An earlier version of this spec set capital's revenue before rent, 20, and took the overshoot 103 − 100 = rent as the measure of the fetish; the text assumes the deduction of rent.)
- Wages (`RevenueSourceLabour`) recover only the variable capital (v); they are not surplus-value.
- `RevenueStream.IsFetishised == true` for all three surface relations.

## Scope
- **In**: `RevenueSourceKind`, `RevenueStream`, `TrinityFormula`, `RevenueFetishForm` domain types; store CRUD; `POST /v1/revenue/trinity-formulas`, `GET /v1/revenue/trinity-formulas/{id}`, `GET /v1/revenue/fetish-forms`; api-gateway proxy `/v1/revenue/` → `finance-service:8085`; seed with full trinity fixture.
- **Out**: revenue component analysis (Ch. 49); distribution relations (Ch. 51).
- **Migrations**: `00095_v3_ch48_trinity_schema.sql`, `00096_v3_ch48_trinity_seed.sql`, and `00105_v3_ch48_trinity_conservation_fix.sql` (#377 — corrects the seed's rent double-count: capital stream `actual` 20→17, formula `total_surplus_value` 23→20, so Σ actual = profit 17 + rent 3 = s = 20); `00152_v3_ch48_trinity_after_rent.sql` (#403 — capital stream `apparent` 20→17, formula `total_apparent_revenue` 103→100).

## Amendment: capital-simulator#631

- `IsFetishised` is a field of `RevenueStream`, not of a `RevenueFetishForm`, and the server sets it true for every stream of a trinity; the caller's value is ignored.
- The chapter's worked figures are necessary and surplus-labour of 3 and 3 (rate 100%), then 9 and 3 (33⅓%). The 80 wages and the 20 of surplus-value split 5 / 12 / 3 are illustrative.
