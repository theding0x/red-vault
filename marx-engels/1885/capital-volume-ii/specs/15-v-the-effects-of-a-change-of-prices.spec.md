---
volume: 2
chapter: 15
title: The Effects of a Change of Prices
status: proposed
primary_service: simulation-engine
text: "[[15-v-the-effects-of-a-change-of-prices]]"
---

## Concepts → types

Vol. II Ch. 4 named `ValueRevolutionEvent`, `MoneyCapitalSetFree`, and `MoneyCapitalTiedUp` as forward-looking types whose validation logic would land in Ch. 15. This chapter delivers that algebra: how price changes of raw materials, labour-power, or output during a turnover affect the magnitudes of capital advanced and the value realised.

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Price-change event (the trigger) | (existing, deepened) `ValueRevolutionEvent` | type | `circulation` (simulation-engine, from Ch. 4) | Ch. 15 adds the `BasisPointsChange int64` field and the `RevaluedCapitalPence Pence` derived output. The Ch. 4 stub had `DirectionPence`; Ch. 15 makes the basis-points form canonical. |
| Affected element (MP / labour-power / output) | (existing) `ValueRevolutionAffecting` | enum | `circulation` (Ch. 4) | Constants `AffectingMeansOfProduction`, `AffectingLabourPower`, `AffectingOutput`. Ch. 15 distinguishes their downstream effects. |
| Revalued capital after a price shift | `RevaluedCapital` | type | `circulation` | `ValueRevolutionEventID`, `IndustrialCapitalID`, `OldAdvancePence Pence`, `NewAdvancePence Pence`, `DeltaPence Pence` (signed). Distinct from the original `MoneyAdvance` (Ch. 1): represents the magnitude required to RESTART production at the new prices. |
| Realised-value delta from a mid-turnover price shift | `RealisedValueDelta` | type | `circulation` | `ValueRevolutionEventID`, `IndustrialCapitalID`, `ExpectedRealisationPence Pence`, `ActualRealisationPence Pence`, `DeltaPence Pence` (signed). Captures the gap between what the capitalist thought he was producing (at old prices) and what the market pays (at new prices). |
| Inventory revaluation (stock held when prices change) | `InventoryRevaluation` | type | `circulation` | `IndustrialCapitalID`, `CommodityID`, `QuantityHeld int64`, `OldUnitPence Pence`, `NewUnitPence Pence`, `DeltaPence Pence`. Applies to commodity-supply (Ch. 6) and to MP-in-readiness (Ch. 5 `LatentProductiveCapital`) when the price moves before they enter production. |
| Surplus realised against original advance (not revalued) | `SurplusAgainstOriginalAdvance` | derived | `circulation` | Method on `RealisedValueDelta`: returns `ActualRealisationPence - OldAdvancePence`. The Ch. 15 rule: surplus is measured against the ORIGINAL advance, not the new (revalued) advance. The revaluation creates a separate `RevaluedCapital` adjustment. |
| Three cases when prices fall mid-turnover | `PriceFallCase` | enum | `circulation` | `type PriceFallCase string`; constants `CaseSameScale` (production continues on old scale; money-capital set free), `CaseExpandedScale` (production scales up because the cheaper MP allows more output), `CaseLargerStock` (more raw materials laid in as inventory). |
| Three cases when prices rise mid-turnover | `PriceRiseCase` | enum | `circulation` | `type PriceRiseCase string`; constants `CaseContractedScale` (shorter working-day or smaller output), `CaseAdditionalCapital` (capitalist taps additional money-capital from market to maintain old volume), `CaseAccumulationDrained` (accumulation-fund is drained to maintain old scale instead of expanding). |
| Speculation flag (capitalist holding inventory against anticipated price move) | `SpeculativeHold` | type | `circulation` | `IndustrialCapitalID`, `CommodityID`, `HeldSince time.Time`, `AnticipatedDirection int8` (+1 expecting rise, -1 expecting fall). Marx names this as a "voluntary" supply formation in Ch. 6; Ch. 15 attaches the price-anticipation dimension. |
| Compound interaction (price shift + circulation-speed shift) | `CompoundCapitalAdjustment` | type | `circulation` | `IndustrialCapitalID`, `Period`, `RevaluationDeltaPence Pence`, `RealisationDeltaPence Pence`, `InventoryDeltaPence Pence`, `NetEffectPence Pence`. Aggregates all Ch. 15 effects over a period for the React panel. |
| Price-revolution store contract | `PriceRevolutionStore` | type | `store` (simulation-engine, extending Ch. 4 store) | Interface: `RecordRevaluedCapital` / `RecordRealisedValueDelta` / `RecordInventoryRevaluation` / `RecordSpeculativeHold` / `AggregateCompound(industrialCapitalID, period)` |

