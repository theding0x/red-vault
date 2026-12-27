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
| Accumulation rate (the fraction of s reinvested) | `AccumulationRate` | type | `reproduction` | `Department CapitalDepartment`, `BasisPoints int64` (= 10000 × capitalised_s / total_s). Marx sets 50% for Department I. Department II's rate is not given but derived each year from what Department I needs: 20% in year 1 of the first illustration (150 of 750), 30% in year 2 (240 of 800). The rate stored for Department II is therefore a result of the last year reckoned. |
| Reinvestment of surplus (one accumulation step) | `Reinvestment` | type | `reproduction` | `ExtendedReproductionSchemeID`, `Department CapitalDepartment`, `Period`, `DeltaConstantPence Pence` (Δc), `DeltaVariablePence Pence` (Δv), `ConsumedSurplusPence Pence` (the part of s NOT reinvested, spent as revenue). `Δc + Δv + ConsumedSurplusPence == DepartmentalCapital.SurplusPence`. |
| Sequence of accumulation snapshots (year-over-year growth) | `MultiPeriodScheme` | type | `reproduction` | `MultiPeriodSchemeID`, `Periods []ExtendedReproductionSchemeID` (one per cycle), `OriginalPeriod time.Time`, `LengthCycles int64`. For visualising the multi-year growth trajectory. |
| Composition shift (the growth of c relative to v over cycles) | `CompositionShift` | type | `reproduction` | `MultiPeriodSchemeID`, `Cycle int64`, `OrganicCompositionBasisPoints int64` (= 10000 × c / v). In both illustrations new capital is divided in the department's existing proportion, so the composition of each department stays constant. A rise in composition comes from outside the scheme (Vol. I Ch. 25; Vol. III Part Three). |
| Money supply requirement for extended reproduction | `ExtendedMoneyRequirement` | type | `reproduction` | `ExtendedReproductionSchemeID`, `BaseMoneyPence Pence` (the Ch. 18 simple-reproduction money-stock), `AdditionalMoneyPence Pence` (needed to circulate the enlarged commodity-mass), `TotalRequirementPence Pence`. |
| Difference in growth between the departments | `DepartmentIGrowthLead` | type | `reproduction` | `MultiPeriodSchemeID`, `Cycle int64`, `DeptIGrowthBasisPoints int64`, `DeptIIGrowthBasisPoints int64`, `LeadBasisPoints int64` (= I − II, with its sign: negative when Department II grows faster). The lead is a result of the opening magnitudes and rates, not a condition of the scheme. |
| Extended-reproduction store contract | `ExtendedReproductionStore` | type | `store` (simulation-engine, extending Ch. 20) | Interface: `CreateScheme` / `RecordReinvestment` / `Tick` / `CreateMultiPeriodScheme` / `RecordCompositionShift` / `ComputeMoneyRequirement` / `RecordGrowthLead` |

## Fixtures

