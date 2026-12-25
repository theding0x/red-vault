---
volume: 2
chapter: 5
title: The Time of Circulation
status: proposed
primary_service: market-service
text: "[[05-the-time-of-circulation-8]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Total time of a circuit (= production time + circulation time) | `TurnoverTime` | type | `circulation` (market-service) | `IndustrialCapitalID`, `ProductionTimeNanos int64`, `CirculationTimeNanos int64`, `TotalNanos() int64`. Defined here as the sum; the analytical machinery (turnover-number, annual rate) is Vol. II Ch. 7 and Ch. 16. |
| Time of production (broader than labour-time) | `ProductionTime` | type | `circulation` | `LabourTimeNanos int64`, `LabourInterruptionNanos int64`, `LatentNanos int64`, `NaturalProcessNanos int64`. The chapter explicitly distinguishes these four sub-spans. |
| Time of circulation | `CirculationTime` | type | `circulation` | `SellingTimeNanos int64`, `BuyingTimeNanos int64`. Total is `SellingTimeNanos + BuyingTimeNanos`. |
| Phase of circulation | `CirculationPhase` | type | `circulation` | `type CirculationPhase string`; constants `PhaseSelling` (C—M), `PhaseBuying` (M—C). |
| Latent productive capital (MP held in readiness, not yet in process) | `LatentProductiveCapital` | type | `circulation` | `IndustrialCapitalID`, `Pence Pence`, `HeldAt time.Time`, `EnteredProductionAt *time.Time`. Distinct from Vol. II Ch. 2's `LatentMoneyCapital`: this is MP-in-readiness, not money-hoarded. |
| Natural-process span (production continues without labour) | `NaturalProcessSpan` | type | `circulation` | `IndustrialCapitalID`, `Process NaturalProcessKind`, `DurationNanos int64`, `StartedAt time.Time`. |
| Kind of natural process | `NaturalProcessKind` | type | `circulation` | `type NaturalProcessKind string`; constants `NaturalRipening`, `NaturalFermentation`, `NaturalTanning`, `NaturalDrying`, `NaturalOther`. |
| Selling phase (C—M) timing | `SellingPhase` | type | `circulation` | `IndustrialCapitalID`, `CommodityCircuitID`, `OpenedAt time.Time`, `ClosedAt *time.Time`, `Outcome SellingOutcome`. |
| Buying phase (M—C) timing | `BuyingPhase` | type | `circulation` | `IndustrialCapitalID`, `MoneyCircuitID`, `OpenedAt time.Time`, `ClosedAt *time.Time`, `MarketLocation string`. |
| Outcome of a selling phase | `SellingOutcome` | type | `circulation` | `type SellingOutcome string`; constants `OutcomeSold`, `OutcomeSpoiled`, `OutcomePartial`, `OutcomePending`. |
| Perishability window (absolute upper bound on selling time) | `Perishability` | type | `circulation` | `CommodityID`, `WindowNanos int64`. A `SellingPhase` whose `ClosedAt - OpenedAt > WindowNanos` produces `OutcomeSpoiled` and a value-loss event. |
| Spatial separation of selling-market and buying-market | `MarketSeparation` | type | `circulation` | `IndustrialCapitalID`, `SellingMarketID string`, `BuyingMarketID string`. When the IDs differ, the selling and buying phases may overlap in time but cannot share their `MarketLocation`. |
| Tendency-to-zero-circulation-time (theoretical limit, modelled as a target) | `CirculationCompressionTarget` | type | `circulation` | `IndustrialCapitalID`, `TargetCirculationNanos int64` (≥ 0). Marx's limit case ("payment on delivery in own MP") is `TargetCirculationNanos = 0`. Used by simulation-engine optimisation passes (deferred). |
| Time-of-circulation store contract | `TurnoverTimeStore` | type | `store` (market-service) | Interface: `Create` / `Get` / `List` / `RecordSellingPhase` / `RecordBuyingPhase` / `RecordLatentMP` / `RecordNaturalProcess` / `SetPerishability` |

## Fixtures

