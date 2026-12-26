---
volume: 2
chapter: 8
title: Fixed Capital and Circulating Capital
status: proposed
primary_service: simulation-engine
text: "[[08-fixed-capital-and-circulating-capital]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Fixed vs circulating capital (form-distinction within productive capital) | `CapitalKind` | type | `composition` (new pkg in simulation-engine) | `type CapitalKind string`; constants `KindFixed`, `KindCirculating`. Applies only to `ProductiveCapital` components — never to money-capital or commodity-capital (Marx is emphatic). |
| Component of productive capital with a kind and a role | `CapitalComponent` | type | `composition` | `CapitalComponentID`, `IndustrialCapitalID`, `Kind CapitalKind`, `Role RoleInProcess`, `Pence Pence`, `EnteredAt time.Time`. The kind follows the manner in which value circulates: instruments of labour are fixed; raw and auxiliary materials are circulating unless `TransfersValuePiecemeal`; labour-power is circulating. |
| Component identity | `CapitalComponentID` | type | `composition` | `type CapitalComponentID string`; 96-bit hex via `NewCapitalComponentID()` (`crypto/rand`). |
| Role in the labour-process | `RoleInProcess` | type | `composition` | `type RoleInProcess string`; constants `RoleInstrumentOfLabour`, `RoleRawMaterial`, `RoleAuxiliaryMaterial`, `RoleLabourPower`. The role determines `Kind` via a fixed map (see invariants). |
| Fixed-capital item (machine, building, beast of toil) | `FixedCapitalItem` | type | `composition` | `FixedCapitalItemID`, `CapitalComponentID`, `Description string`, `PencePurchased Pence`, `ServiceLifeMinutes int64`, `PurchasedAt time.Time`, `RetiredAt *time.Time`. The instrument-of-labour itself; the bodily form. |
| Fixed-capital item identity | `FixedCapitalItemID` | type | `composition` | `type FixedCapitalItemID string`; 96-bit hex. |
| Wear-and-tear: periodic transfer of fixed-capital value to product | `WearAndTear` | type | `composition` | `FixedCapitalItemID`, `Pence Pence`, `PeriodCoveredMinutes int64`, `CalculatedAt time.Time`, `Cause WearCause`. Linear default; sub-classes overridable per item (e.g., quadratic in speed for rails). |
| Cause of wear (use, natural forces, moral depreciation) | `WearCause` | type | `composition` | `type WearCause string`; constants `WearUse` (use proportional), `WearAtmospheric` (rot, weather), `WearMoralDepreciation` (cheapening of equivalent instruments on the market). |
| Sinking fund for one fixed-capital item | `SinkingFundForItem` | type | `composition` | `FixedCapitalItemID`, `AccumulatedPence Pence`, `TargetPence Pence` (= `FixedCapitalItem.PencePurchased`). Distinct from Vol. II Ch. 4's `SinkingFund` (which is system-wide). |
| Repair (running maintenance vs large capitalised) | `Repair` | type | `composition` | `FixedCapitalItemID`, `Kind RepairKind`, `Pence Pence`, `OccurredAt time.Time`, `ServiceLifeExtensionMinutes int64`. Large repairs extend `ServiceLifeMinutes`; running repairs don't. |
| Kind of repair | `RepairKind` | type | `composition` | `type RepairKind string`; constants `RepairRunning` (cleaning, lubrication; part of circulating cost), `RepairLarge` (capitalised; adds to advanced fixed-capital and extends service life). |
| Subcomponent of a fixed-capital item with its own lifetime | `FixedCapitalSubcomponent` | type | `composition` | `FixedCapitalItemID`, `Name string`, `Pence Pence`, `ServiceLifeMinutes int64`, `LastReplacedAt time.Time`. For aggregates like railways where rails wear in 20y but earthworks in 100y. |
| Circulating-capital cycle (one full replacement of a circulating component) | `CirculatingCycle` | type | `composition` | `CapitalComponentID` (must be `KindCirculating`), `StartedAt time.Time`, `EndedAt time.Time`, `Pence Pence`. Many `CirculatingCycle` rows happen within one `FixedCapitalItem.ServiceLifeMinutes`. |
| Reinvestment of sinking-fund into improved instruments (intensive/extensive expansion) | `SinkingFundReinvestment` | type | `composition` | `SinkingFundForItemID`, `Pence`, `Kind ReinvestmentKind` (`Intensive` \| `Extensive`), `OccurredAt time.Time`. Marx's note that this is reproduction-on-extended-scale not from surplus-value accumulation. |
| Reinvestment kind | `ReinvestmentKind` | type | `composition` | `type ReinvestmentKind string`; constants `ReinvestmentIntensive` (more effective MP), `ReinvestmentExtensive` (more MP). |
| Composition store contract | `CompositionStore` | type | `store` (simulation-engine) | Interface: `CreateComponent` / `GetComponent` / `ListComponents` / `RegisterFixedItem` / `RecordWear` / `RecordRepair` / `RecordSubcomponent` / `RecordCirculatingCycle` / `RecordReinvestment` |

