---
volume: 2
chapter: 13
title: The Time of Production
status: proposed
primary_service: simulation-engine
text: "[[13-the-time-of-production]]"
---

## Concepts → types

Most of the production-time decomposition was introduced in Vol. II Ch. 5 (`ProductionTime` with sub-spans `LabourTimeNanos`, `LabourInterruptionNanos`, `LatentNanos`, `NaturalProcessNanos`). Ch. 13 deepens the **natural-process** dimension specifically — branches of industry where production-time exceeds working-period because the subject of labour must undergo physical or biological processes without further labour input.

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Production time (the umbrella) | (existing) `ProductionTime` | type | `circulation` (market-service, from Ch. 5) | Ch. 13 does not redefine; it adds richer sub-classification to `NaturalProcessKind`. |
| Natural-process kinds (extended) | (existing enum extended) `NaturalProcessKind` | enum | `circulation` | Ch. 5 introduced `NaturalRipening`, `NaturalFermentation`, `NaturalTanning`, `NaturalDrying`, `NaturalOther`. Ch. 13 adds: `NaturalAgriculturalGrowth` (corn between seeding and harvest), `NaturalForestGrowth` (timber 12–100 yrs), `NaturalAnimalMaturation` (cattle / horses / wine), `NaturalChemical` (porcelain firing, bleaching), `NaturalSeasonalRest` (winter fallow). |
| Time-difference between production-time and labour-time | `ProductionLabourGap` | type | `production` (simulation-engine, extending Ch. 12 pkg) | `WorkingPeriodID`, `ProductionTimeNanos int64`, `LabourTimeNanos int64`, `GapNanos int64` (= `ProductionTimeNanos - LabourTimeNanos`). The gap is what defines the chapter. |
| Continuous-functioning subset of natural-process time | `NaturalProcessActivation` | type | `production` | `WorkingPeriodID`, `NaturalProcessKind`, `StartedAt time.Time`, `EndedAt *time.Time`, `RequiresLabourMaintenance bool`. Some natural processes need ongoing minimal labour (e.g., turning compost); others (e.g., wine fermenting in a sealed cask) do not. |
| Subject of labour exposed to natural action | `NaturalSubject` | type | `production` | `WorkingPeriodID`, `CommodityID`, `Description string`, `IsLiving bool` (animal/plant vs inert material). Used by the React panel to differentiate biological from physical natural processes. |
| Latent productive capital while natural process runs | (existing) `LatentProductiveCapital` | type | `circulation` (Ch. 5) | The means-of-production held in the natural process counts as latent productive capital but is NOT free for other uses. Reaffirmed; not redefined. |
| Branches of industry where natural-process-time dominates | `NaturalProcessIndustry` | type | `production` | `IndustryName string`, `TypicalProductionDaysCount int64`, `TypicalLabourDaysCount int64`, `RatioBasisPoints int64` (= 10000 × Labour / Production). Examples: agriculture, forestry, leather-tanning, brewing, porcelain. |
| Production-time store contract | `ProductionTimeStore` | type | `store` (simulation-engine, extending Ch. 12 store) | Interface: `RecordProductionLabourGap` / `RecordNaturalActivation` / `RecordNaturalSubject` / `RecordIndustryBenchmark` |

## Fixtures

- **§ (canonical agricultural fixture)** Marx repeatedly uses agriculture as the limit case: a corn crop with ~10 working-days of labour (sowing + reaping) spread across ~280 days of production-time (the growing season). `ProductionLabourGap{ProductionTimeNanos: 280*86400e9, LabourTimeNanos: 10*86400e9, GapNanos: 270*86400e9}`. The labour-fraction is ~3.5%, the rest is natural growth.

- **§ (wine, fermentation)** A wine cellar with grape-pressing labour-time of ~2 days followed by fermentation of ~365 days: `ProductionLabourGap{ProductionTimeNanos: 367*86400e9, LabourTimeNanos: 2*86400e9}`. `NaturalProcessActivation{Kind: NaturalFermentation, RequiresLabourMaintenance: false}`.

- **§ (cattle maturation)** A 4-year-old steer ready for slaughter: ~10 days of labour per year for ~1460 days of total production-time. `ProductionLabourGap{ProductionTimeNanos: 1460*86400e9, LabourTimeNanos: 40*86400e9}`. `NaturalProcessActivation{Kind: NaturalAnimalMaturation, RequiresLabourMaintenance: true}` (cattle need feeding, vet care, etc.).

