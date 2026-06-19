---
volume: 2
chapter: 21
title: Accumulation and Reproduction on an Extended Scale
status: proposed
primary_service: simulation-engine
text: "[[21-accumulation-and-reproduction-on-an-extended-scale]]"
---

## Concepts → types

This is the final chapter of Vol. II and the bridge to Vol. III. Marx extends Ch. 20's simple-reproduction scheme to **EXTENDED REPRODUCTION (accumulation)**: a fraction of Department I's surplus is reinvested as additional MP and L (Δc + Δv), and Department II must produce the additional consumption goods needed for the new workers hired. The extended-reproduction equation: **I(v + Δv + s_consumed) == II(c + Δc)**.

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Extended reproduction scheme (the keystone aggregate) | `ExtendedReproductionScheme` | type | `reproduction` (simulation-engine, extending Ch. 20) | `ExtendedReproductionSchemeID`, `Period`, `DepartmentI DepartmentalCapitalID`, `DepartmentII DepartmentalCapitalID`, `IsBalanced bool` (= the extended equation holds), `AccumulationRate AccumulationRate`. |
| Extended scheme identity | `ExtendedReproductionSchemeID` | type | `reproduction` | `type ExtendedReproductionSchemeID string`; 96-bit hex. |
| Accumulation rate (the fraction of s reinvested) | `AccumulationRate` | type | `reproduction` | `Department CapitalDepartment`, `BasisPoints int64` (= 10000 × capitalised_s / total_s). Department I and Department II may have different rates. Marx typically uses 50% for Department I and a derived rate for Department II. |
| Reinvestment of surplus (one accumulation step) | `Reinvestment` | type | `reproduction` | `ExtendedReproductionSchemeID`, `Department CapitalDepartment`, `Period`, `DeltaConstantPence Pence` (Δc), `DeltaVariablePence Pence` (Δv), `ConsumedSurplusPence Pence` (the part of s NOT reinvested, spent as revenue). `Δc + Δv + ConsumedSurplusPence == DepartmentalCapital.SurplusPence`. |
| Sequence of accumulation snapshots (year-over-year growth) | `MultiPeriodScheme` | type | `reproduction` | `MultiPeriodSchemeID`, `Periods []ExtendedReproductionSchemeID` (one per cycle), `OriginalPeriod time.Time`, `LengthCycles int64`. For visualising the multi-year growth trajectory. |
| Composition shift (the growth of c relative to v over cycles) | `CompositionShift` | type | `reproduction` | `MultiPeriodSchemeID`, `Cycle int64`, `OrganicCompositionBasisPoints int64` (= 10000 × c / v). Marx flags that extended reproduction tends to raise the social organic composition. |
| Money supply requirement for extended reproduction | `ExtendedMoneyRequirement` | type | `reproduction` | `ExtendedReproductionSchemeID`, `BaseMoneyPence Pence` (the Ch. 18 simple-reproduction money-stock), `AdditionalMoneyPence Pence` (needed to circulate the enlarged commodity-mass), `TotalRequirementPence Pence`. |
| Department-I-leads asymmetry | `DepartmentIGrowthLead` | type | `reproduction` | `MultiPeriodSchemeID`, `Cycle int64`, `DeptIGrowthBasisPoints int64`, `DeptIIGrowthBasisPoints int64`. Marx is explicit that Department I must grow faster than Department II to sustain the higher organic composition. |
| Extended-reproduction store contract | `ExtendedReproductionStore` | type | `store` (simulation-engine, extending Ch. 20) | Interface: `CreateScheme` / `RecordReinvestment` / `Tick` / `CreateMultiPeriodScheme` / `RecordCompositionShift` / `ComputeMoneyRequirement` / `RecordGrowthLead` |

## Fixtures