- **§intro** *"The duration of its sojourn in the sphere of production is its time of production, that of its stay in the sphere of circulation its time of circulation. The total time during which it describes its circuit is therefore equal to the sum of its time of production and its time of circulation."* → Spinning Mill 1871 turnover-time decomposition fixture: `TurnoverTime{ProductionTimeNanos: 7*24*60*60*1e9, CirculationTimeNanos: 7*24*60*60*1e9, TotalNanos: 14*24*60*60*1e9}` (a 1-week production cycle followed by a 1-week sale-and-purchase cycle; concrete durations are placeholder pending Ch. 7's calibration).

- **§intro** *"the grain, after it has been sown, the wine fermenting in the cellar, the labour-material of many factories, such as tanneries, where the material is exposed to the action of chemical processes."* → Three natural-process fixtures: `NaturalProcessSpan{Process: NaturalRipening, DurationNanos: 90*24*60*60*1e9}` (grain), `NaturalProcessSpan{Process: NaturalFermentation, DurationNanos: 14*24*60*60*1e9}` (wine), `NaturalProcessSpan{Process: NaturalTanning, DurationNanos: 30*24*60*60*1e9}` (leather). During each span, `ProductionTime.NaturalProcessNanos` accumulates while `LabourTimeNanos` does not.

- **§** *"That part of the latent productive capital is held in readiness only as a requisite for the productive process, such as cotton, coal, etc., in a spinning-mill, acts as a creator of neither products nor value. It is fallow capital"* → `LatentProductiveCapital{IndustrialCapitalID: spinningMill, Pence: 5000, HeldAt: t0, EnteredProductionAt: nil}` represents £50 of cotton stockpiled but not yet spun. While `EnteredProductionAt == nil`, no value is added by this capital, even though it counts toward `ProductionTime.LatentNanos`.

- **§** *"For instance, if a capitalist executes an order by the terms of which he receives payment on delivery of the product, and if this payment is made in his own means of production, the time of circulation approaches zero."* → Zero-circulation-time limit case: a `TurnoverTime{CirculationTimeNanos: 0}` is valid; the corresponding `SellingPhase` and `BuyingPhase` collapse into one atomic event with `OpenedAt == ClosedAt`. `CirculationCompressionTarget{TargetCirculationNanos: 0}` marks this as the asymptote.

- **§** *"C — M, the sale, is the most difficult part of its metamorphosis and that therefore under ordinary conditions it takes up the greater part of its time of circulation."* → Asymmetry-of-circulation-phases fixture: a `TurnoverTime` where `SellingTimeNanos > BuyingTimeNanos` is the default; an inverted case (where MP is hard to procure and outsells the commodity) is allowed but flagged via `MarketSeparation` / `BuyingPhase.MarketLocation` for cross-checking.

- **§** *"The more perishable a commodity is and the greater the absolute restriction of its time of circulation as commodity on account of its physical properties, the less is it suited to be an object of capitalist production. Such a commodity can come within its grasp only in thickly populated districts or to the extent that improved transportation eliminate distance."* → Perishability test fixtures: `Perishability{CommodityID: milk, WindowNanos: 2*24*60*60*1e9}` (2-day window), `Perishability{CommodityID: beer, WindowNanos: 7*24*60*60*1e9}`, `Perishability{CommodityID: yarn, WindowNanos: 0}` where 0 means "no perishability constraint within sim horizon". A `SellingPhase` whose elapsed time exceeds `WindowNanos` triggers `OutcomeSpoiled` and a value-loss event.

## Invariants

- **Production time and circulation time are mutually exclusive:** for any active span in a `TurnoverTime`, the same capital cannot accrue `ProductionTimeNanos` and `CirculationTimeNanos` simultaneously. `RecordSellingPhase()` while `ProductionTime` is open returns `ErrConcurrentProductionAndCirculation`. [§: "Time of circulation and time of production mutually exclude each other"]

- **Production time decomposes into four exhaustive sub-spans:** `ProductionTime.TotalNanos() == LabourTimeNanos + LabourInterruptionNanos + LatentNanos + NaturalProcessNanos`. The four sub-spans partition the production time without overlap. [§: "The time of production of the means of production in general comprises, therefore, 1) the time during which they function as means of production … 2) the stops during which the process of production … is interrupted; 3) the time during which they are held in readiness"]

- **Circulation time decomposes into selling-time and buying-time:** `CirculationTime.TotalNanos() == SellingTimeNanos + BuyingTimeNanos`. [§: "its time of circulation is likewise divided into two parts, viz.: the time it requires for its conversion from commodities into money, and that which it requires for its conversion from money into commodities"]

- **Only labour-time within production-time creates surplus-value:** the surplus-value rate computed in Ch. 16 uses `LabourTimeNanos`, not `ProductionTime.TotalNanos()`. `LabourInterruptionNanos`, `LatentNanos`, and `NaturalProcessNanos` contribute zero to value-creation. [§: "in none of these cases do the means of production function as absorbers of labour. And if they do not absorb labour, they do not absorb surplus-labour, either"]

- **Constant capital transfers its value across the entire production-time, not only the labour-time:** the value of machinery, buildings, and stored MP is transferred to the product over their full lifetime of being held at the production site, even during interruptions and natural-process phases. (This sets up the fixed-vs-circulating accounting of Ch. 8.) [§: "The total value which this part of capital adds to the product is determined by its average durability; it loses value, because it loses its use-value, both during the time that it performs its functions as well as during that in which it does not."]

- **Circulation time is a negative bound on surplus-value production:** longer `CirculationTimeNanos` ⇒ smaller fraction of capital functioning as productive capital in a given calendar period. Modeled as: `IndustrialCapital.ActiveFractionBasisPoints == 10000 * ProductionTimeNanos / TurnoverTime.TotalNanos()`. [§: "A capital's time of circulation therefore limits, generally speaking, its time of production and hence its process of generating surplus-value."]

- **Circulation time can collapse to zero in the ideal case:** `CirculationTime{SellingTimeNanos: 0, BuyingTimeNanos: 0}` is a valid configuration when `CirculationCompressionTarget.TargetCirculationNanos == 0` is achievable (e.g., payment-on-delivery in MP form). [§: "if this payment is made in his own means of production, the time of circulation approaches zero"]

- **Perishability is an absolute upper bound on selling-time:** if `SellingPhase.ClosedAt - OpenedAt > Perishability.WindowNanos`, the outcome is forced to `OutcomeSpoiled` and the entire `CommodityCapital.Total()` is recorded as a value-loss event; surplus-value realised is zero. [§: "The limit of the circulation time of a commodity-capital imposed by the spoiling of the body of the commodity is the absolute limit of this part of the time of circulation"]

- **Selling-time exceeds buying-time under ordinary conditions:** the default fixture has `SellingTimeNanos > BuyingTimeNanos` because C—M is harder than M—C; inversions are admissible but logged. [§: "C — M, the sale, is the most difficult part of its metamorphosis"]

- **Spatial separation does not change the time-decomposition:** `MarketSeparation` may put the selling- and buying-market in different `MarketLocation`s, but `CirculationTime.TotalNanos()` is still the sum of `SellingTimeNanos + BuyingTimeNanos`. [§: "C — M and M — C may be separate not only in time but also in space"]

## Scope

### This chapter builds

- Services: `market-service` (primary — new `internal/circulation` package, `TurnoverTimeStore`, new HTTP endpoints, schema migration `NNNNN_v2_ch05_circulation_time.sql` + seed `NNNNN_v2_ch05_seed.sql`). Read-only references to Ch. 4's `IndustrialCapital` and Ch. 3's `CommodityCircuit` via gateway-proxied lookups.
- New domain types: `TurnoverTime`, `ProductionTime`, `CirculationTime`, `CirculationPhase`, `LatentProductiveCapital`, `NaturalProcessSpan`, `NaturalProcessKind`, `SellingPhase`, `BuyingPhase`, `SellingOutcome`, `Perishability`, `MarketSeparation`, `CirculationCompressionTarget`.
- New HTTP endpoints (all prefixed `/v1/turnover-time` and proxied to market-service):
  - `POST /v1/turnover-time` — create a `TurnoverTime` for an `industrial_capital_id`.
  - `GET /v1/turnover-time/{id}` — fetch with full decomposition.
  - `POST /v1/turnover-time/{id}/labour-time` — add a `LabourTime` increment.
  - `POST /v1/turnover-time/{id}/labour-interruption` — add an interruption increment.
  - `POST /v1/turnover-time/{id}/latent-mp` — register `LatentProductiveCapital` (MP-in-readiness with `pence`, `held_at`).
  - `POST /v1/turnover-time/{id}/natural-process` — register a `NaturalProcessSpan` with `process` and `duration_nanos`.
  - `POST /v1/turnover-time/{id}/selling-phase` — open or close a `SellingPhase`; close records `outcome`.
  - `POST /v1/turnover-time/{id}/buying-phase` — open or close a `BuyingPhase`.
  - `POST /v1/perishability` — register a `Perishability{commodity_id, window_nanos}`.
  - `POST /v1/market-separation` — register `MarketSeparation` for an `industrial_capital_id`.
  - `GET /v1/turnover-time/{id}/active-fraction` — return `ActiveFractionBasisPoints` = 10000 × ProductionTime / TurnoverTime.
- React: add the new types to `web/src/types.ts`; add a Vol. II Ch. 5 panel at `web/src/chapters/vol2/Ch05TimeOfCirculation.tsx` showing
  1. A stacked-bar visualisation of one `TurnoverTime`: production-time (subdivided into labour / interruption / latent / natural-process) and circulation-time (subdivided into selling / buying), proportionally scaled.
  2. Three natural-process examples (grain ripening, wine fermenting, leather tanning) with their canonical durations.
  3. A "perishability cliff" widget: a `SellingPhase` timer counts down against a configurable `Perishability.WindowNanos`; once the timer expires, the commodity flips to `OutcomeSpoiled`.
  4. A toggle that collapses `CirculationTimeNanos` to 0 (the payment-on-delivery limit case), showing the corresponding rise in `ActiveFractionBasisPoints`.
- Seed migration `NNNNN_v2_ch05_seed.sql`: one `TurnoverTime` for the Spinning Mill 1871 industrial capital; three `NaturalProcessSpan` exemplars (grain, wine, leather), each on its own `TurnoverTime` (they are three different branches, none of them spinning); two `Perishability` rows (milk = 2 days, beer = 7 days, yarn = none); one `LatentProductiveCapital` row (£50 cotton stockpile). Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch05` suffix.

### Explicitly deferred to later chapters

- **Costs of circulation** (storage agents, salespeople, book-keeping that absorb surplus-value without creating value) — Vol. II Ch. 6. Ch. 5 names the agents and says they must be paid out of surplus-value; the accounting lives in Ch. 6.
- **Transportation as a productive industry that DOES add value** (the spatial-displacement use-value) — Vol. II Ch. 6, §III.
- **Turnover-time formulas, turnover-number n, and the annual rate of surplus-value** — Vol. II Ch. 7 and Ch. 16. Ch. 5 introduces `TurnoverTime` as a structure; the analytic relations are Ch. 7+.
- **Fixed vs. circulating capital decomposition** — Vol. II Ch. 8. Ch. 5 says constant capital "transfers value over its average durability" but doesn't formalise the fixed/circulating split.
- **Working period** (the connected working-days needed for one finished commodity) — Vol. II Ch. 12. Distinct from the production-time spans of Ch. 5.
- **A deeper, Part-Two analytical re-treatment of circulation time** — Vol. II Ch. 14. Ch. 14 will revisit and refine these types, especially around spatial-separation costs and communication-lag.
- **Effects of price changes mid-circulation on the value-magnitudes carried** — Vol. II Ch. 15. Ch. 5 abstracts from this: "this change in the value of the elements of production will be discussed later on".
- **Selling-time costs as a barrier to entry concentrating production in big money-capitalists' hands** — Vol. III Part Four (merchant's capital).
- **Distortions in Political Economy that misattribute circulation-time effects to value-creation** — Marx flags three (profit-equalisation, turnover confusion, conversion-into-variable-capital) but the analytical refutations land in Vol. II Ch. 16 and Vol. III.