## Fixtures

- **§I** *"If a machine worth £10,000 lasts for, say, a period of ten years, then the period of turnover of the value originally advanced for it amounts to ten years."* → Canonical 10-year machine fixture: `FixedCapitalItem{PencePurchased: 1000000, ServiceLifeMinutes: 10 * 525600}`. `WearAndTear` per year = `100000 pence` (linear); per minute = `100000 / 525600 ≈ 0.19 pence/min`. After 10 years, `SinkingFundForItem.AccumulatedPence == 1000000`.

- **§I** *"If of two machines of equal value one wears out in five years and the other in ten, then the first yields twice as much value in the same time as the second."* → Comparative wear-rate fixture: two `FixedCapitalItem`s both `PencePurchased: 1000000`; one has `ServiceLifeMinutes: 5 * 525600`, the other `10 * 525600`. The first's `WearAndTear.Pence / period == 2× the second's` for any equal `period`. Test asserts this exact 2× ratio.

- **§II (railway)** *"Originally in the construction of modern railways it was the prevailing opinion … that a railway would last a century … But it was soon found that the life of a rail … did not exceed an average of 20 years. … The life-time of wooden sleepers was from 12 to 15 years. … The life of a locomotive was estimated in 1867 to be about 10 to 12 years."* → Railway sub-component fixture: a single `FixedCapitalItem{Description: "British Railway, mid-1860s"}` with `FixedCapitalSubcomponent` rows: `{Name: "earthworks", ServiceLifeMinutes: 100 * 525600}` (decoupled from typical wear), `{Name: "rails (iron)", ServiceLifeMinutes: 20 * 525600}`, `{Name: "steel rails", Pence: 2x iron, ServiceLifeMinutes: > 40 * 525600}`, `{Name: "wooden sleepers", ServiceLifeMinutes: 12.5 * 525600}` (Belgian railways' 8% annual renewal), `{Name: "locomotive", ServiceLifeMinutes: 11 * 525600}` (1867 average).

- **§II** *"With increased speed the wear and tear of a railway increased in a higher ratio than the square of the speed; that is to say, if you doubled the speed of the engine, you more than quadrupled the cost of wear and tear of the road."* → Non-linear wear fixture: a railway-rail `FixedCapitalSubcomponent` carries an override `WearModel: WearQuadratic` (or higher exponent) so that `WearAndTear.Pence` scales with `(speed/baseline_speed)²`. The default `WearModel: WearLinear` applies elsewhere. Test fixture: doubling traffic-speed produces ≥4× wear per period.

- **§II** *"After the lapse of ten years, one can generally buy the same number of cars and locomotives for £30,000 that would previously have cost £40,000. Depreciation in the rolling stock must be set at 25 per cent of the market price even when there is no depreciation whatever in its use-values."* → Moral-depreciation fixture: a `WearAndTear{Cause: WearMoralDepreciation, Pence: 1000000 (25% of original £40k = £10k)}` recorded against rolling-stock independent of any use; total `WearAndTear` includes use-wear + atmospheric + moral.

- **§I** *"Cattle as beasts of toil are fixed capital; as beef cattle they are raw material which finally enters into circulation as a product; hence they are circulating, not fixed capital."* → Dual-form ox fixture: two `CapitalComponent` rows for the same underlying ox, one with `Role: RoleInstrumentOfLabour, Kind: KindFixed` (toil), one with `Role: RoleRawMaterial, Kind: KindCirculating` (beef). Test asserts that switching role re-derives kind via the role-kind map.

- **§II** *"a goods engine should not run more than 3 days without being kept one day in the shed."* → Running-repair fixture: a `Repair{Kind: RepairRunning, Pence: <weekly maintenance>, ServiceLifeExtensionMinutes: 0}` recorded every 4 days for a locomotive. The cost is part of circulating capital; no extension of `ServiceLifeMinutes`.

- **§II** *"the actual repairs or patchwork require expenditures of capital and labour which are not contained in the originally advanced capital and cannot therefore be replaced and covered, at least not always, by the gradual replacement of the value of the fixed capital."* → Large-repair fixture: a `Repair{Kind: RepairLarge, Pence: 200000, ServiceLifeExtensionMinutes: 2 * 525600}` extends the locomotive's life by 2 years. The 200000 pence is capitalised into the item's new effective `PencePurchased`.

## Invariants

- **The fixed/circulating distinction applies ONLY to productive-capital components:** any `CapitalComponent` rooted under `MoneyCircuit` or `CommodityCircuit` returns `ErrFixedCirculatingNotApplicable` from `SetKind()`. The kind exists only for `IndustrialCapital.ProductiveCircuit` components. [§I, "It exists *only for productive capital and within its sphere*."]

- **Role determines kind by a fixed map:** `RoleInstrumentOfLabour → KindFixed`; `RoleRawMaterial → KindCirculating`; `RoleAuxiliaryMaterial → KindCirculating`; `RoleLabourPower → KindCirculating`. One exception: a raw or auxiliary material with `TransfersValuePiecemeal` is `KindFixed` (§I, "If a means of production which is not an instrument of labour strictly speaking … behaves with regard to value yield … in the same way as the instruments of labour, then it is likewise … a form of existence, of fixed capital"; Ch. 11: "if auxiliary materials like manure give up value in the same peculiar manner … they become fixed capital"). `CapitalComponent.Validate()` returns `ErrRoleKindMismatch` for any other combination. (An auxiliary that is wholly consumed in each labour-process is circulating even though it does not enter the product bodily — Ramsay's confusion is named and rejected.) [§I, "the circumstance that this portion of the auxiliary materials does not pass bodily into the product … has misled economists like Ramsay (who at the same time got fixed capital mixed up with constant capital) to classify them as fixed capital"]

- **Fixed ≠ constant; circulating ≠ variable:** there is NO implication that `KindFixed ⇒ part_of_constant_capital` exclusively, nor that `KindCirculating ⇒ variable_capital`. Variable capital is always circulating, but constant capital splits into both. Tests assert both directions of this independence. [§I, "the fundamental mistake — the mixing up of the categories 'fixed' and 'circulating capital' with the categories 'constant' and 'variable capital'"]

- **Wear-and-tear is value-transfer, computed linearly by default:** `WearAndTear.Pence == FixedCapitalItem.PencePurchased * PeriodCoveredMinutes / ServiceLifeMinutes` when `WearModel == WearLinear`. The total wear over the lifetime sums to exactly `PencePurchased`. Non-linear models (e.g., quadratic for rail-with-speed) override the per-period formula but the total-over-lifetime invariant still holds. As built, `WearQuadratic` multiplies one period's linear wear by (speed/baseline)², the lower bound of "more than quadrupled"; the speed is given to `wear/auto` as `speed_bp`, so at a higher speed the value is returned sooner. Each period rounds half-up. [§I, "the proportion in which it yields value is always inverse to the entire time it functions"]

- **Sinking-fund accumulates at the wear rate:** `SinkingFundForItem.AccumulatedPence` after period n equals `Σ WearAndTear.Pence` over that period. The fund reaches `TargetPence == FixedCapitalItem.PencePurchased` at the moment of retirement. [§I, "until finally at the end of ten years it entirely assumes the form of money and is reconverted from money into a machine"]

- **Running repairs are part of circulating capital and DO NOT extend service-life:** `Repair{Kind: RepairRunning}` rows contribute to circulating-capital outlay but `ServiceLifeExtensionMinutes == 0` enforced. They neither add to `PencePurchased` nor reduce `WearAndTear.Pence`. [§II, "it is a question of keeping the machinery literally in working order. … The capital expended for this labour must be classed as circulating capital"]

- **Large repairs capitalise into the fixed-item and extend service-life:** `Repair{Kind: RepairLarge}.Pence` is added to `FixedCapitalItem.PencePurchased` and `ServiceLifeExtensionMinutes > 0` extends `ServiceLifeMinutes`, and the sinking fund's `TargetPence` follows. The wear-rate is recomputed from the new (extended) life. (The sentence cited below concerns repairs generally; capitalisation rests on §II's remark that substantial repairs "are partly a renewal of the fixed capital in its bodily form".) [§II, "the actual repairs or patchwork require expenditures of capital and labour which are not contained in the originally advanced capital"]

- **A fixed-capital item with subcomponents wears at each subcomponent's rate:** total `WearAndTear` for the item is `Σ_subcomponents (WearAndTear of subcomponent)`. The item retires when no subcomponent has remaining life AND no subcomponent has been replaced for over 1 full cycle. [§II, "The fixed capital consists in part of homogeneous constituents which do not however last the same length of time but are renewed piecemeal at various intervals."]

- **Moral depreciation can occur with zero use-wear:** a `WearAndTear{Cause: WearMoralDepreciation, Pence: x}` is admissible even when use-wear and atmospheric wear are zero. The 25% rolling-stock fixture demonstrates this. [§II, "Depreciation in the rolling stock must be set at 25 per cent of the market price even when there is no depreciation whatever in its use-values."]

- **Circulating capital turns over MANY times within one fixed-capital service-life:** for any `FixedCapitalItem` with `ServiceLifeMinutes = L`, the count of `CirculatingCycle` rows for the same `IndustrialCapital` during that span is ≥ 2 in steady-state. The whole-circuit `TurnoverNumber` (Ch. 7) is dominated by the fixed component's slow turnover. [§I, "In the time during which the fixed capital turns over once, the circulating capital turns over several times."]

- **Sinking-fund reinvestment in better instruments is reproduction-on-extended-scale not from accumulated surplus:** `SinkingFundReinvestment.Kind == ReinvestmentIntensive` (or `Extensive`) is recorded against the fund, not against `LatentMoneyCapital` (Ch. 2) — distinguishing the two sources of extended reproduction. [§II, "Thus reproduction takes place in larger or smaller periods of time, and this is, from the standpoint of society, reproduction on an enlarged scale … This reproduction on an extended scale does not result from accumulation — transformation of surplus-value into capital — but from the reconversion of the value which has branched off, detached itself in the form of money from the body of the fixed capital"]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — new `internal/composition` package, `CompositionStore`, schema migration `NNNNN_v2_ch08_composition.sql` + seed `NNNNN_v2_ch08_seed.sql`). Reads `IndustrialCapital` and `ProductiveCircuit` from existing simulation-engine packages.
- New domain types: `CapitalKind`, `CapitalComponent`, `CapitalComponentID`, `RoleInProcess`, `FixedCapitalItem`, `FixedCapitalItemID`, `WearAndTear`, `WearCause`, `WearModel` (linear/quadratic), `SinkingFundForItem`, `Repair`, `RepairKind`, `FixedCapitalSubcomponent`, `CirculatingCycle`, `SinkingFundReinvestment`, `ReinvestmentKind`.
- New HTTP endpoints (all prefixed `/v1/capital-components`, `/v1/fixed-items`, etc. and proxied to simulation-engine):
  - `POST /v1/capital-components` — register a `CapitalComponent` with `industrial_capital_id`, `role`, `pence`. Server derives `kind` from `role`.
  - `GET /v1/capital-components` — list, filter by `?industrial_capital_id=`, `?kind=`, `?role=`.
  - `POST /v1/fixed-items` — register a `FixedCapitalItem` with `capital_component_id`, `pence_purchased`, `service_life_minutes`, `description`.
  - `POST /v1/fixed-items/{id}/subcomponents` — register a `FixedCapitalSubcomponent`.
  - `POST /v1/fixed-items/{id}/wear` — record a `WearAndTear` row with `pence`, `period_covered_minutes`, `cause`.
  - `POST /v1/fixed-items/{id}/wear/auto?period_minutes=&speed_bp=` — server computes and persists the wear row for the period, summing subcomponents where the item has them.
  - `POST /v1/fixed-items/{id}/repairs` — record a `Repair` with `kind`, `pence`, `service_life_extension_minutes`.
  - `GET /v1/fixed-items/{id}/sinking-fund` — return the per-item sinking fund balance.
  - `POST /v1/sinking-funds/{itemId}/reinvest` — record a `SinkingFundReinvestment` with `pence`, `kind`.
  - `POST /v1/circulating-cycles` — record a `CirculatingCycle` for a circulating-component.
- React: extend `web/src/types.ts`; add a Vol. II Ch. 8 panel at `web/src/chapters/vol2/Ch08FixedAndCirculatingCapital.tsx` showing
  1. A side-by-side comparison: "Fixed" column (machinery / building / ox-as-toil) vs "Circulating" column (raw / auxiliary / labour-power / ox-as-beef). Each card flags its `Role` and the derived `Kind`.
  2. A 10-year-machine timeline: a £10,000 machine, with the orange "fixed body" bar shrinking and the green "sinking-fund money" bar growing in inverse proportion year by year.
  3. The British-railway example with all sub-components on a Gantt chart: earthworks (100y), rails (20y iron, 50y steel), sleepers (12.5y), locomotives (11y); colour shows current wear-percentage.
  4. The "rail-wear quadratic in speed" toy: a slider scales locomotive speed; the rail wear-per-period multiplies by `(speed / baseline)²`; user sees how doubling speed quadruples wear.
  5. A "moral depreciation" toggle that adds 25% deprecation to rolling-stock without any use-time elapsing.
- Seed migration `NNNNN_v2_ch08_seed.sql`: one Spinning Mill 1871 `FixedCapitalItem` (£10,000 machine, 10-year life) with its `SinkingFundForItem`; one British-railway `FixedCapitalItem` with five `FixedCapitalSubcomponent` rows (earthworks, iron-rails, steel-rails, sleepers, locomotive); one ox-as-toil + ox-as-beef pair of `CapitalComponent` rows; sample `WearAndTear` rows including one `WearMoralDepreciation` row; sample `Repair` rows of both kinds. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch08` suffix.

