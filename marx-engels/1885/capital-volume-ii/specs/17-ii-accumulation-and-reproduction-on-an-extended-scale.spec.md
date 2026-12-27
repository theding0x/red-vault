---
volume: 2
chapter: 17
title: The Circulation of Surplus-Value
status: proposed
primary_service: simulation-engine
text: "[[17-ii-accumulation-and-reproduction-on-an-extended-scale]]"
---

## Concepts → types

Ch. 17 opens Part Three of Vol. II (Reproduction and Circulation of Total Social Capital). It addresses the question: at the SOCIAL level, where does the money come from to realise the aggregate surplus-value produced by all capitalists in a year? This sets up the apparatus for the reproduction schemes of Ch. 20–21.

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Aggregate surplus-value circulation | `SurplusCirculation` | type | `reproduction` (new pkg in simulation-engine) | `SurplusCirculationID`, `Period`, `TotalSurplusPence Pence` (= Σ `AnnualSurplusRate.TotalSurplusAnnualPence` from Ch. 16 across all `IndustrialCapital`), `RealisedSurplusPence Pence`, `UnrealisedSurplusPence Pence`. The accounting question: did the aggregate s actually realise as M? |
| Circulation identity | `SurplusCirculationID` | type | `reproduction` | `type SurplusCirculationID string`; 96-bit hex via `NewSurplusCirculationID()`. |
| Source of the realising-money | `RealisationSource` | type | `reproduction` | `type RealisationSource string`; constants `SourceCapitalistConsumption` (capitalists spend their own surplus on luxury / personal goods, money returns via Department II), `SourceCapitalisedSurplus` (surplus reinvested in MP and additional labour, money flows to Department I), `SourceForeignTrade` (export of surplus product for gold), `SourceMoneyEconomy` (greater economy in the use of the circulating money: balancing of payments, faster circulation), `SourceHoardRelease` (hoards and reserve funds turned into a circulating medium), `SourceGoldProduction` (newly mined gold enters circulation), `SourceCredit` (deferred realisation via bills/credit). |
| Aggregate realisation-source breakdown | `RealisationSourceMix` | type | `reproduction` | `SurplusCirculationID`, per-source `Pence` rows summing to `TotalSurplusPence`. The accounting balance. |
| Social-capital aggregate snapshot | `SocialCapitalAggregate` | type | `reproduction` | `Period`, `TotalAdvancedPence Pence` (Σ across all `IndustrialCapital`), `TotalAnnualOutputPence Pence`, `TotalAnnualSurplusPence Pence`, `DepartmentIShare` and `DepartmentIIShare` placeholders (Ch. 20–21 will populate the department-specific breakdowns). |
| Question Marx poses and answers | `RealisationPuzzle` | type | `reproduction` | Documentation type: `SurplusCirculationID`, `PuzzleStatement string`, `ResolvedInChapter int64`. Marx raises the question and answers it in Ch. 17 itself; Ch. 20–21 carry the answer into the reproduction schemes. |
| Surplus-circulation store contract | `SurplusCirculationStore` | type | `store` (simulation-engine) | Interface: `Create` / `Get` / `List` / `RecordRealisationSource` / `SnapshotAggregate(period)` |

## Fixtures