- **§ (forestry, the extreme)** Timber-growing requires from 12 to 100 years; almost zero labour after planting. `NaturalProcessIndustry{IndustryName: "forestry-mature", TypicalProductionDaysCount: 36500, TypicalLabourDaysCount: 30, RatioBasisPoints: 8}` (0.08% labour). The capital is locked into the standing forest for a century.

- **§ (porcelain, chemical natural-process)** Drying and firing porcelain: labour minutes to load the kiln, then days of slow temperature change without further labour. `NaturalProcessActivation{Kind: NaturalChemical, RequiresLabourMaintenance: false}`.

- **§ (seasonal rest, winter agriculture)** Northern-European arable land that lies fallow each winter: `NaturalProcessActivation{Kind: NaturalSeasonalRest, RequiresLabourMaintenance: false}` for ~90 days; the production-time includes the fallow span but no labour is applied.

- **§ (industry benchmarks)** Five `NaturalProcessIndustry` reference rows: agriculture (`280:30 days, RatioBasisPoints: 1071`), forestry (`36500:30 days, RatioBasisPoints: 8`), leather (`60:5 days, RatioBasisPoints: 833`), brewing/wine (`365:5 days, RatioBasisPoints: 137`), porcelain (`14:3 days, RatioBasisPoints: 2143`).

## Invariants

- **Production-time always equals or exceeds labour-time:** `ProductionLabourGap.ProductionTimeNanos ≥ LabourTimeNanos` for every well-formed row; `GapNanos == ProductionTimeNanos - LabourTimeNanos ≥ 0`. [§, "in none of these cases do the means of production function as absorbers of labour" — production-time may run without labour-time, never below it.]

- **Gap-time does not absorb labour and creates no value:** `WorkingPeriodInterruption.DeteriorationPence` does NOT increase value, and `GapNanos > 0` does not increment any value-creating field. The labour-time alone is the source of value; the gap-time merely permits natural processes to complete the use-value. [§, "The time of production is here longer than the labour-time. … This excess always arises from the latent existence of productive capital in the sphere of production without functioning in the process of production itself or from its functioning in the productive process without taking part in the labour-process." — restating Ch. 5 invariant.]

- **Capital locked in a natural-process is latent, not productive:** during a `NaturalProcessActivation`, the value tied up in MP and unfinished product is recorded as `LatentProductiveCapital` (Ch. 5 type), not as actively-functioning productive capital. It cannot be freed for other uses until the process completes. [§, "fallow capital, although its fallowness is essential for the uninterrupted flow of the process of production."]

- **Natural processes requiring labour maintenance still don't count as labour-time:** a `NaturalProcessActivation{RequiresLabourMaintenance: true}` (cattle feeding, compost turning) generates labour-time entries that are separate from the natural-process span. The labour maintenance counts as labour-time (and creates value); the natural-process span itself does not. [§, "Labour itself has here placed the means of production in conditions under which they pass of themselves through certain natural processes"]

- **Living vs inert subjects of labour both qualify for natural-process treatment:** `NaturalSubject.IsLiving` is a documentation tag, not a behaviour switch. Wine (inert), cattle (living), and bleaching cloth (inert chemical) all use `NaturalProcessActivation` rows. [§, "the grain, after it has been sown, the wine fermenting in the cellar, the labour-material of many factories, such as tanneries" — Marx treats them uniformly.]

- **Industry benchmarks are descriptive, not prescriptive:** a specific `WorkingPeriod` may deviate widely from its `NaturalProcessIndustry.RatioBasisPoints` without error; the industry row is for visualisation and cross-industry comparison only. [§, "The methods which shorten the working periods are applicable in various branches of industry to a widely varying extent and do not eliminate the time differences of the various working periods."]

