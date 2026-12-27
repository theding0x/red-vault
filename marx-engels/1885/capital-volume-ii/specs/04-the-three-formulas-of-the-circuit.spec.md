---
volume: 2
chapter: 4
title: The Three Formulas of the Circuit
status: proposed
primary_service: simulation-engine
text: "[[04-the-three-formulas-of-the-circuit]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Industrial capital as the unity of M…M', P…P, C'…C' | `IndustrialCapital` | type | `circulation` (simulation-engine) | Root aggregate that owns one `MoneyCircuit` (Ch. 1), one `ProductiveCircuit` (Ch. 2), and one `CommodityCircuit` (Ch. 3) view of the same advanced capital. Parts of the capital occupy all three stages simultaneously. |
| Industrial-capital identity | `IndustrialCapitalID` | type | `circulation` | `type IndustrialCapitalID string`; 96-bit hex via `NewIndustrialCapitalID()` (`crypto/rand`). The owning agent's reference. |
| A divided share of capital currently in one stage | `CapitalPart` | type | `circulation` | `IndustrialCapitalID`, `Pence Pence`, `Stage CapitalStage`, `EnteredStageAt time.Time`. Several parts of the same capital exist at the same time, each at a different stage — Marx's *Nebeneinander*. |
| Stage of a capital part (one of the three functional forms) | `CapitalStage` | type | `circulation` | `type CapitalStage string`; constants `StageMoney`, `StageProduction`, `StageCommodity`. The same constants are shared with the three circuit types. |
| Stage distribution snapshot | `StageDistribution` | type | `circulation` | `IndustrialCapitalID`, `At time.Time`, `MoneyPence`, `ProductionPence`, `CommodityPence`. The sum of the three equals `IndustrialCapital.TotalPence`. |
| Stagnation (interruption at one stage that propagates) | `StageBlock` | type | `circulation` | `IndustrialCapitalID`, `Stage CapitalStage`, `Reason StageBlockReason`, `OpenedAt time.Time`, `ClosedAt *time.Time`. While `ClosedAt == nil`, new parts trying to enter `Stage` are deferred. |
| Reason a stage is blocked | `StageBlockReason` | type | `circulation` | `type StageBlockReason string`; constants `BlockUnsoldCommodity`, `BlockMissingMeansOfProduction`, `BlockDelayedMoneyReturn` |
| Value-revolution event (price change to MP or output) | `ValueRevolutionEvent` | type | `circulation` | `IndustrialCapitalID`, `Affecting` (`MeansOfProduction` \| `LabourPower` \| `Output`), `DirectionPence` (signed delta), `OccurredAt`. Triggers `MoneyCapitalSetFree` or `MoneyCapitalTiedUp` records. Validation logic detailed in Vol. II Ch. 15. |
| Money-capital set free by falling input prices | `MoneyCapitalSetFree` | type | `circulation` | `ValueRevolutionEventID`, `IndustrialCapitalID`, `AmountPence`. Records the surplus money-capital that becomes idle when MP cheapens. |
| Money-capital tied up by rising input prices | `MoneyCapitalTiedUp` | type | `circulation` | `ValueRevolutionEventID`, `IndustrialCapitalID`, `AmountPence`. Records the additional money-capital required when MP appreciates. |
| Metamorphosis interlock (one capital's M—C is another's C—M, AS CAPITAL) | `MetamorphosisInterlock` | type | `circulation` | `BuyerIndustrialCapitalID`, `SellerIndustrialCapitalID`, `Pence`, `OccurredAt`. Distinct from plain commodity-metamorphosis intersection: only fires when the seller's commodity is itself capital-form. |
| Origin of MP entering a circuit (capitalist or non-capitalist) | `MPSourceOrigin` | type | `circulation` | `type MPSourceOrigin string`; constants `OriginCapitalist`, `OriginNonCapitalistProducer`, `OriginMerchant`, `OriginIndependentLabourer`, `OriginImport`. Extends Ch. 3's `MeansOfProductionSourceKind`. |
| Organic composition snapshot | `OrganicComposition` | type | `circulation` | `ConstantPence Pence`, `VariablePence Pence`. Methods `Total() Pence`, `RatioBasisPoints() int64` (= 10000 * c / v, integer). No `float64`. |
| Supply-demand imbalance | `SupplyDemandImbalance` | type | `circulation` | `IndustrialCapitalID`, `Period`, `DemandPence Pence` (= c + v), `SupplyPence Pence` (= c + v + s), `ExcessPence Pence` (= s). Class-level aggregation provided by an `/aggregate` endpoint. |
| Mode of economy (natural / money / credit) | `EconomyMode` | type | `circulation` | `type EconomyMode string`; constants `EconomyNatural`, `EconomyMoney`, `EconomyCredit`. `EconomyCredit` implies the system also satisfies `EconomyMoney`. |
| Sinking fund for fixed capital | `SinkingFund` | type | `circulation` | `IndustrialCapitalID`, `FixedCapitalPence`, `LifetimeYears int64`, `AnnualPaymentPence Pence`, `AccumulatedPence Pence`. Ch. 4 introduces the concept; the fixed-vs-circulating decomposition lives in Vol. II Ch. 8. |
| Industrial-capital store contract | `IndustrialCapitalStore` | type | `store` (simulation-engine) | Interface: `Create` / `Get` / `List` / `RecordPart` / `Snapshot` / `OpenBlock` / `CloseBlock` / `RecordValueRevolution` / `RecordInterlock` |

