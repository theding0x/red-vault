---
volume: 2
chapter: 9
title: The Aggregate Turnover of Advanced Capital, Cycles of Turnover
status: proposed
primary_service: simulation-engine
text: "[[09-the-aggregate-turnover-of-advanced-capital-cycles-of-turnover]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Aggregate turnover of a mixed (fixed + circulating) capital | `AggregateTurnover` | type | `turnover` (simulation-engine) | `AggregateTurnoverID`, `IndustrialCapitalID`, `AdvancedTotalPence Pence`, `AnnualTurnedOverPence Pence`, `AggregateNumberBasisPoints int64`, `Lens CircuitLens` (forced to `LensMoney`). Computed from per-component contributions. |
| Aggregate-turnover identity | `AggregateTurnoverID` | type | `turnover` | `type AggregateTurnoverID string`; 96-bit hex via `NewAggregateTurnoverID()` (`crypto/rand`). |
| Per-component contribution to the aggregate | `ComponentTurnoverContribution` | type | `turnover` | `AggregateTurnoverID`, `CapitalComponentID` (from Ch. 8), `Kind CapitalKind`, `AdvancedPence Pence`, `TurnoverNumberBasisPoints int64`, `AnnualReturnPence Pence`. The sum of `AnnualReturnPence` across rows equals `AggregateTurnover.AnnualTurnedOverPence`. |
| Lifetime cycle of the composition (the multi-year cycle of fixed-capital reproduction) | `LifetimeCycle` | type | `turnover` | `AggregateTurnoverID`, `DurationMinutes int64` (= max `ServiceLifeMinutes` across the composition's `FixedCapitalItem` rows), `StartedAt time.Time`, `CompletedCycles int64`. Marx's "cycle of interconnected turnovers embracing a number of years" — about 10 years for modern industry. |
| Phase of the crisis-cycle within a `LifetimeCycle` | `CrisisCyclePhase` | type | `turnover` | `type CrisisCyclePhase string`; constants `PhaseDepression`, `PhaseMediumActivity`, `PhasePrecipitancy`, `PhaseCrisis`. Marx explicitly names these four. |
| Reduction-to-money-form rule (homogeneity) | (rule, no new type) | rule | `turnover` | All component turnover-times are expressed in money-form (M…M') for aggregation. `AggregateTurnover.Lens` is forced to `LensMoney`; `LensProductive` and `LensCommodity` return `ErrLensNotHomogeneous`. |
| Apparent vs real differences in circulating-capital turnover | `TurnoverDifferenceKind` | type | `turnover` | `type TurnoverDifferenceKind string`; constants `DifferenceReal` (nature-of-capital, e.g., raw-vs-labour-power), `DifferenceApparent` (credit/payment terms only). Used to tag a `ComponentTurnoverContribution` for documentation; the aggregation treats them identically. |
| Mean term of turnover (Scrope's term) | `MeanTermMinutes int64` | derived | `turnover` | A method on `AggregateTurnover`: `MeanTerm() int64 = (AdvancedTotalPence * YearReferenceMinutes) / AnnualTurnedOverPence`. The Scrope-style human display; Marx flags that profit-discounting changes the result (1841 example: 16 months with profit, 18 months without). |
| Aggregate-turnover store contract | `AggregateTurnoverStore` | type | `store` (simulation-engine) | Interface: `Create` / `Get` / `List` / `RecordContribution` / `RecomputeAggregate(id)` / `RecordLifetimeCycle` / `RecordCrisisPhase(cycleID, phase)` |

## Fixtures

- **§3 (Marx's central example)** *"Suppose the fixed capital is £80,000 and its period of reproduction 10 years, so that £8,000 of it annually return to their money-form, or it completes one-tenth of its turnover. Suppose further the circulating capital is £20,000, and its turnover is completed five times per year. The total capital would then be £100,000. The turned-over fixed capital is £8,000, the turned-over circulating capital five times £20,000, or £100,000. Then the capital turned over during one year is £108,000, or £8,000 more than the advanced capital. 1 + 2/25 of the capital have been turned over."* → Canonical aggregate-turnover fixture:
  - `AggregateTurnover{AdvancedTotalPence: 10000000, AnnualTurnedOverPence: 10800000, AggregateNumberBasisPoints: 10800}` (10800 / 10000 = 1.08 = 1 + 2/25).
  - Two `ComponentTurnoverContribution` rows: `{Kind: KindFixed, AdvancedPence: 8000000, TurnoverNumberBasisPoints: 1000, AnnualReturnPence: 800000}` and `{Kind: KindCirculating, AdvancedPence: 2000000, TurnoverNumberBasisPoints: 50000, AnnualReturnPence: 10000000}`.

- **§3 (single-circuit case)** *"Take for instance a capital of £4,000 and let it turn over, say, five times a year. The turned-over capital is then five times £4,000, or £20,000. But what returns at the end of each turnover to be advanced anew is the originally advanced capital of £4,000."* → No-fixed-component baseline fixture: `AggregateTurnover{AdvancedTotalPence: 400000, AnnualTurnedOverPence: 2000000, AggregateNumberBasisPoints: 50000}`. Confirms that the magnitude returned per cycle is the advanced capital, not the total annual turnover.

- **§5 (Scrope's American example as Marx quotes)** *"$25,000 in buildings and machinery, turned once in 10 years; $12,500 in tools, turned once in 2 years; $12,500 in wages and material, turned twice in 1 year. … annual expenditure = $33,750."* → Three-component fixture: contributions `{Kind: KindFixed, AdvancedPence: 2500000, TurnoverNumberBasisPoints: 1000, AnnualReturnPence: 250000}`, `{Kind: KindFixed, AdvancedPence: 1250000, TurnoverNumberBasisPoints: 5000, AnnualReturnPence: 625000}` (Marx's correction: the original $6,500 is wrong; should be $6,250), `{Kind: KindCirculating, AdvancedPence: 1250000, TurnoverNumberBasisPoints: 20000, AnnualReturnPence: 2500000}`. Sum: `AnnualTurnedOverPence == 3375000`. `MeanTerm() == 5000000 * 525600 / 3375000 ≈ 778667 minutes ≈ 18 months` (Marx's profit-discounted figure).

- **§4 (lifetime cycle and crisis)** *"the cycle of interconnected turnovers embracing a number of years, in which capital is held fast by its fixed constituent part, furnishes a material basis for the periodic crises. … One may assume that in the essential branches of modern industry this life-cycle now averages ten years."* → Lifetime-cycle fixture: `LifetimeCycle{DurationMinutes: 10 * 525600, StartedAt: t0, CompletedCycles: 0}` for the £80k fixed-capital composition; phase transitions over the cycle (`PhaseDepression` → `PhaseMediumActivity` → `PhasePrecipitancy` → `PhaseCrisis`) are recorded as Marx's economic-history annotations, not as deterministic simulation states.

- **§6 (Scrope's confusion — apparent vs real)** *"The capital laid out by a manufacturer … in the payment of his labourer's wages, circulates most rapidly, being turned perhaps once a week … That invested in his materials and stock in hand circulates less quickly, being turned perhaps twice, perhaps four times in the year"* → `ComponentTurnoverContribution{TurnoverDifferenceKind: DifferenceApparent}` for the wage-vs-material difference where it's driven by payment-term lengths (weekly wages vs quarterly material settlement). Aggregation treats both as real for arithmetic purposes; the tag is for the React panel and for Vol. III follow-ups on credit modelling.

## Invariants

- **Aggregate turnover requires money-form homogeneity:** `AggregateTurnover.Lens == LensMoney` is enforced on creation. `LensProductive` and `LensCommodity` return `ErrLensNotHomogeneous`. [§2, "It is therefore necessary to reduce the specific turnovers of the various parts of fixed capital to a homogeneous form of turnover. … The qualitative identity does not come about if we take as our starting-point P ... P, the form of the continuous process of production. … However the form M ... M' undoubtedly yields this identity of turnover."]

- **Annual turnover is the sum of component annual returns:** `AggregateTurnover.AnnualTurnedOverPence == Σ_contributions ComponentTurnoverContribution.AnnualReturnPence`. The per-component annual return is `AdvancedPence × TurnoverNumberBasisPoints / 10000`. [§3, "The turned-over fixed capital is £8,000, the turned-over circulating capital five times £20,000, or £100,000."]

- **Annual turnover may exceed advanced total when circulating turns over more than once:** `AggregateTurnover.AnnualTurnedOverPence > AdvancedTotalPence` is the normal case for any composition where some component has `TurnoverNumberBasisPoints > 10000`. The aggregate `n` (basis-points) equals `10000 × AnnualTurnedOverPence / AdvancedTotalPence`; Marx's central example yields 10800. [§3, "the capital-value turned over during the year may, on account of the repeated turnovers of the circulating capital within the same year, be larger than the aggregate value of the advanced capital."]

- **The magnitude returned at end of one circuit equals the originally advanced capital, not the annual turnover:** for the no-fixed-component case (the £4,000 / 5× example), one cycle's `ReturnedPence == AdvancedTotalPence == 400000`, not `2000000`. Annual turnover is the sum across cycles; the per-cycle return is invariant. [§4, "what returns at the end of each turnover to be advanced anew is the originally advanced capital of £4,000."]

- **`MeanTerm` is sensitive to profit discounting:** `AggregateTurnover.MeanTerm()` computed without surplus-value yields the Marx-corrected term (e.g., 18 months for Scrope's $50k); the Scrope-style profit-inclusive term (e.g., 16 months) is computed by an alternate method on the same `AggregateTurnover`. Both are exposed; the canonical one is the no-profit version. [§5, Marx's editorial note: "Profit discounting, the turnover of capital is equal to 18 months."]

- **Lifetime cycle duration is determined by the longest fixed-capital service-life in the composition:** `LifetimeCycle.DurationMinutes == max(FixedCapitalItem.ServiceLifeMinutes)` across all `KindFixed` components of the `IndustrialCapital` (derived when the request omits it; a different figure is refused; where no fixed item is registered the caller's figure stands). (For homogeneous fixed-capital with several sub-components of different lifetimes, this is the longest sub-component's life.) [§4, "this cycle is determined by the life, hence the reproduction or turnover time of the applied fixed capital."]

- **Real vs apparent turnover differences aggregate the same way:** `ComponentTurnoverContribution.TurnoverDifferenceKind` is a documentation tag only; the aggregation formula does not branch on it. The tag matters for React display (highlighting the credit-driven cases) and for Vol. III follow-ups. [§6, "Scrope confuses here the difference in the flow of certain parts of the circulating capital, brought about for the individual capitalist by terms of payment and conditions of credit, with the difference in the turnovers due to the nature of capital."]

- **Crisis-cycle phases are observational annotations, not state transitions:** `RecordCrisisPhase` is a manual write; the spec does not auto-derive `PhaseDepression` → `PhaseCrisis` transitions. (Marx is explicit that capital-investment timings differ widely and crises don't follow a deterministic schedule.) [§4, "True, periods in which capital is invested differ greatly and far from coincide in time. But a crisis always forms the starting-point of large new investments."]

- **Aggregate turnover assumes value-stability across the cycle (no price shifts):** the aggregation formula does not adjust for mid-period price changes to MP or output. When such shifts occur, the value-revolution events of Vol. II Ch. 4 and Ch. 15 must be processed separately; the aggregate-turnover figure is recomputed at the next snapshot. [Implicit in Marx's "we assume that value is always advanced in money, even in the continuous process of production."]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extends `internal/turnover` with the aggregate types; new schema migration `NNNNN_v2_ch09_aggregate_turnover.sql` + seed `NNNNN_v2_ch09_seed.sql`). Consumes `CapitalComponent` and `FixedCapitalItem` (Ch. 8) and `Turnover` / `TurnoverNumber` (Ch. 7).
- New domain types: `AggregateTurnover`, `AggregateTurnoverID`, `ComponentTurnoverContribution`, `LifetimeCycle`, `CrisisCyclePhase`, `TurnoverDifferenceKind`, `MeanTerm` (method).
- New HTTP endpoints (all prefixed `/v1/aggregate-turnovers` and proxied to simulation-engine):
  - `POST /v1/aggregate-turnovers` — create with `industrial_capital_id`; server discovers components and computes contributions.
  - `GET /v1/aggregate-turnovers/{id}` — fetch the aggregate plus all contributions, the lifetime cycle, the mean term, and the latest crisis phase.
  - `GET /v1/aggregate-turnovers` — list, filter `?industrial_capital_id=`.
  - `POST /v1/aggregate-turnovers/{id}/recompute` — recompute from the current Ch. 8 composition.
  - `POST /v1/aggregate-turnovers/{id}/lifetime-cycle` — register a `LifetimeCycle` (manual; defaulted from max fixed-capital service-life if omitted).
  - `POST /v1/aggregate-turnovers/{id}/crisis-phase` — append a `CrisisCyclePhase` annotation with a timestamp.
- React: extend `web/src/types.ts`; add a Vol. II Ch. 9 panel at `web/src/chapters/vol2/Ch09AggregateTurnover.tsx` showing
  1. Marx's £80,000 + £20,000 example as a calculator: sliders for fixed-amount, fixed-lifetime, circulating-amount, and circulating-turnover-number; live recomputation of `AnnualTurnedOverPence` (£108,000), the surplus-over-advance, and `AggregateNumberBasisPoints` (10800).
  2. A stacked-bar chart breaking the annual turnover into fixed-return and circulating-return per the contributions table.
  3. The Scrope $50,000 American-1840s example as a "Mean term" widget that shows BOTH the Scrope-style (16 months, profit-inclusive) and the Marx-corrected (18 months, profit-discounted) figures side by side.
  4. A "lifetime cycle" timeline (10-year default) annotated with the four crisis-cycle phases as colour bands.
- Seed migration `NNNNN_v2_ch09_seed.sql`: two `AggregateTurnover` rows — one for the canonical Marx £80k+£20k mill, one for the Scrope $50k three-component American manufacturer; their `ComponentTurnoverContribution` rows; one `LifetimeCycle` (10 years for the Marx example) with a sample sequence of `CrisisCyclePhase` annotations across 1857 / 1866 / 1873 (historical depression years). Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch09` suffix.

### Explicitly deferred to later chapters

- **Historical theory of fixed/circulating capital (Physiocrats, Smith)** — Vol. II Ch. 10. Ch. 9's aggregate formula relies on the Ch. 8 distinction; the historical critique is its own chapter.
- **Ricardo's confusion of fixed/circulating with constant/variable** — Vol. II Ch. 11.
- **Working period** that may straddle one or more turnover cycles — Vol. II Ch. 12.
- **Production time and circulation time, refined** — Vol. II Ch. 13–14.
- **Price-shift effects on the aggregate during a cycle** — Vol. II Ch. 15. Ch. 9 explicitly assumes value-stability across the cycle.
- **Annual rate of surplus-value computed against this aggregate** — Vol. II Ch. 16. The `AggregateTurnover.AggregateNumberBasisPoints` is consumed by Ch. 16 as the `n` in `annual_s = n × s / v`, restricted to the variable-capital sub-component.
- **The crisis-cycle as a social-capital-level phenomenon** (Marx flags it but the full treatment crosses into Vol. III's analysis of crisis dynamics). Ch. 9 records phase annotations but does not model crisis-causation.
- **Credit-driven distortion of turnover for the individual capitalist** — Vol. III. Ch. 9 tags `DifferenceApparent` but the credit-system modelling lives later.
- **Aggregation across multiple `IndustrialCapital`s into a social-capital aggregate turnover** — Vol. II Ch. 18–21 (reproduction schemes).
- **Foreign-trade effects on turnover** — not modelled; Vol. II abstracts from foreign trade.