- **Capital locked for long natural processes raises the same financing question as long working periods:** the spec deliberately reuses `WorkingPeriodCreditFinancing` (Ch. 12) for natural-process-dominated industries. A forestry capital with a 50-year cycle is the limit case: it can essentially only be sustained by inter-generational ownership, state, or large-pool credit. The fact is recorded; the financing modelling is Vol. III. [§: implicit from Marx's "small peasants of the continent" passage in Ch. 12 carrying forward.]

- **Production-time does not interact with the fixed/circulating distinction:** like working-period, production-time-vs-labour-time gap is independent of `CapitalKind`. A pure fixed-capital steam-engine wears at its time-rate regardless of whether the surrounding production-time is mostly natural-process. [§: implicit from Ch. 8/Ch. 12 carry-over.]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extends `internal/production` from Ch. 12 with the production-time deepening; small schema migration `NNNNN_v2_ch13_production_time.sql` + seed `NNNNN_v2_ch13_seed.sql`). `market-service` (touched lightly — extends the existing `NaturalProcessKind` enum from Ch. 5 with the new constants).
- New domain types: `ProductionLabourGap`, `NaturalProcessActivation`, `NaturalSubject`, `NaturalProcessIndustry`. Plus new `NaturalProcessKind` constants (`NaturalAgriculturalGrowth`, `NaturalForestGrowth`, `NaturalAnimalMaturation`, `NaturalChemical`, `NaturalSeasonalRest`).
- New HTTP endpoints:
  - `POST /v1/working-periods/{id}/production-labour-gap` — register `ProductionLabourGap` for a working-period.
  - `POST /v1/working-periods/{id}/natural-activations` — register a `NaturalProcessActivation` with `kind`, `started_at`, `requires_labour_maintenance`.
  - `POST /v1/working-periods/{id}/natural-subject` — register the `NaturalSubject` description.
  - `POST /v1/industry-benchmarks` — register a `NaturalProcessIndustry` benchmark row.
  - `GET /v1/industry-benchmarks` — list all benchmark rows for the React panel.
- React: extend `web/src/types.ts`; add a Vol. II Ch. 13 panel at `web/src/chapters/vol2/Ch13TimeOfProduction.tsx` showing
  1. A horizontal stacked-bar chart for each of the six fixtures (corn, wine, cattle, forestry, porcelain, fallow), with the slim red `LabourTimeNanos` portion and the long blue `NaturalProcessNanos` portion in proportional scale.
  2. The industry-benchmark table with `RatioBasisPoints` rendered as a percentage and sorted from highest-labour-ratio to lowest.
  3. A "Capital lock-in" widget: pick an industry and see the years of capital tied up vs the years of productive labour applied. The forestry slider goes to 100 years.
  4. A toggle on each `NaturalProcessActivation` showing whether labour-maintenance is required (cattle = yes, wine = no, porcelain = no).
- Seed migration `NNNNN_v2_ch13_seed.sql`: six `ProductionLabourGap` rows (corn, wine, cattle, timber-mature, porcelain, fallow); seven `NaturalProcessActivation` rows; five `NaturalProcessIndustry` benchmark rows. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch13` suffix.

### Explicitly deferred to later chapters

- **Circulation time refinements** — Vol. II Ch. 14. Ch. 13 stays in production-time.
- **Price-shift effects across a long production-time** — Vol. II Ch. 15. Especially relevant for cattle/forestry where the input value at planting may differ wildly from the output value at delivery.
- **Annual rate of surplus-value for long-production-time industries** — Vol. II Ch. 16. Forestry's effective `n` is < 1/10; this matters for the annual surplus calculation.
- **Reproduction of capital with long-natural-process industries** — Vol. II Ch. 20–21. Forestry/cattle/timber as Department-I goods that take many years to reproduce.
- **Credit-financing of long natural-process production** — Vol. III. Ch. 13 records the `WorkingPeriodCreditFinancing` from Ch. 12; Vol. III models the interest/mortgage terms.
- **Rent on naturally-conditioned production** (forestry rent, agricultural rent) — Vol. III Part Six.
- **The specific labour-process biology** of breeding, fermentation, ripening — out of scope; the simulator treats them as black-box natural processes.
- **Climate-change / weather risk to production-time** — not modelled; `WorkingPeriodInterruption` can carry a flood/drought tag but no probabilistic modelling.

## Amendments (capital-simulator#598)

`WorkingPeriod.ProductionDaysCount` holds the production span; `WorkingDayCount` is the labour-days. It is 0 or at least `WorkingDayCount`. The labour-day splits in the seed and benchmarks are illustrative; Marx gives the natural spans only.