## Fixtures

- **§V, Marx's own figures** £900 of circulating capital, £720 materials and £180 wages (pence at 100 to the pound). Materials and wages halve: "£450 instead of £900". Prices rise by one half: "£1,350 instead of £900" (`MoneyCapitalTiedUp` 45000). Materials alone halve: "reduced to £360 plus £180, or £540. A sum of £360 is therefore released." (`OldAdvancePence: 90000`, affected 72000, `NewAdvancePence: 54000`, `MoneyCapitalSetFree` 36000).
- **§ illustrative spinning-mill (not in the chapter)** `OldAdvancePence: 42200` (£372 c + £50 v), cotton £372 falls 20%: only the materials are revalued, `NewAdvancePence: 42200 - 7440 = 34760`. `PriceFallCase: CaseSameScale`.

- **§ symmetric rise** Same spinning-mill, but cotton rises 20% instead. `RevaluedCapital{NewAdvancePence: 42200 + 7440 = 49640}`. The capitalist must either draw ~£74 of additional money-capital (`PriceRiseCase: CaseAdditionalCapital`) or contract output (`CaseContractedScale`) or drain his accumulation-fund (`CaseAccumulationDrained`).

- **§ output-price shift** Yarn-price drops 10% just as the spinning-mill finishes a batch. `ValueRevolutionEvent{Affecting: AffectingOutput, BasisPointsChange: -1000}`. `RealisedValueDelta{ExpectedRealisationPence: 50000, ActualRealisationPence: 45000, DeltaPence: -5000}`. `SurplusAgainstOriginalAdvance() = 45000 - 42200 = 2800` (down from £78 to £28). The capital-value is recovered; only the surplus-value is squeezed.

- **§ output-price catastrophic drop** Yarn drops below the capital-value: `ActualRealisationPence: 40000`. `SurplusAgainstOriginalAdvance() = 40000 - 42200 = -2200` — the capitalist loses £22. Even constant capital is not fully recovered.

- **§ inventory revaluation, cotton-stock case** A spinning-mill holds 100 bales of cotton bought at £10/bale. Cotton rises to £12/bale. `InventoryRevaluation{QuantityHeld: 100, OldUnitPence: 1000, NewUnitPence: 1200, DeltaPence: 20000}` (= +£200). This is a paper gain until the stock is sold or consumed; if consumed (entered production), the gain is realised in the output's value at sale.

- **§ inventory revaluation, finished-yarn case** A spinning-mill holds 10,000 lbs of yarn produced at the old cotton price. Yarn-price now rises (or falls). The held yarn's value-magnitude is fixed at the labour expended; the realisation will reflect the new market price. `RealisedValueDelta` captures the difference.

- **§ speculative-hold** A capitalist deliberately delays sale of finished yarn (`SpeculativeHold{AnticipatedDirection: +1}`) expecting cotton scarcity to drive yarn prices up. Marx's note: this gambit is not a value-creating activity; if the price moves favourably the capitalist gains, but the gain is appropriation, not production.

- **§ illustrative compound case (not in the chapter)** Over one year: a revaluation of -7400, a realisation delta of -5000 and an inventory delta of -2000 give `RevaluationDeltaPence: -7400` and `NetEffectPence: -7000`. The released advance is not counted as a loss.

## §§I-IV: capital for the time of circulation

Type `circulation.CirculationCapital` (`WeeklyOutlayPence`, `WeeklyVariablePence`, `WorkingPeriodMinutes`, `CirculationPeriodMinutes`, `YearMinutes`; a week is 10,080 minutes, pence at 100 to the pound). Its `Schedule()` derives:

- capital I = weekly outlay × working period; additional capital = weekly outlay × time of circulation. Fixture: "Let this value be £900, so that the weekly outlay is £100" with three weeks' circulation needs "additional circulating capital, in the above-named case of £300"; without it the £900 "distributed over twelve weeks makes £75 per week".
- capital set free at the close of each working period, once the first return is in = weekly outlay × (time of circulation mod working period). §IV: none when the two are equal or circulation is a whole multiple; fixtures £300 (6 + 3 weeks), £100 (4 + 5 weeks), £0 (3 + 6).
- the money minimum of the released capital is its wage share (§IV).
- the year's turnover, taking each portion as an independent capital: portion × (year − its start) / turnover period, half-up. Fixtures over 51 weeks: £4,875 (4½ + 4½), £4,900 (6 + 3), £4,800 (3 + 6) on £900. Where the circulation is not a multiple of the working period the same rule is applied to the remainder portion; the chapter gives no year's total for that case.