- **§ (the question and Marx's answer)** *"The question is where this money comes from, whether it is £1,000 or £100."* Answer: *"The problem itself therefore does not exist"*, and *"it is the capitalist class itself that throws the money into circulation which serves for the realisation of the surplus-value incorporated in the commodities."* → `RealisationPuzzle{ResolvedInChapter: 17}`, the statement recording this answer.

- **§ (capitalist consumption)** In simple reproduction the capitalists spend their whole surplus-value on their own consumption, and it is the money they throw into circulation for it that realises the surplus-value. `RealisationSourceMix{SourceCapitalistConsumption: <all of s>}`.

- **§ (capitalised surplus)** Under accumulation part of the surplus-value is laid out on additional MP and L: `SourceCapitalisedSurplus`. The chapter fixes no share; any split in a fixture is illustrative.

- **§II (economy and hoards before new gold)** Where accumulation calls for more money it *"must be secured either by greater economy in the use of the circulating quantity of money"* or *"by the transformation of money from the form of a hoard into that of a circulating medium"*; *"When all these measures do not suffice, additional gold must be produced"*. → `SourceMoneyEconomy`, `SourceHoardRelease`, then `SourceGoldProduction`. Any share in a fixture is illustrative.

- **§ (gold production)** Newly mined gold is the only source of new money. In Marx's simple-reproduction case the annual production of gold *"merely replaces the money worn out during the year, hence only keeps intact the quantity of social money"*. Any share of gold in a mix is illustrative.

- **§ (the foreign-trade answer, abstracted)** Marx flags foreign trade but Vol. II abstracts from it. The spec records the source category but the canonical fixture has `SourceForeignTrade: 0`.

- **§ (canonical aggregate, Marx's figures)** A capital of £5,000 (£4,000 means of production, £1,000 labour-power) with £1,000 of surplus-value. At 240 pence to the pound: `SurplusCirculation{TotalSurplusPence: 240000}`, `RealisationSourceMix{SourceCapitalistConsumption: 240000}`, `SocialCapitalAggregate{TotalAdvancedPence: 1200000, TotalAnnualOutputPence: 1440000, TotalAnnualSurplusPence: 240000}`.

- **§ (the credit caveat)** Where credit supplies the medium of circulation, payment is deferred: `RealisationSourceMix{SourceCredit: <variable>}` is admissible, but credit proper is Vol. III. The Ch. 17 fixture has `SourceCredit: 0`.

## Invariants

- **Aggregate realisation balances aggregate surplus:** `SurplusCirculation.TotalSurplusPence == RealisationSourceMix.SourceCapitalistConsumption + SourceCapitalisedSurplus + SourceMoneyEconomy + SourceHoardRelease + SourceGoldProduction + SourceForeignTrade + SourceCredit + SurplusCirculation.UnrealisedSurplusPence`. If realisation falls short, `UnrealisedSurplusPence > 0` and a crisis flag is raised. [§: the bookkeeping balance the puzzle demands.]

- **The capitalist's own consumption does not require new money:** money paid by the capitalist for his personal consumption returns to the capitalist class via Department II producers' subsequent purchases of MP from Department I. The aggregate money-stock is not depleted by this circulation. [§: implicit; full demonstration in Ch. 20.]

- **Capitalised surplus also recirculates within the capitalist class:** money paid for additional MP and additional labour-power flows back into the capitalist class through the wage-recipients' subsequent consumption of Department II goods and through Department II's MP purchases from Department I. [§: implicit; full demonstration in Ch. 21.]

- **Gold production is the only source of new money:** `SourceGoldProduction` is the one source that does not redistribute existing money. It does not follow that the social money-stock grows by it: annual gold may merely replace worn coin (Marx's simple-reproduction case), and the stock grows only when the quantity required by circulation does. No Ch. 17 type holds a money stock. [§: gold production.]

- **Foreign trade in this volume is abstracted to zero:** `RealisationSourceMix.SourceForeignTrade == 0` for the canonical Vol. II fixtures. The category is reserved for later population; non-zero values are admissible but mark the analysis as cross-volume. [§: Marx's explicit methodological abstraction.]

- **Credit, when present, defers but does not eliminate the realisation requirement:** `SourceCredit > 0` reduces the immediate money-realisation requirement by the same amount but adds a `DeferredRealisationPence` claim that must eventually be met. Vol. III owns the modelling; Ch. 17 only records the offset. [§: implicit caveat.]

- **The question is a social one:** for a single `IndustrialCapital` the money came from the buyer. For the capitalist class as a whole Marx answers that the class itself throws it into circulation; Ch. 20–21 show this department by department. [§: the framing insight.]

- **`SocialCapitalAggregate.DepartmentIShare` and `DepartmentIIShare` are placeholders here:** Ch. 17 records them as unallocated; Ch. 20–21 populates them. The Ch. 17 spec defines the field shape so Ch. 20's schema is additive, not breaking. [§: forward-looking schema design.]

- **The aggregate annual surplus-value is the sum of per-capitalist annual rates × variable-capital advances:** `SocialCapitalAggregate.TotalAnnualSurplusPence == Σ_capitalists (VariableCapitalAdvance.Pence × AnnualSurplusRate.AnnualBasisPoints / 10000)` from Ch. 16. This cross-chapter integration is the entry point for Part Three. [§: connection back to Ch. 16.]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — new `internal/reproduction` package, `SurplusCirculationStore`, schema migration `NNNNN_v2_ch17_surplus_circulation.sql` + seed `NNNNN_v2_ch17_seed.sql`). Reads `AnnualSurplusRate` (Ch. 16) and `IndustrialCapital` (Ch. 4) from existing packages.
- New domain types: `SurplusCirculation`, `SurplusCirculationID`, `RealisationSource`, `RealisationSourceMix`, `SocialCapitalAggregate`, `RealisationPuzzle`.
- New HTTP endpoints (all under `/v1/reproduction` and proxied to simulation-engine):
  - `POST /v1/reproduction/surplus-circulations` — create with `period`; when `total_surplus_pence` is omitted the server takes it from the Ch. 16 annual rates recorded for the period (422 if there are none).
  - `GET /v1/reproduction/surplus-circulations/{id}` — fetch with the realisation-source mix.
  - `POST /v1/reproduction/surplus-circulations/{id}/realisation-source` — register a `RealisationSource` with `pence`.
  - `GET /v1/reproduction/social-aggregate?period=` — return the `SocialCapitalAggregate` snapshot (with placeholders for department shares).
  - `GET /v1/reproduction/realisation-puzzles` — return the canonical puzzle (for the React panel to display).
- React: extend `web/src/types.ts`; add a Vol. II Ch. 17 panel at `web/src/chapters/vol2/Ch17CirculationOfSurplus.tsx` showing
  1. The question and Marx's Ch. 17 answer at the top, with a link to Ch. 20–21.
  2. A diagram of Marx's figures: £4,000 means of production, £1,000 labour-power, £1,000 surplus-value.
  3. A "where does the money come from?" toy: tweak the mix and see the aggregate stay consistent; flip on credit and watch deferred realisation appear.
  4. A "social aggregate" view that totals all Ch. 16 annual surplus across all simulated capitalists with `DepartmentI` / `DepartmentII` placeholders flagged "populated in Ch. 20".
- Seed migration `NNNNN_v2_ch17_seed.sql`: one `SurplusCirculation` row with Marx's figures (£1,000 of surplus-value); its `RealisationSourceMix`; one `SocialCapitalAggregate` snapshot with unallocated department shares; the canonical `RealisationPuzzle` row. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch17` suffix.

### Explicitly deferred to later chapters

- **The role of money capital in social reproduction** — Vol. II Ch. 18. Ch. 17 raises the puzzle of money; Ch. 18 examines the money-capital required.
- **Historical theories of social-capital reproduction (Quesnay, Smith, Ricardo)** — Vol. II Ch. 19.
- **Simple reproduction of total social capital (two-department scheme)** — Vol. II Ch. 20. The keystone resolution of Ch. 17's puzzle.
- **Extended reproduction (accumulation at the social level)** — Vol. II Ch. 21.
- **Credit-system modelling proper** — Vol. III. Ch. 17 reserves the `SourceCredit` field but does not model it.
- **Gold-production economics** (mining costs, gold-as-commodity vs gold-as-money) — partially Vol. I, fully Vol. III's monetary theory.
- **Foreign-trade realisation** — out of scope. Vol. III touches it; Vol. II abstracts.
- **General rate of profit equalisation** — Vol. III Part Two. Ch. 17 stays within the value-form aggregate.
- **Crisis as failure of realisation** — Vol. III. Ch. 17 records `UnrealisedSurplusPence` as a positive number when realisation falls short; the crisis-theoretic significance lives in Vol. III.