- **§ (Marx's canonical extended-reproduction scheme — first year)** Marx's first illustration ("scheme B"; it differs from the scheme of Ch. 20): Department I has 4,000c + 1,000v + 1,000s = 6,000 and Department II has 1,500c + 750v + 750s = 3,000. (A summary of his table, not a quotation.) → Initial `ExtendedReproductionScheme` fixture:
  - `DepartmentalCapital{Department: DepartmentI, ConstantPence: 400000, VariablePence: 100000, SurplusPence: 100000}`.
  - `DepartmentalCapital{Department: DepartmentII, ConstantPence: 150000, VariablePence: 75000, SurplusPence: 75000}`.
  - This is INTENTIONALLY mis-balanced for simple reproduction: `I(v+s) = 200000 > II(c) = 150000`. The excess `50000` from Department I is what enables ACCUMULATION.

- **§ (the accumulation split, Marx's year-1 worked numbers)** Department I's 1000 surplus splits: 500 consumed (revenue), 500 capitalised. Of the 500 capitalised: 400 → Δc (additional MP), 100 → Δv (additional wages). Department II's surplus must adjust: Department II must accumulate to match: `Δc = 1,600 − 1,500 = 100`, which its own composition of 2 : 1 completes with `Δv = 50`, so that 600 of its 750 are consumed. `Reinvestment{Department: DepartmentI, DeltaConstantPence: 40000, DeltaVariablePence: 10000, ConsumedSurplusPence: 50000}`.

- **§ (year-2 magnitudes after accumulation)** After one year of accumulation:
  - Department I: `4400c + 1100v + 1100s = 6600` (= 4000+400, 1000+100; new s assumes constant s/v of 100%, so 1100s on 1100v).
  - Department II: `1600c + 800v + 800s = 3200` (= 1500+100, 750+50, new s = new v at 100%).
  - The system grew: I from 6000 to 6600 (10% growth), II from 3000 to 3200 (~6.7% growth). Department I leads in this year only.
  - Reckoned again on these magnitudes, I needs `1,100v + 110v + 550s = 1,760`. II's constant capital is 1,600, so `Δc = 160` (Marx: 50 + 110) and `Δv = 80` (25 + 55): 240 of 800. Balance: 1,760 = 1,760. The capital is then I 4,840c + 1,210v = 6,050 and II 1,760c + 880v = 2,640.

- **§ (multi-year projection, Marx's table)** Marx carries the first illustration through five years of production. From year 2 both departments grow by 10% a year, and the composition stays at 4 : 1 in Department I and 2 : 1 in Department II. The capital of both rises from `5,500c + 1,750v = 7,250` to `8,784c + 2,782v = 11,566`. Marx rounds fractions, so later years are compared to within £3 (in whole pounds the model ends at `8,785c + 2,783v`). Test fixture: `MultiPeriodScheme{Periods: 5 cycles}`, that is, the opening scheme and five projected years.

- **§ (second illustration)** Department I has 5,000c + 1,000v + 1,000s = 7,000 and Department II has 1,430c + 285v + 285s = 2,000, a composition of about 5 : 1 in both. Department I again accumulates one half.
  - Year 1: `"In I the 500s which are being capitalised divide into five-sixths, or 417c plus one-sixth, or 83v."` → shares of new capital are rounded half up. I needs `1,000 + 83 + 500 = 1,583`, so II adds `Δc = 153` (70 + 83) and `Δv = 31` (14 + 17). The capital is I 5,417c + 1,083v = 6,500 and II 1,583c + 316v = 1,899.
  - Year 2: I 5,869c + 1,173v = 7,042 and II 1,715c + 342v = 2,057. Reckoned in whole pounds II may come out £1 lower, since Marx rounds both halves of 1,083 up. Reckoned in pence it agrees.

- **§ (growth of the two departments)** The capital (c + v) grows as follows. The lead goes either way in the first year and then disappears, up to the rounding.

  | Illustration | Year 1: I | Year 1: II | Year 2: I | Year 2: II |
  |---|---|---|---|---|
  | First | 10% | 6.7% | 10% | 10% |
  | Second | 8.3% | 10.7% | 8.3% | 8.3% |

  Marx states for the second: `"The capital in I has grown from 6,000 to 6,500, or by 1/12. That of II has grown from 1,715 to 1,899, or by not quite 1/9."` → `DepartmentIGrowthLead` has a positive lead in year 1 of the first illustration and a negative one in year 1 of the second.

- **§ (composition)** Within the scheme `CompositionShift` is flat: `OrganicCompositionBasisPoints` stays at 40000 in Department I and 20000 in Department II of the first illustration, and at about 50000 in both departments of the second, up to the rounding.

- **§ (money supply enlargement)** The money-stock grows in the same proportion as the product at an unchanged velocity. In year 1 of the first illustration the product grows from 9,000 to 9,800, so `ExtendedMoneyRequirement{BaseMoneyPence: 1000000, AdditionalMoneyPence: 88889, TotalRequirementPence: 1088889}` (the base stock is illustrative). (Where the additional money comes from links back to Ch. 17.)

- **§ (the extended-reproduction equation, balanced)** `I(v + Δv + s_consumed) == II(c + Δc)` with the year-1 numbers: `I_side = 100000 + 10000 + 50000 = 160000`; `II_side = 150000 + 10000 = 160000`. Balanced. Test asserts this balance for the year-1 scheme and verifies the same equation holds for years 2–5 of the multi-period projection.

## Invariants

- **The extended-reproduction equation:** for any well-formed `ExtendedReproductionScheme`, `IsBalanced == true` iff `DepartmentI.VariablePence + DepartmentI_Reinvestment.DeltaVariablePence + DepartmentI_Reinvestment.ConsumedSurplusPence == DepartmentII.ConstantPence + DepartmentII_Reinvestment.DeltaConstantPence`. This is the **I(v + Δv + s_c) == II(c + Δc)** equation. [§: the central derivation.]

- **Reinvestment conserves the per-department surplus:** for each `Reinvestment` row, `DeltaConstantPence + DeltaVariablePence + ConsumedSurplusPence == DepartmentalCapital.SurplusPence` of the same department in the same period. No surplus is created or destroyed in the accumulation step; it is split. [§: structural.]

- **Department II's accumulation is derived from Department I:** `DepartmentII_Reinvestment.DeltaConstantPence == I(v + Δv + s_consumed) − II(c)`, and its `DeltaVariablePence` follows from Department II's own composition. It is reckoned afresh each year and is never a fixed rate. If the difference is negative, or if Δc + Δv would exceed Department II's surplus-value, Department II accumulates nothing or all of it, and the year is recorded as unbalanced. [§: both illustrations.]

- **A lead of either department is a result, not a condition:** `DepartmentIGrowthLead` records the difference with its sign and asserts nothing about it. Of the first illustration Marx says after year 2: `"If things are to proceed normally, accumulation in II must take place more rapidly than in I"`, because otherwise I(v + s) grows more rapidly than IIc, for which alone it can be exchanged. With constant composition and a constant rate in Department I, both departments grow equally from the second year. Department I has to lead lastingly only where the composition of capital rises, which these schemes leave out. [§: both illustrations.]

- **The composition of each department is constant within the scheme:** new capital is divided in the existing proportion c : v, so `CompositionShift.OrganicCompositionBasisPoints` changes only by rounding. [§: both illustrations.]

- **Year n+1 magnitudes are computable from year n:** given `ExtendedReproductionScheme{Period: n}` and the `Reinvestment` rows, the `Period: n+1` scheme's `DepartmentalCapital` magnitudes are determined by: `DepartmentI{n+1}.ConstantPence == DepartmentI{n}.ConstantPence + DeltaConstantPence`, etc. [§: the recurrence relation.]

- **Social composition is that of the whole capital:** `CompositionShift.SocialCompositionBasisPoints` = 10000 × Σc / Σv over both departments (5,500c / 1,750v = 31429, rounded half up, for the first illustration), not the mean of the two department ratios. [§: Marx adds the two departments.]

- **Money supply must grow proportionally with the commodity mass under accumulation:** `ExtendedMoneyRequirement.AdditionalMoneyPence > 0` for any cycle with non-zero accumulation. Where this additional money comes from (Ch. 17's `SourceGoldProduction`, `SourceCredit`) is the realisation question carried forward to Vol. III. [§: implicit cross-link.]

- **Without accumulation in either department the scheme is simple reproduction:** if Department I's rate is 0 and `I(v + s) == II(c)`, Department II's derived accumulation is also 0 and the magnitudes are identical period-to-period, exactly Ch. 20's `SimpleReproductionScheme`. If I(v + s) exceeds IIc, a rate of 0 in Department I alone does not suffice: Department II must still accumulate. [§: limiting case.]

- **Maximum sustainable accumulation rate is bounded by Department II's MP-absorption capacity:** if Department I tries to capitalise so much surplus that Department II cannot match with proportional Δc, the scheme becomes unbalanced. `IsBalanced == false` triggers either a Department I overproduction-of-MP crisis or a Department II underproduction-of-consumption-goods bottleneck. [§: the structural fragility.]

- **The balance is judged once, on the year that is reckoned:** `IsBalanced` is evaluated on the magnitudes before accumulation plus one increment, is stored with the scheme, and is returned unchanged by every later read. [§: the derivation above.]

- **Multi-period schemes are deterministic (given inputs):** `MultiPeriodScheme` projection is deterministic: given the initial `DepartmentalCapital` magnitudes, the `AccumulationRate` per department per period, and the assumption that organic-composition / s/v ratios stay constant, the n-period projection has a unique solution. [§ implicit; testable.]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extends `internal/reproduction` from Ch. 20 with the extended-reproduction scheme; schema migration `NNNNN_v2_ch21_extended_reproduction.sql` + seed `NNNNN_v2_ch21_seed.sql`). This is the second-largest spec addition in Vol. II by line-count, after Ch. 20.
- New domain types: `ExtendedReproductionScheme`, `ExtendedReproductionSchemeID`, `AccumulationRate`, `Reinvestment`, `MultiPeriodScheme`, `MultiPeriodSchemeID`, `CompositionShift`, `ExtendedMoneyRequirement`, `DepartmentIGrowthLead`.
- New HTTP endpoints (all under `/v1/reproduction/extended` and proxied to simulation-engine):
  - `POST /v1/reproduction/extended/schemes` — create an `ExtendedReproductionScheme` for a period.
  - `GET /v1/reproduction/extended/schemes/{id}` — fetch with both departments, reinvestments, and balance status.
  - `POST /v1/reproduction/extended/schemes/{id}/reinvestments` — record a `Reinvestment` per department.
  - `POST /v1/reproduction/extended/schemes/{id}/tick` — advance one cycle; server computes next-period magnitudes deterministically and advances the scheme in place, recording the reinvestments. Successive years as separate schemes come from the multi-period projection.
  - `POST /v1/reproduction/extended/multi-period` — create a `MultiPeriodScheme` either from `scheme_ids`, or from `initial_scheme_id` and `length_cycles` (1–50), when the server reckons each year and persists it as a new scheme.
  - `GET /v1/reproduction/extended/multi-period/{id}/composition-shift` — return the `CompositionShift` series.
  - `GET /v1/reproduction/extended/multi-period/{id}/growth-lead` — return the per-cycle `DepartmentIGrowthLead` rows.
  - `GET /v1/reproduction/extended/schemes/{id}/money-requirement` — return the `ExtendedMoneyRequirement` for the cycle.
- React: extend `web/src/types.ts`; add a Vol. II Ch. 21 panel at `web/src/chapters/vol2/Ch21ExtendedReproduction.tsx` showing
  1. A two-department balance-sheet view of the canonical Marx fixture: Department I (4000c + 1000v + 1000s) | Department II (1500c + 750v + 750s), with the unbalanced-for-simple-reproduction state highlighted (showing the £500 excess in Department I that becomes accumulation).
  2. A Reinvestment split widget: a slider for Department I's rate. Department II's split is derived from it. The balance check `I(v + Δv + s_c) == II(c + Δc)` updates live.
  3. A 5-year MultiPeriodScheme growth chart: Department I and Department II totals over time for both illustrations, with the difference in growth and its sign.
  4. A `CompositionShift` table showing that the composition of each department stays constant within the scheme.
  5. A "Money supply requirement" widget that flags `AdditionalMoneyPence` per year and links back to Ch. 17's realisation sources.
  6. A "Vol. III preview" link/section noting that Marx holds the composition constant here, and that Vol. III Part Three examines what follows when it rises.
- Seed migration `NNNNN_v2_ch21_seed.sql`: one initial `ExtendedReproductionScheme` (Marx's canonical first-year fixture); five `Reinvestment` rows (one per department per year, plus the initial split); a second `ExtendedReproductionScheme` for the second illustration; one `MultiPeriodScheme` spanning 5 years; the corresponding `CompositionShift` and `DepartmentIGrowthLead` rows; one `ExtendedMoneyRequirement` for year 1. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch21` suffix.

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