`ChangeCirculation(minutes)`: a shorter time of circulation sets money-capital free, a longer one ties more up. §IV fixtures on 6 + 3 weeks: two weeks releases £100; five weeks needs £200 more.

Endpoints: `POST` / `GET /v1/circulation-capitals`, `GET /v1/circulation-capitals/{id}`, `GET /v1/circulation-capitals/{id}/change?circulation_period_minutes=`. Seeds `00151`: the £900 + £300 opening case and the §§I-III schedules. The panel is the first section of `Ch15PriceChanges.tsx`. Engels's note at the end of §IV disputes the weight Marx gives to the "release"; the figures here are the text's.

## Invariants

- **Surplus is measured against the original advance, not the revalued advance:** `SurplusAgainstOriginalAdvance() == ActualRealisationPence - OldAdvancePence`. The revaluation creates a separate adjustment (`RevaluedCapital.DeltaPence`) that affects the NEXT advance, not the surplus calculation of the current circuit. [A modelling rule of this spec, not a sentence of the chapter.]

- **Falling MP or labour-power prices set free money-capital:** the revaluation applies only to `affected_advance_pence` (the whole advance if omitted), rounded half up, and emits exactly one `MoneyCapitalSetFree{AmountPence: -RevaluedCapital.DeltaPence}`. [§V: "A sum of £360 is therefore released."]

- **Rising MP or labour-power prices tie up money-capital:** symmetric, with `MoneyCapitalTiedUp`. [§V: "It would take an additional capital of £450 to carry on the business on the same scale"]