### Explicitly deferred to later chapters

- **Aggregate turnover of a mixed (fixed + circulating) capital** — Vol. II Ch. 9. Ch. 8 introduces the components; Ch. 9 derives the average turnover formula.
- **History of the fixed/circulating distinction (Physiocrats, Smith, Ricardo)** — Vol. II Ch. 10–11. Ch. 8 anticipates Marx's critique (Ramsay, Smith's conflation with constant/variable) but the historical chapters are separate.
- **Working period** (the integer working-day length of one product cycle) — Vol. II Ch. 12. Distinct from `ServiceLifeMinutes`.
- **Production-time refinements** — Vol. II Ch. 13.
- **Circulation-time refinements** — Vol. II Ch. 14.
- **Price-shift effects on fixed-capital valuation mid-life** — Vol. II Ch. 15.
- **Annual rate of surplus-value over fixed + circulating split** — Vol. II Ch. 16. Ch. 16 consumes the `TurnoverNumber` derived from this composition.
- **Reproduction schemes that allocate Department-I output between fixed-capital-replacement and circulating-capital-replacement** — Vol. II Ch. 20–21.
- **Credit-financed fixed-capital purchases** — Vol. III. Ch. 8 assumes the capitalist advances the £10,000 in full from his own purse.
- **Insurance against catastrophic loss of fixed capital** — Vol. III. Ch. 8 names the case ("catastrophes or crises") but does not model.
- **The labour the worker performs gratis to maintain machinery** — flagged with the political note about "co-ownership"; the spec records `RepairRunning` rows but does NOT model the gratis labour as a separate flow (it would belong in a Vol. I-style labour-process analysis).
