---
volume: 2
chapter: 12
title: The Working Period
status: proposed
primary_service: simulation-engine
text: "[[12-the-working-period]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Working period (connected working-days for one finished product) | `WorkingPeriod` | type | `production` (new pkg in simulation-engine) | `WorkingPeriodID`, `IndustrialCapitalID`, `CommodityID`, `WorkingDayCount int64`, `Mode WorkingPeriodMode`, `WorkingDayLengthMinutes int64`. Distinct from `WorkingDay` (Vol. I): a working period IS a count of *connected* working-days. |
| Working-period identity | `WorkingPeriodID` | type | `production` | `type WorkingPeriodID string`; 96-bit hex via `NewWorkingPeriodID()` (`crypto/rand`). |
| Mode of working-period (discrete vs connected) | `WorkingPeriodMode` | type | `production` | `type WorkingPeriodMode string`; constants `ModeDiscrete` (yarn-type: each day's product is a finished commodity; `WorkingDayCount == 1`), `ModeConnected` (locomotive-type: many connected days form ONE product; `WorkingDayCount > 1`). |
| Advance multiplier (circulating capital tied up over the period) | `AdvanceMultiplier` | derived | `production` | Method on `WorkingPeriod`: `Multiplier() int64 { return WorkingDayCount }`. The circulating capital needed for a one-day discrete process is multiplied by this when the same daily outlay must be sustained across a connected period. |
| Interruption of a working period (with deterioration) | `WorkingPeriodInterruption` | type | `production` | `WorkingPeriodID`, `InterruptedAt time.Time`, `ResumedAt *time.Time`, `DeteriorationPence Pence`, `WasteOfMeansOfProductionPence Pence`. Deterioration occurs only in `ModeConnected`; discrete-mode interruption yields no deterioration of an unfinished product (because there is no unfinished product). |
| Shortening of a working period | `WorkingPeriodShortening` | type | `production` | `WorkingPeriodID`, `Kind WorkingPeriodShorteningKind`, `OldWorkingDayCount int64`, `NewWorkingDayCount int64`, `AdditionalFixedCapitalPence Pence`, `AdditionalLabourCount int64`, `OccurredAt time.Time`. |
| Kind of working-period shortening | `WorkingPeriodShorteningKind` | type | `production` | `type WorkingPeriodShorteningKind string`; constants `ShorteningCooperation` (more workers in parallel), `ShorteningMachinery` (more powerful machine-tools), `ShorteningParallelLabour` (railway-army case — same task, more locations at once), `ShorteningBakewellBreeding` (selective breeding / treatment to mature animals/crops faster). |
| Natural-conditioned working-period floor | `NaturalWorkingPeriodConstraint` | type | `production` | `CommodityID`, `MinWorkingDays int64`, `Reason string`. Examples: annual corn crops, 5-year cattle, 12–100-year timber. `WorkingPeriod.WorkingDayCount < MinWorkingDays` triggers `ErrPrematureDelivery` with degraded product value. |
| Speculative-build / advance-from-credit financing pattern | `WorkingPeriodCreditFinancing` | type | `production` | `WorkingPeriodID`, `OwnCapitalPence Pence`, `BorrowedCapitalPence Pence`, `MortgageProviderID string`. Vol. III owns the credit modelling; Ch. 12 records the FACT of credit-financed working periods so Vol. III can attach. The London-builder example (capital 20–50× own resources) is the canonical fixture. |
| Working-period store contract | `WorkingPeriodStore` | type | `store` (simulation-engine) | Interface: `CreateWorkingPeriod` / `GetWorkingPeriod` / `ListWorkingPeriods` / `RecordInterruption` / `RecordShortening` / `SetNaturalConstraint` / `RecordCreditFinancing` |

## Fixtures

- **§ (canonical contrast)** *"Let us take two branches of business with working-days of equal length, say, of ten hours each, one of them a cotton spinning-mill, the other a locomotive works. In one of these branches a definite quantity of finished product, cotton yarn, is turned out daily or weekly; in the other, the labour-process has to be repeated for perhaps three months in order to manufacture a finished product, a locomotive."* → Two `WorkingPeriod` fixtures:
  - Spinning Mill 1871: `WorkingPeriod{CommodityID: yarn, WorkingDayCount: 7, Mode: ModeDiscrete}` (weekly cycle, each day produces sellable yarn) — `AdvanceMultiplier == 7` but each day's circulating capital is recovered.
  - Locomotive Works: `WorkingPeriod{CommodityID: locomotive, WorkingDayCount: 84, Mode: ModeConnected}` (3 months × 28 working days/month) — `AdvanceMultiplier == 84` and recovery only after delivery; capital outlay is 84× a single day's outlay tied up at any moment.

- **§ (range of working periods)** *"It takes nearly a year to produce grain and several years to raise big cattle, while timber-growing needs from twelve to one hundred years. A few months will suffice for a country road, while a railway is a job of years. An ordinary carpet is made in about a week, but a *Gobelin* takes years."* → Seven `WorkingPeriod` reference rows: grain (~280 days, `ModeConnected`, with `NaturalWorkingPeriodConstraint`), big cattle (~1095 days, 3 years), timber-young (~4380 days, 12 years), timber-old (~36500 days, 100 years), country road (~84 days), railway (~720 days, ~2 years), carpet (~7 days), Gobelin tapestry (~1095 days).

- **§ (interruption asymmetry)** *"In the one case all that happens is that today's production of a certain quantity of yarn, coal, etc., is not followed by tomorrow's new production. … Not so in the case of ships, buildings, railways, etc. Here it is not only the day's work but an entire connected act of production that is interrupted."* → Two `WorkingPeriodInterruption` fixtures:
  - Spinning Mill interruption: `DeteriorationPence == 0`, `WasteOfMeansOfProductionPence == 0` (perhaps small wage waste of the day, but no unfinished-product deterioration).
  - Locomotive Works interruption mid-build: `DeteriorationPence > 0` (rust, exposure), `WasteOfMeansOfProductionPence > 0` (already-consumed raw materials in the half-assembled engine).

- **§ (Bakewell)** *"Formerly English sheep, like the French as late as 1855, were not fit for the butcher until four or five years old. According to the Bakewell system, sheep may be fattened when only one year old and in every case have reached their full growth before the end of the second year."* → `WorkingPeriodShortening{Kind: ShorteningBakewellBreeding, OldWorkingDayCount: 1460 (4 yrs), NewWorkingDayCount: 365 (1 yr)}` — a 4× shortening with no additional fixed capital and no additional labour, achieved by selective breeding alone.

- **§ (machinery)** *"Conditions such as cooperation, division of labour, application of machinery … shorten at the same time the working period of connected acts of production. … But improvements that shorten the working period and thereby the time during which circulating capital must be advanced generally go hand in hand with an increased outlay of fixed capital."* → `WorkingPeriodShortening{Kind: ShorteningMachinery, AdditionalFixedCapitalPence: > 0}` fixture: a locomotive-works WP cut from 84 to 60 days by installing a steam-hammer (`AdditionalFixedCapitalPence: 200000` for the hammer).

- **§ (parallel labour, railway-army)** *"The completion of a railway is expedited by setting afoot huge armies of labourer and thus tackling the job in many spots at once. The time of turnover is lessened in that case by an increase of the advanced capital."* → `WorkingPeriodShortening{Kind: ShorteningParallelLabour, AdditionalLabourCount: 5000}` fixture: a railway WP cut from 720 days to 360 days by doubling the labour force.

- **§ (London speculative builder)** *"a capitalist building contractor … must now buy a large plot of ground … build from 100 to 200 houses on it, and thus embark on an enterprise which exceeds his resources twenty to fifty times. The funds are procured through mortgaging"* → `WorkingPeriodCreditFinancing{OwnCapitalPence: 100000, BorrowedCapitalPence: 2000000, MortgageProviderID: "City bank"}` (capital × 20).

- **§ (natural constraint, corn)** *"In regard to quicker returns, this term cannot be made to apply to corn crops, as one return only can be made per annum."* → `NaturalWorkingPeriodConstraint{CommodityID: corn, MinWorkingDays: 280, Reason: "annual crop cycle"}`. `WorkingPeriod.WorkingDayCount = 100` for corn returns `ErrPrematureDelivery`.

- **§ (premature-delivery for cash)** *"the calves which used to come south from the dairying counties for rearing, are now largely sacrificed at times at a week and ten days old, in the shambles of Birmingham, Manchester, Liverpool"* → A `WorkingPeriodInterruption` for cattle with `ResumedAt == nil` and `DeteriorationPence` representing the lost-value of premature slaughter (capital sacrificed for the cash-flow exit). Test fixture documents the social-cost example.

## Invariants

- **The working period is independent of fixed/circulating composition:** two `IndustrialCapital`s with identical `OrganicComposition` and identical fixed/circulating split may have different `WorkingPeriod`s; the spec disallows any cross-link between `WorkingPeriod.WorkingDayCount` and `CapitalKind` ratios. [§ intro, "The distinction between fixed and circulating capital has nothing to do with this. The distinction indicated would exist even if the very same proportions of fixed and circulating capital were employed in both branches of production."]

- **Circulating-capital advance grows linearly with working-period length:** for a fixed daily outlay `d`, the total circulating capital tied up at any moment is `d × WorkingPeriod.WorkingDayCount` for `ModeConnected`. For `ModeDiscrete`, the tied-up capital is `d × 1` (the day's outlay) because each day's product realises. [§, "the one must have twelve times as much circulating capital at his disposal as the other."]

- **Fixed capital is indifferent to working-period length:** `FixedCapitalItem.PencePurchased` and `WearAndTear.Pence` per period do not depend on `WorkingPeriod.WorkingDayCount`. A 20-year steam-engine wears the same whether attached to a discrete or a connected process. [§, "the renewal of the steam-engine may take place only after twenty years. So long as every individual period within which the value of the steam-engine is returned piecemeal by the sale of the product is shorter than the lifetime of the engine itself, the latter continues to function in the process of production for several working periods."]

- **`ModeDiscrete` interruption causes no unfinished-product deterioration:** `WorkingPeriodInterruption.DeteriorationPence == 0` is enforced when the linked `WorkingPeriod.Mode == ModeDiscrete`. (The capitalist may still lose the day's wage outlay and the day's MP, but no unfinished product deteriorates because none exists.) [§, "In the one case all that happens is that today's production of a certain quantity of yarn, coal, etc., is not followed by tomorrow's new production."]

- **`ModeConnected` interruption may cause unfinished-product deterioration:** `WorkingPeriodInterruption.DeteriorationPence ≥ 0` and `WasteOfMeansOfProductionPence ≥ 0` are both admissible and typically positive. The longer the interruption, the larger both magnitudes. [§, "Here it is not only the day's work but an entire connected act of production that is interrupted. … the means of production and labour already consumed in its production are wasted. Even if it is resumed, a deterioration has inevitably set in in the meantime."]

- **Shortening by machinery requires additional fixed capital:** `WorkingPeriodShortening{Kind: ShorteningMachinery}` has `AdditionalFixedCapitalPence > 0`. [§, "improvements that shorten the working period and thereby the time during which circulating capital must be advanced generally go hand in hand with an increased outlay of fixed capital."]

- **Shortening by parallel labour requires additional labour-power (not fixed capital):** `WorkingPeriodShortening{Kind: ShorteningParallelLabour}` has `AdditionalLabourCount > 0` and typically `AdditionalFixedCapitalPence == 0`. The total advanced capital still grows because more wage outlay is needed in parallel. [§, "The time of turnover is lessened in that case by an increase of the advanced capital."]

- **Natural constraints set an inviolable floor on the working period:** if `NaturalWorkingPeriodConstraint{MinWorkingDays: m}` exists for a `CommodityID`, then any `WorkingPeriod` with `WorkingDayCount < m` for that commodity returns `ErrPrematureDelivery`. Premature delivery is admissible but the produced commodity carries a `PrematureDeliveryDiscountBasisPoints` adjustment to its realised price. [§, "Bakewell … reduced the skeleton of sheep to the minimum required for their existence" — even Bakewell's improvement only reduces, never eliminates, the natural constraint.]

- **Credit-financing of a working period is recorded but not modelled in Ch. 12:** `WorkingPeriodCreditFinancing` rows persist `OwnCapitalPence`, `BorrowedCapitalPence`, and `MortgageProviderID` for Vol. III to consume. Ch. 12 does NOT implement interest, mortgage terms, or default behaviour. [§, "the development of the credit system offers to the capitalist … the convenient expedient of advancing and thus risking other people's capital instead of his own."]

- **Working-period concentration matches capital-concentration:** the fixture base assumes that the same capitalist holds all the working-period's advance; communal/state forms (Marx mentions ancient roads/canals built by forced labour) are NOT modelled here and would require a separate ownership-form modelling. [§, "At the less developed stages of capitalist production, undertakings requiring a long working period … are either not carried out on a capitalist basis at all, but rather at communal or state expense"]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — new `internal/production` package, `WorkingPeriodStore`, schema migration `NNNNN_v2_ch12_working_periods.sql` + seed `NNNNN_v2_ch12_seed.sql`). Reads `IndustrialCapital` and `CommodityID` from existing services.
- New domain types: `WorkingPeriod`, `WorkingPeriodID`, `WorkingPeriodMode`, `AdvanceMultiplier` (method), `WorkingPeriodInterruption`, `WorkingPeriodShortening`, `WorkingPeriodShorteningKind`, `NaturalWorkingPeriodConstraint`, `WorkingPeriodCreditFinancing`.
- New HTTP endpoints (all prefixed `/v1/working-periods` and proxied to simulation-engine):
  - `POST /v1/working-periods` — create with `industrial_capital_id`, `commodity_id`, `working_day_count`, `mode`, `working_day_length_minutes`.
  - `GET /v1/working-periods/{id}` — fetch with interruptions, shortenings, credit-financing, and the derived `Multiplier()`.
  - `GET /v1/working-periods` — list, filter `?industrial_capital_id=`, `?mode=`, `?commodity_id=`.
  - `POST /v1/working-periods/{id}/interruptions` — record an interruption with `deterioration_pence`, `waste_of_mp_pence`.
  - `POST /v1/working-periods/{id}/shortenings` — record a shortening with `kind`, `old_count`, `new_count`, `additional_fixed_capital_pence`, `additional_labour_count`.
  - `POST /v1/working-periods/{id}/credit-financing` — record `WorkingPeriodCreditFinancing` with `own_capital_pence`, `borrowed_capital_pence`, `mortgage_provider_id`.
  - `POST /v1/natural-constraints` — register a `NaturalWorkingPeriodConstraint` for a commodity.
- React: extend `web/src/types.ts`; add a Vol. II Ch. 12 panel at `web/src/chapters/vol2/Ch12WorkingPeriod.tsx` showing
  1. The canonical Spinning Mill (1-day discrete) vs Locomotive Works (84-day connected) side by side, with two stacked-bar visualisations of "circulating capital tied up at any moment" — 1× vs 84×.
  2. The full reference table (yarn / corn / cattle / timber / road / railway / carpet / Gobelin) with their respective `WorkingDayCount` and `Mode`.
  3. A "Shortening" toy: pick a shortening kind (cooperation / machinery / parallel-labour / Bakewell) and watch the `WorkingDayCount` drop while the `AdditionalFixedCapitalPence` or `AdditionalLabourCount` rises.
  4. An "Interruption" toy: pause a locomotive build mid-way and watch deterioration accumulate (vs pausing a spinning-mill, which yields zero deterioration of unfinished product).
  5. A small "Credit-financing" widget showing the London-builder fixture (own £1k vs borrowed £20k).
- Seed migration `NNNNN_v2_ch12_seed.sql`: nine `WorkingPeriod` rows (the canonical Spinning Mill, Locomotive Works, plus the seven reference products); two `WorkingPeriodInterruption` rows (the spinning vs locomotive contrast); three `WorkingPeriodShortening` rows (Bakewell, machinery, parallel-labour); one `WorkingPeriodCreditFinancing` row (London speculative builder); five `NaturalWorkingPeriodConstraint` rows (corn, cattle, timber-12y, timber-100y, sheep-bakewell-min-1y). Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch12` suffix.

### Explicitly deferred to later chapters

- **Production time that extends beyond the labour-time** (wine fermenting, grain ripening, leather tanning — production continues without labour) — Vol. II Ch. 13. Ch. 12 is about *connected working-days*; Ch. 13 is about production-time spans during which no labour is applied.
- **Circulation-time refinements** — Vol. II Ch. 14.
- **Price-shift effects across a long working period** — Vol. II Ch. 15.
- **Annual-rate-of-surplus-value with long working periods** — Vol. II Ch. 16. Ch. 16 consumes `AdvanceMultiplier()` for the variable-capital advance calculation.
- **Credit modelling proper** (interest, mortgage default, joint-stock companies) — Vol. III Part Five. Ch. 12 records `WorkingPeriodCreditFinancing` rows for Vol. III to consume.
- **The relation between working-period concentration and the rise of speculative-builder capitalism** — touched in passing; full treatment in Vol. III's analysis of real-estate and rent.
- **Communal / state / forced-labour production of long-working-period goods** (ancient roads, canals) — explicitly NOT modelled. Would require a separate ownership-form module.
- **The Bakewell-type intervention modelled as a productivity improvement that interacts with the labour-process** — Vol. I owns labour-process productivity; Ch. 12 only records the *effect* on the working-day count.
- **The Hindoo-cow / Manava Dharma Sastra passage** — Marx uses it as a political-cultural illustration of how a society can prefer to lose human life rather than its productive capital base. Recorded as React-panel content, not modelled.

## Amendments (capital-simulator#598)

The natural floor constrains the production span (`SpanDays()` = `ProductionDaysCount`, or `WorkingDayCount` when that is 0), not the count of labour-days (Ch. 13).