- **Output-price shifts move RealisedValueDelta, not RevaluedCapital:** an `AffectingOutput` event changes what the capitalist receives but does not change the advance required for next round. Only `AffectingMeansOfProduction` and `AffectingLabourPower` events change `RevaluedCapital`. [§: implicit from Marx's structural treatment.]

- **Inventory revaluation does not realise gains until sale or consumption:** `InventoryRevaluation.DeltaPence` is recorded as paper but does not affect any surplus-value figure until the inventory leaves stock. At that point, the gain (if any) flows through `RealisedValueDelta`. [§: implicit; aligns with Ch. 6's distinction between stock and realised value.]

- **Price-fall case selection is exclusive:** for a given `ValueRevolutionEvent`, exactly one of `CaseSameScale`, `CaseExpandedScale`, `CaseLargerStock` is recorded as the realised outcome. The choice depends on the capitalist's actual behaviour, not deterministic. [Vol. II Ch. 4: "When value (prices) fall three cases are possible" — Marx lists them as alternatives.]

- **Price-rise case selection is exclusive:** symmetric for `CaseContractedScale`, `CaseAdditionalCapital`, `CaseAccumulationDrained`. [Vol. II Ch. 4: "reproduction no longer takes place on its normal scale (e.g., the working-day gets shorter); or additional money-capital must be employed … or the money-fund for accumulation, when one exists, is employed entirely or partially for the operation of the process of reproduction on its old scale instead of for the enlargement of this process."]

- **Speculation is documented but generates no value:** `SpeculativeHold` rows persist for analysis; any monetary gain realised when the speculation pays off is recorded as appropriation, NOT as new surplus-value. The `SurplusValuePence` figure of the affected `ProductiveCircuit` is unchanged. [§: implicit; Marx is emphatic throughout Vol. II that circulation does not create surplus-value.]

- **Compound adjustments:** over the events and inventory revaluations dated within the period (`YYYY`, `YYYY-Qn` or `YYYY-MM`; undated rows fall in none), `NetEffectPence == Σ RealisedValueDelta.DeltaPence + InventoryRevaluation.DeltaPence`. `RevaluationDeltaPence` is reported beside it, not added: a fall in input prices releases capital ("A sum of £360 is therefore released"), while a fall in the product's price loses it ("a portion of the capital is lost, and must consequently be made good by a new advance of money-capital").

- **The "M…M' lens" is uniquely affected differently from "P…P" / "C'…C'" lenses:** in M…M' (new-investment lens), a fall in MP-value reduces the money-capital needed to start a business of a given scale; in P…P and C'…C' (continuous-reproduction lens), it instead frees up the EXCESS over what the renewed business now needs. The same event has the same magnitude but the lens determines interpretation. [§: Marx is explicit at this point in Ch. 4 and Ch. 15.]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extends `internal/circulation` with the Ch. 15 algebra; schema migration `NNNNN_v2_ch15_price_revolution.sql` + seed `NNNNN_v2_ch15_seed.sql`). Touches `market-service` (read-only, for the price-shift trigger and the inventory queries).
- New domain types: `RevaluedCapital`, `RealisedValueDelta`, `InventoryRevaluation`, `SurplusAgainstOriginalAdvance` (method), `PriceFallCase`, `PriceRiseCase`, `SpeculativeHold`, `CompoundCapitalAdjustment`. Extension of `ValueRevolutionEvent` (Ch. 4) with `BasisPointsChange` and `RevaluedCapitalPence`.
- New HTTP endpoints (all under `/v1/price-revolutions` and proxied to simulation-engine):
  - `POST /v1/price-revolutions` — record a `ValueRevolutionEvent` with `affecting`, `basis_points_change`, `industrial_capital_id`, `occurred_at`.
  - `GET /v1/price-revolutions/{id}` — return the event plus all derived `RevaluedCapital`, `RealisedValueDelta`, `InventoryRevaluation` rows.
  - `POST /v1/price-revolutions/{id}/case` — record the chosen `PriceFallCase` or `PriceRiseCase` outcome.
  - `POST /v1/inventory-revaluations` — record an `InventoryRevaluation` directly (without an event trigger, for batch revaluations).
  - `POST /v1/speculative-holds` — register a `SpeculativeHold`.
  - `GET /v1/compound-adjustments?industrial_capital_id=&period=` — return the aggregate for the period.
- React: extend `web/src/types.ts`; add a Vol. II Ch. 15 panel at `web/src/chapters/vol2/Ch15PriceChanges.tsx` showing
  1. A "Price shock" toy: pick MP / labour-power / output, set the basis-points change, watch the `RevaluedCapital` and `RealisedValueDelta` rows propagate; the "set free / tied up" indicator flips.
  2. A side-by-side table of the three fall-cases and three rise-cases, with annotations describing the capitalist's choice in each.
  3. The Spinning Mill 1871 canonical example pre-loaded: 20% cotton drop / rise, showing the £74 set-free / tied-up amount.
  4. A "yearly compound" widget: feed multiple events, see `CompoundCapitalAdjustment.NetEffectPence` accumulate.
- Seed migration `NNNNN_v2_ch15_seed.sql`: four `ValueRevolutionEvent` rows (MP fall, MP rise, output fall, output catastrophic fall); their derived `RevaluedCapital` and `RealisedValueDelta` rows; two `InventoryRevaluation` rows (cotton stock revaluation, finished-yarn revaluation); one `SpeculativeHold` row; one `CompoundCapitalAdjustment` for the 1857-depression-year example. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch15` suffix. `00128` adds the three §V £900 variants; the compound adjustment is computed, not seeded.

### Explicitly deferred to later chapters

- **Annual rate of surplus-value with price-revolution adjustments** — Vol. II Ch. 16. Ch. 15's `SurplusAgainstOriginalAdvance` feeds Ch. 16 directly.
- **Profit-rate equalisation across spheres of different organic compositions** — Vol. III Part Two. Marx's note in Ch. 4 that price-shifts "tend to bring about an increase in prices, in short, serves as one of the causes of equalising profits" is fully developed in Vol. III, not here.
- **Prices of production vs values** — Vol. III. Ch. 15 stays within the value-form world; the price-of-production translation is Vol. III.
- **Insurance against price-revolution risk** — Vol. III.
- **The credit-system's role in absorbing price shocks** — Vol. III. Ch. 15 records the `PriceRiseCase: CaseAdditionalCapital` row but does not model where the additional capital comes from (Vol. III's bills-of-exchange, bank credit, etc.).
- **The relation between price-revolutions and crises** — Vol. III Part Five (crisis theory). Ch. 9 records `CrisisCyclePhase` annotations; Ch. 15 records the underlying price-revolution events; the connection is left for the crisis-theory chapter.
- **Foreign-trade price effects** (devaluation, terms-of-trade shifts) — out of scope; Vol. II abstracts from foreign trade.
- **Speculation theory proper** — out of scope. `SpeculativeHold` is recorded for completeness but Marx's full treatment of speculation lives in Vol. III.
- **Asymmetric MP-vs-labour-power price effects in detail** (labour-power price moves much more sluggishly than commodity prices) — Marx flags this briefly; not deeply modelled in Ch. 15.

## Amendments (capital-simulator#598)

The bridge to Ch. 16 does not create or destroy surplus-value: a price movement is `PriceTransferPence`, the adjusted figure is the realised gain `max(s + transfer, 0)`, and a fall beyond s is `CapitalLostPence`. Rates round half-up.