## Fixtures

- **§Meeting of Demand and Supply** *"if the composition of his commodity-capital is 80c + 20v + 20s, his demand is equal to 80c + 20v, hence, considered from the angle of the value it contains, one-fifth smaller than his supply."* → Test fixture for `SupplyDemandImbalance`: `OrganicComposition{ConstantPence: 8000, VariablePence: 2000}`, `s = 2000`. `SupplyDemandImbalance{DemandPence: 10000, SupplyPence: 12000, ExcessPence: 2000}`. The demand-vs-supply ratio is exactly 5:6.

- **§Meeting of Demand and Supply** *"Let the total capital of the capitalist be £5,000, of which £4,000 is fixed and £1,000 circulating capital; let this 1,000 be composed of 800c plus 200v, as assumed above. His circulating capital must be turned over five times a year for his total capital to turn over once. His commodity-product is then equal to £6,000."* → Test fixture for `IndustrialCapital` annual computation: `TotalPence: 500000`, `FixedPence: 400000`, `CirculatingPence: 100000` (= 80000 c + 20000 v), `TurnoverPerYear: 5`. Annual supply = 600000 pence (£6,000). The supply / demand ratio (5:6) is preserved across the turnover.

- **§Meeting of Demand and Supply (sinking fund)** *"Suppose his fixed capital has to be renewed in 10 years. So the capitalist pays every year one-tenth, or £400, into a sinking fund"* → `SinkingFund{FixedCapitalPence: 400000, LifetimeYears: 10, AnnualPaymentPence: 40000}`. After year 1, `AccumulatedPence == 40000` and `IndustrialCapital`'s effective fixed-capital balance is `360000 + 40000` (still adding up to 400000 — the fund replaces the depreciated fraction).