- **§ (Marx's canonical extended-reproduction scheme — first year)** *"In our illustration, Department I has 4000c + 1000v + 1000s = 6000; Department II has 1500c + 750v + 750s = 3000."* (Marx's modified Ch. 21 fixture, different from Ch. 20's) → Initial `ExtendedReproductionScheme` fixture:
  - `DepartmentalCapital{Department: DepartmentI, ConstantPence: 400000, VariablePence: 100000, SurplusPence: 100000}`.
  - `DepartmentalCapital{Department: DepartmentII, ConstantPence: 150000, VariablePence: 75000, SurplusPence: 75000}`.
  - This is INTENTIONALLY mis-balanced for simple reproduction: `I(v+s) = 200000 > II(c) = 150000`. The excess `50000` from Department I is what enables ACCUMULATION.

- **§ (the accumulation split, Marx's year-1 worked numbers)** Department I's 1000 surplus splits: 500 consumed (revenue), 500 capitalised. Of the 500 capitalised: 400 → Δc (additional MP), 100 → Δv (additional wages). Department II's surplus must adjust: Department II must accumulate to match — specifically, `Δc = 100` (to match the additional Δv from Department I that buys Department II goods). `Reinvestment{Department: DepartmentI, DeltaConstantPence: 40000, DeltaVariablePence: 10000, ConsumedSurplusPence: 50000}`.

- **§ (year-2 magnitudes after accumulation)** After one year of accumulation:
  - Department I: `4400c + 1100v + 1100s = 6600` (= 4000+400, 1000+100; new s assumes constant s/v of 100%, so 1100s on 1100v).
  - Department II: `1600c + 800v + 800s = 3200` (= 1500+100, 750+50, new s = new v at 100%).
  - The system grew: I from 6000 to 6600 (10% growth), II from 3000 to 3200 (~6.7% growth). Department I leads.

- **§ (multi-year projection, Marx's table)** Marx tabulates 5 years of accumulation in §III. The growth compounds: by year 5, Department I has grown significantly faster than Department II, and the organic composition (c/v) has risen in both departments. Test fixture: `MultiPeriodScheme{Periods: 5 cycles}` with the canonical magnitudes for each.

- **§ (Department I growth leads)** `DepartmentIGrowthLead{Cycle: 1, DeptIGrowthBasisPoints: 1000 (10%), DeptIIGrowthBasisPoints: 667 (~6.7%)}`. Department I grows ~50% faster than Department II in the first cycle. This asymmetry is structural in extended reproduction.

- **§ (composition shift)** Across 5 years of accumulation: `CompositionShift{Cycle: 0, OrganicCompositionBasisPoints: 40000}` (4000c / 1000v = 400% in Department I), drifts upward as accumulation continues. Department I's composition rises faster than Department II's.

- **§ (money supply enlargement)** With extended reproduction, the commodity mass grows each year. `ExtendedMoneyRequirement{BaseMoneyPence: 1000000, AdditionalMoneyPence: 100000, TotalRequirementPence: 1100000}` for year 1 — the social money-stock must grow ~10% to circulate the enlarged commodity-mass at the same velocity. (Where this additional money comes from — gold mining, credit expansion — links back to Ch. 17.)

- **§ (the extended-reproduction equation, balanced)** `I(v + Δv + s_consumed) == II(c + Δc)` with the year-1 numbers: `I_side = 100000 + 10000 + 50000 = 160000`; `II_side = 150000 + 10000 = 160000`. Balanced. Test asserts this balance for the year-1 scheme and verifies the same equation holds for years 2–5 of the multi-period projection.

## Invariants

- **The extended-reproduction equation:** for any well-formed `ExtendedReproductionScheme`, `IsBalanced == true` iff `DepartmentI.VariablePence + DepartmentI_Reinvestment.DeltaVariablePence + DepartmentI_Reinvestment.ConsumedSurplusPence == DepartmentII.ConstantPence + DepartmentII_Reinvestment.DeltaConstantPence`. This is the **I(v + Δv + s_c) == II(c + Δc)** equation. [§: the central derivation.]

- **Reinvestment conserves the per-department surplus:** for each `Reinvestment` row, `DeltaConstantPence + DeltaVariablePence + ConsumedSurplusPence == DepartmentalCapital.SurplusPence` of the same department in the same period. No surplus is created or destroyed in the accumulation step; it is split. [§: structural.]

- **Department II's Δc is determined by Department I's Δv (and Δs_consumed):** Department II must produce enough additional consumption goods for the new workers Department I hires (Δv) and for the additional surplus Department I capitalists consume. `DepartmentII_Reinvestment.DeltaConstantPence == DepartmentI_Reinvestment.DeltaVariablePence + adjustment_for_changed_consumed_surplus`. Algebraic derivation in Marx's §II tables. [§II–III.]

- **Department I grows faster than Department II:** `DepartmentIGrowthLead.DeptIGrowthBasisPoints > DeptIIGrowthBasisPoints` for every steady-accumulation cycle (where the accumulation rate is non-zero in both departments). Department I's lead is the structural reason for rising organic composition. [§: Marx's explicit observation.]

- **Organic composition rises over cycles when accumulation is sustained:** `CompositionShift.OrganicCompositionBasisPoints` is monotonically non-decreasing across cycles in a `MultiPeriodScheme` where `AccumulationRate > 0`. [§: Marx flags this as the social-capital correlate of Vol. I Part Seven's tendency.]

- **Year n+1 magnitudes are computable from year n:** given `ExtendedReproductionScheme{Period: n}` and the `Reinvestment` rows, the `Period: n+1` scheme's `DepartmentalCapital` magnitudes are determined by: `DepartmentI{n+1}.ConstantPence == DepartmentI{n}.ConstantPence + DeltaConstantPence`, etc. [§: the recurrence relation.]

- **Money supply must grow proportionally with the commodity mass under accumulation:** `ExtendedMoneyRequirement.AdditionalMoneyPence > 0` for any cycle with non-zero accumulation. Where this additional money comes from (Ch. 17's `SourceGoldProduction`, `SourceCredit`) is the realisation question carried forward to Vol. III. [§: implicit cross-link.]

- **Zero accumulation rate degrades to simple reproduction:** if `AccumulationRate.BasisPoints == 0` for both departments, the `ExtendedReproductionScheme` magnitudes are identical period-to-period — exactly Ch. 20's `SimpleReproductionScheme`. [§: limiting case.]

- **Maximum sustainable accumulation rate is bounded by Department II's MP-absorption capacity:** if Department I tries to capitalise so much surplus that Department II cannot match with proportional Δc, the scheme becomes unbalanced. `IsBalanced == false` triggers either a Department I overproduction-of-MP crisis or a Department II underproduction-of-consumption-goods bottleneck. [§: the structural fragility.]

- **The composition-shift and the realisation puzzle compound over cycles:** as organic composition rises (more c, relatively less v), the surplus-to-variable ratio also rises in absolute social terms (Vol. III's profit-rate-falls dynamic emerges). Ch. 21 records this drift; Vol. III analyses its consequences. [§: forward-looking.]

- **Multi-period schemes are deterministic (given inputs):** `MultiPeriodScheme` projection is deterministic: given the initial `DepartmentalCapital` magnitudes, the `AccumulationRate` per department per period, and the assumption that organic-composition / s/v ratios stay constant, the n-period projection has a unique solution. [§ implicit; testable.]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extends `internal/reproduction` from Ch. 20 with the extended-reproduction scheme; schema migration `NNNNN_v2_ch21_extended_reproduction.sql` + seed `NNNNN_v2_ch21_seed.sql`). This is the second-largest spec addition in Vol. II by line-count, after Ch. 20.
- New domain types: `ExtendedReproductionScheme`, `ExtendedReproductionSchemeID`, `AccumulationRate`, `Reinvestment`, `MultiPeriodScheme`, `MultiPeriodSchemeID`, `CompositionShift`, `ExtendedMoneyRequirement`, `DepartmentIGrowthLead`.
- New HTTP endpoints (all under `/v1/reproduction/extended` and proxied to simulation-engine):
  - `POST /v1/reproduction/extended/schemes` — create an `ExtendedReproductionScheme` for a period.
  - `GET /v1/reproduction/extended/schemes/{id}` — fetch with both departments, reinvestments, and balance status.
  - `POST /v1/reproduction/extended/schemes/{id}/reinvestments` — record a `Reinvestment` per department.
  - `POST /v1/reproduction/extended/schemes/{id}/tick` — advance one cycle; server computes next-period magnitudes deterministically and persists a new scheme.
  - `POST /v1/reproduction/extended/multi-period` — create a `MultiPeriodScheme` by specifying the initial conditions and projection length; server runs `LengthCycles` ticks.
  - `GET /v1/reproduction/extended/multi-period/{id}/composition-shift` — return the `CompositionShift` series.
  - `GET /v1/reproduction/extended/multi-period/{id}/growth-lead` — return the per-cycle `DepartmentIGrowthLead` rows.
  - `GET /v1/reproduction/extended/schemes/{id}/money-requirement` — return the `ExtendedMoneyRequirement` for the cycle.
- React: extend `web/src/types.ts`; add a Vol. II Ch. 21 panel at `web/src/chapters/vol2/Ch21ExtendedReproduction.tsx` showing
  1. A two-department balance-sheet view of the canonical Marx fixture: Department I (4000c + 1000v + 1000s) | Department II (1500c + 750v + 750s), with the unbalanced-for-simple-reproduction state highlighted (showing the £50 excess in Department I that becomes accumulation).
  2. A Reinvestment split widget: per department, sliders for the s split into Δc, Δv, and consumed surplus. The balance check `I(v + Δv + s_c) == II(c + Δc)` updates live.
  3. A 5-year MultiPeriodScheme growth chart: Department I and Department II totals over time, with Department I's higher growth rate visible.
  4. A `CompositionShift` line chart showing the organic composition rising over the 5 years.
  5. A "Money supply requirement" widget that flags `AdditionalMoneyPence` per year and links back to Ch. 17's realisation sources.
  6. A "Vol. III preview" link/section noting that the rising organic composition leads to the falling-rate-of-profit analysis in Vol. III.
- Seed migration `NNNNN_v2_ch21_seed.sql`: one initial `ExtendedReproductionScheme` (Marx's canonical first-year fixture); five `Reinvestment` rows (one per department per year, plus the initial split); one `MultiPeriodScheme` spanning 5 years; the corresponding `CompositionShift` and `DepartmentIGrowthLead` rows; one `ExtendedMoneyRequirement` for year 1. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch21` suffix.

### Explicitly deferred to later chapters (i.e., to Vol. III)

- **The general rate of profit and its tendential fall** — Vol. III Part Three. Ch. 21 records `CompositionShift` data; Vol. III analyses the profit-rate consequences.
- **Prices of production diverging from values** — Vol. III Part Two. Ch. 21 assumes goods exchange at value.
- **Rent (ground-rent, differential rent, absolute rent)** — Vol. III Part Six.
- **Interest, money capital, credit** — Vol. III Part Five.
- **Merchant capital, commercial profit** — Vol. III Part Four.
- **The trinity formula (capital-interest, land-rent, labour-wages)** — Vol. III Part Seven.
- **Crisis as the necessary outcome of contradictions in extended reproduction** — Vol. III Part Three (crisis theory).
- **Multi-sector economies (beyond two departments)** — out of scope for both volumes; modern economics extensions (Leontief, etc.) are beyond Marx's framework.
- **Endogenous money creation by the credit system absorbing the additional-money requirement** — Vol. III.
- **Foreign trade as a release valve for inter-departmental imbalances** — out of scope.
- **The transformation problem (turning values into prices)** — Vol. III Part Two and the long subsequent literature.
- **State / fiscal policy effects on reproduction** — out of scope.
- **Real-world deviation from balanced accumulation (recessions, booms, structural shifts)** — Vol. III crisis theory and beyond.
- **The very long-run tendency for capitalism to undermine its own reproductive conditions** — Marx's general historical-materialist argument; the formal reproduction schemes are a static snapshot of the dynamic.

---

**This is the final chapter of Vol. II.** The simulator's Vol. II implementation closes with the two reproduction schemes (Ch. 20 simple, Ch. 21 extended) as the keystone deliverables. Vol. III then re-opens the analysis at the level of distribution: how the aggregate surplus-value is redistributed as profit (uniform rate), rent, interest, and the price-of-production translation.