- **§intro** *"Suppose that the 10,000 lbs. of yarn are the weekly product of some spinner. These 10,000 lbs. of yarn leave the sphere of production entirely and enter the sphere of circulation"* → `StageDistribution` snapshot at end of production week: for the Spinning Mill 1871 `IndustrialCapital`, three weekly cohorts exist simultaneously — one in `StageProduction` (this week's spinning), one in `StageCommodity` (last week's yarn awaiting sale), one in `StageMoney` (the week before's proceeds being reinvested in cotton). `MoneyPence + ProductionPence + CommodityPence == TotalPence`.

- **§intro** *"If for instance C' — M' as far as one part is concerned, if the commodity cannot be sold, then the circuit of this part is interrupted and no replacement by its means of reproduction takes place; the succeeding parts, which emerge from the process of production in the shape of C', find the change of their functions blocked by their predecessors."* → Test fixture for stagnation propagation: `OpenBlock(spinningCapital, StageMoney, BlockUnsoldCommodity)` at t0; at t0 + Δ a new `CapitalPart` exiting production with `Stage: StageCommodity` cannot transition to `StageMoney` until the block is closed: a part recorded in the blocked stage returns `ErrStageBlocked`. Once the block has been open longer than `StagnationToleranceTicks` (one tick = one day), `IndustrialCapital.Status` reads `Halted`; closing it restores `Active`.

- **§middle** *"the spinning-mill owner, yarn is partly replaced by coal. One part of his capital exists in the form of money and is converted into the form of commodities, while the capital of the capitalist producer of coal is in the form of commodities and is therefore converted into the form of money"* → Test fixture for `MetamorphosisInterlock`: spinningMill buys coal worth £37 from a coalMine; `MetamorphosisInterlock{BuyerIndustrialCapitalID: spinningMill, SellerIndustrialCapitalID: coalMine, Pence: 3700}`. Compare with the case where the spinning mill buys cotton from an independent peasant (`OriginIndependentLabourer`): no interlock fires (`MetamorphosisInterlock` requires both sides to be capital-form).

- **§Natural Money and Credit Economy** *"The so-called credit-economy is merely a form of the money-economy"* → `EconomyMode` transition fixture: `EconomyCredit` set on any `IndustrialCapital` must also leave `EconomyMoney` true. A move from `EconomyNatural` to `EconomyCredit` without an intermediate `EconomyMoney` returns `ErrCreditWithoutMoneyEconomy`.

## Invariants

- **One C′, three circuits (#599):** every circuit an `IndustrialCapital` names exists, and those that have recorded a C′ record the same c + v and the same s; otherwise `ErrDivergentCommodityCapital`. The three forms are moments of one capital, so a difference among them is not a second point of view but a second capital. Unnamed circuits are not compared.

- **The three circuits coexist:** for any `IndustrialCapital` in steady state (i.e., not at first investment), the most recent `StageDistribution` has `MoneyPence > 0 && ProductionPence > 0 && CommodityPence > 0`. [§intro, "every individual industrial capital is present simultaneously in all three circuits"]

- **Parts and snapshots:** recorded `CapitalPart`s never exceed `TotalPence`. A part moves only into the next form (M → P → C′ → M), whole or in part, and not into a blocked stage; when the parts account for the whole capital a move records the new `StageDistribution`, and accumulation enlarges the parts with the capital. A snapshot posted with no amounts is computed from the parts (only when they account for the whole capital). Stated amounts must agree with them: equal when the parts account for the whole capital, and at least the parts' sum in each stage otherwise.

- **Steady state is enforced:** when the parts (or the previous distribution) hold all three forms and no `StageBlock` is open, a move or snapshot that would empty one is refused (`ErrStagesNotCoexisting`). A first investment and a stagnating capital are not so bound.

- **Total capital is conserved across stages:** `StageDistribution.MoneyPence + ProductionPence + CommodityPence == IndustrialCapital.TotalPence` at every snapshot. [§intro, "the magnitude of the available capital determines the dimensions of the process of production"]

- **Stagnation in one stage propagates to others within bounded time:** an open `StageBlock` of duration > `IndustrialCapital.StagnationToleranceTicks` (one tick = one day; 0 sets no bound) flips the capital's `Status` to `Halted`. The status is derived from the open blocks when the capital is read. [§intro, "Every stagnation in succession carries disorder into co-existence, every stagnation in one stage causes more or less stagnation in the entire circuit"]

- **Value revolutions tie up or set free money-capital symmetrically:** a `ValueRevolutionEvent` with `DirectionPence > 0` and `Affecting` = `MeansOfProduction` or `LabourPower` (the elements of productive capital; `Output` revalues the commodity-capital and produces neither row) produces exactly one `MoneyCapitalTiedUp` row of equal magnitude; with `DirectionPence < 0` it produces a `MoneyCapitalSetFree` row of magnitude `|DirectionPence|`. [§: "When value (prices) fall three cases are possible: … a part of the money-capital existing hitherto is set free. … The opposite occurs if the value of the elements of replacement of a commodity-capital increases."]

- **Supply structurally exceeds demand by exactly the surplus-value:** `SupplyDemandImbalance.SupplyPence - DemandPence == ExcessPence` and `ExcessPence == Turnovers × ProductiveCircuit` surplus-value (the ValueSurplus of its C′), with `DemandPence == Turnovers × (c + v)`. A record names the capital's productive circuit and the number of its turnovers that fall in the period (default 1); stated c, v or s that differ are refused, as is a circuit with no C′. Rows seeded before this carry Marx's or the Atlas's own magnitudes and name no circuit, and accumulation clears the link on a row it enlarges. [§Meeting of Demand and Supply, "if the composition of his commodity-capital is 80c + 20v + 20s, his demand is equal to 80c + 20v, hence, considered from the angle of the value it contains, one-fifth smaller than his supply"]

- **Demand for labour equals variable capital exactly:** `IndustrialCapital.LabourDemandPence == OrganicComposition.VariablePence`. (Hoarding by labourers is explicitly excluded — Marx flags it as a credit-related deviation.) [§Meeting of Demand and Supply, "this demand is equal to v and not one iota greater"]

- **Metamorphosis interlocks require both sides to be capital-form:** `RecordInterlock` returns `ErrInterlockCounterparty` unless the seller is another recorded `IndustrialCapital`, and `ErrNonCapitalCounterparty` if the seller's `MPSourceOrigin` is `OriginIndependentLabourer` or `OriginNonCapitalistProducer`. Plain commodity intertwining is not a capital-interlock. [§middle, "It is always M — C on one side and C — M on the other, but not always an intermingling of metamorphoses of capitals"]

- **MP-source origin does not determine the validity of the circuit:** an `IndustrialCapital` whose MP comes from non-capitalist producers, merchants, or imports still satisfies all Ch. 1–3 invariants. The form of the circulation absorbs the non-capitalist input. [§middle, "as commodities and money they come face to face with the money and commodities in which the industrial capital presents itself and enter as much into its circuit"]

- **Credit economy presupposes money economy:** `EconomyMode == EconomyCredit` ⇒ `EconomyMode != EconomyNatural` and the system must have transitioned through `EconomyMoney` first. [§Natural Money and Credit Economy, "the so-called credit-economy is merely a form of the money-economy"]

- **Sinking-fund payment preserves fixed-capital nominal magnitude over the lifetime:** `SinkingFund.AnnualPaymentPence * LifetimeYears == FixedCapitalPence` exactly (a capital that does not divide is refused), and a tick on a full fund returns `ErrSinkingFundComplete`. After year n, the fund's accumulation plus the un-depreciated fixed capital equals the original fixed-capital magnitude. [§Meeting of Demand and Supply, "he pays every year one-tenth, or £400, into a sinking fund and thus has only a value of £3,600 of fixed capital left plus £400 in money"]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extends `internal/circulation` with the synthesising `IndustrialCapital` aggregate and the supply-demand / value-revolution machinery; new schema migration `NNNNN_v2_ch04_industrial_capital.sql` + seed `NNNNN_v2_ch04_seed.sql`). No other service is touched.
- New domain types: `IndustrialCapital`, `IndustrialCapitalID`, `CapitalPart`, `CapitalStage`, `StageDistribution`, `StageBlock`, `StageBlockReason`, `ValueRevolutionEvent`, `MoneyCapitalSetFree`, `MoneyCapitalTiedUp`, `MetamorphosisInterlock`, `MPSourceOrigin`, `OrganicComposition`, `SupplyDemandImbalance`, `EconomyMode`, `SinkingFund`.
- New HTTP endpoints (all prefixed `/v1/industrial-capitals` and proxied to simulation-engine):
  - `POST /v1/industrial-capitals` — create an `IndustrialCapital` aggregating one `MoneyCircuit`, one `ProductiveCircuit`, one `CommodityCircuit`; accepts `agent_id`, `total_pence`, `economy_mode`, `stagnation_tolerance_ticks`.
  - `GET /v1/industrial-capitals/{id}` — return the aggregate with the most recent `StageDistribution`, open `StageBlock`s, and the linked circuit IDs.
  - `GET /v1/industrial-capitals` — list, optional `?agent_id=`, `?status=`, `?economy_mode=`.
  - `POST /v1/industrial-capitals/{id}/parts` — register a `CapitalPart` at a stage with a magnitude.
  - `POST /v1/industrial-capitals/{id}/parts/{partId}/move` — pass a part, or `pence` of it, into the next form.
  - `POST /v1/industrial-capitals/{id}/snapshot` — compute and persist a `StageDistribution`.
  - `POST /v1/industrial-capitals/{id}/blocks` — open a `StageBlock`; `PATCH /v1/industrial-capitals/{id}/blocks/{blockId}` — close it.
  - `POST /v1/industrial-capitals/{id}/value-revolutions` — record a `ValueRevolutionEvent`; server emits the corresponding `MoneyCapitalSetFree` or `MoneyCapitalTiedUp` row.
  - `POST /v1/industrial-capitals/{id}/interlocks` — record a `MetamorphosisInterlock` against another industrial-capital ID.
  - `GET /v1/industrial-capitals/{id}/supply-demand?period=` — compute `SupplyDemandImbalance` for the period.
  - `GET /v1/industrial-capitals/aggregate/supply-demand?period=` — class-level aggregation of `SupplyDemandImbalance` across all capitals.
  - `POST /v1/industrial-capitals/{id}/sinking-fund` — set up the sinking fund; `PATCH …/sinking-fund/tick` — book one annual payment.
- React: extend `web/src/types.ts` with the synthesising types; add a Vol. II Ch. 4 panel at `web/src/chapters/vol2/Ch04ThreeFormulas.tsx` showing
  1. The three formulas (I, II, III) side by side at the top — clicking each takes the user to the corresponding Ch. 1 / 2 / 3 panel.
  2. A live `StageDistribution` strip showing the Spinning Mill 1871 capital's parts distributed across `StageMoney` / `StageProduction` / `StageCommodity` over a rolling window of weeks.
  3. A `SupplyDemandImbalance` bar chart showing the 5:6 ratio, with the surplus highlighted.
  4. A "Stagnation" toy: a button that opens a `StageBlock` on `StageMoney`; the strip turns red downstream as parts pile up.
- Seed migration `NNNNN_v2_ch04_seed.sql`: one `IndustrialCapital` Spinning Mill 1871 aggregating the existing Ch. 1 / 2 / 3 seed circuits; one three-week `StageDistribution` history; one `SupplyDemandImbalance` row for the canonical 80c+20v+20s composition; one `SinkingFund` row with `FixedCapitalPence: 400000` and `LifetimeYears: 10`. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch04` suffix.

### Explicitly deferred to later chapters

- **Time of circulation as quantified turnover-time component** — Vol. II Ch. 5 and Ch. 14. Ch. 4 names the *Nacheinander* / *Nebeneinander* duality and the role of velocity but defers the formula `TurnoverTime = ProductionTime + CirculationTime` to Ch. 7.
- **Costs of circulation (storage, transport, book-keeping)** that explain why interlocks aren't free — Vol. II Ch. 6.
- **Turnover number n and the annual rate of surplus-value** — Vol. II Ch. 7 and Ch. 16. Ch. 4 introduces 5x turnover as a fixture but the analytical machinery lives later.
- **Fixed vs. circulating capital decomposition** — Vol. II Ch. 8. Ch. 4 flags `SinkingFund` for the fixed component but the fixed/circulating typology is Ch. 8.
- **History of theory on fixed vs. circulating capital** — Vol. II Ch. 10 (Physiocrats, Smith) and Ch. 11 (Ricardo).
- **Working period vs. production time** — Vol. II Ch. 12–13.
- **Value-revolution validation logic** (the actual rules that compute `MoneyCapitalTiedUp` vs `MoneyCapitalSetFree` from a price-shift event) — Vol. II Ch. 15. Ch. 4 names the events and reserves the types; Ch. 15 fills in the algebra.
- **Turnover of variable capital and the v-specific annual rate** — Vol. II Ch. 16.
- **Reproduction of total social capital (Departments I + II)** — Vol. II Ch. 18–21. Ch. 4's `SupplyDemandImbalance` aggregate endpoint is the entry point but the two-department machinery is the keystone of Ch. 20–21.
- **Merchant's capital and credit machinery proper** — Vol. III. Ch. 4 mentions both; `EconomyMode` records the system state but the modelling of merchants and credit lives in Vol. III.
