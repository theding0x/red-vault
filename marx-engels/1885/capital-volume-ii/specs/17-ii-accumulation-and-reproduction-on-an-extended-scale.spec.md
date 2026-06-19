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
| Source of the realising-money | `RealisationSource` | type | `reproduction` | `type RealisationSource string`; constants `SourceCapitalistConsumption` (capitalists spend their own surplus on luxury / personal goods, money returns via Department II), `SourceCapitalisedSurplus` (surplus reinvested in MP and additional labour, money flows to Department I), `SourceForeignTrade` (export of surplus product for gold), `SourceGoldProduction` (newly mined gold enters circulation), `SourceCredit` (deferred realisation via bills/credit). |
| Aggregate realisation-source breakdown | `RealisationSourceMix` | type | `reproduction` | `SurplusCirculationID`, per-source `Pence` rows summing to `TotalSurplusPence`. The accounting balance. |
| Social-capital aggregate snapshot | `SocialCapitalAggregate` | type | `reproduction` | `Period`, `TotalAdvancedPence Pence` (Σ across all `IndustrialCapital`), `TotalAnnualOutputPence Pence`, `TotalAnnualSurplusPence Pence`, `DepartmentIShare` and `DepartmentIIShare` placeholders (Ch. 20–21 will populate the department-specific breakdowns). |
| Question Marx poses (the puzzle Ch. 20–21 answers) | `RealisationPuzzle` | type | `reproduction` | Documentation type: `SurplusCirculationID`, `PuzzleStatement string`, `ResolvedInChapter int64`. Marx is explicit that Ch. 17 raises the question and Ch. 20–21 answer it. |
| Surplus-circulation store contract | `SurplusCirculationStore` | type | `store` (simulation-engine) | Interface: `Create` / `Get` / `List` / `RecordRealisationSource` / `SnapshotAggregate(period)` |

## Fixtures

- **§ (the puzzle as Marx states it)** *"As soon as the surplus-value is realised by the sale of the commodity, the question arises: where does the money come from?"* → `RealisationPuzzle{PuzzleStatement: "Where does the money come from to realise the aggregate annual surplus-value at the social level, given that the capitalists already possess only the money-capital they advanced?", ResolvedInChapter: 21}`. The Ch. 17 spec records the puzzle; Ch. 20 and Ch. 21 resolve it through the reproduction schemes.

- **§ (the first answer: capitalist consumption)** Capitalists spend their personal surplus-revenue on luxuries (yachts, mansions, fine wine). The money flows to Department II (consumption-goods producers), who use it to buy MP from Department I, returning the money to the capital circuit. Test fixture: `RealisationSourceMix{SourceCapitalistConsumption: <80% of surplus>}` is the default Marx works with (the rest being capitalised).

- **§ (the second answer: capitalised surplus)** Capitalists reinvest part of their surplus as additional MP and L. The money flows to Department I (means-of-production producers) and to additional labourers. Test fixture: `RealisationSourceMix{SourceCapitalisedSurplus: <20% of surplus>}`.

- **§ (the gold-production answer)** Newly mined gold enters circulation. Marx treats this as a minor but real source: the gold-producing industry's own surplus is itself realised in the form of money, and the increment to the social money-supply lubricates the realisation of other surplus. Test fixture: `RealisationSourceMix{SourceGoldProduction: <1% of surplus>}`.

- **§ (the foreign-trade answer, abstracted)** Marx flags foreign trade but Vol. II abstracts from it. The spec records the source category but the canonical fixture has `SourceForeignTrade: 0`.

- **§ (canonical aggregate)** For a hypothetical society with 100 capitalists each producing £78 of annual surplus (the Spinning Mill 1871 fixture × 100), `SurplusCirculation{TotalSurplusPence: 780000}`. `RealisationSourceMix`: capitalist consumption £624000 (80%), capitalised surplus £156000 (20%), gold-production £7800 (1%), foreign-trade £0. Sum = £787800, with the 1% gold being an INCREMENT (not a redistribution), illustrating how the gold-stock grows alongside the social capital.

- **§ (the credit caveat)** *"…to the extent that the credit system supplies the medium of circulation, money in advance is replaced by promises to pay"* → `RealisationSourceMix{SourceCredit: <variable>}` is admissible but Marx flags that the credit modelling proper is Vol. III. The Ch. 17 fixture has `SourceCredit: 0` by default.

## Invariants

- **Aggregate realisation balances aggregate surplus:** `SurplusCirculation.TotalSurplusPence == RealisationSourceMix.SourceCapitalistConsumption + SourceCapitalisedSurplus + SourceGoldProduction + SourceForeignTrade + SourceCredit + SurplusCirculation.UnrealisedSurplusPence`. If realisation falls short, `UnrealisedSurplusPence > 0` and a crisis flag is raised. [§: the bookkeeping balance the puzzle demands.]

- **The capitalist's own consumption does not require new money:** money paid by the capitalist for his personal consumption returns to the capitalist class via Department II producers' subsequent purchases of MP from Department I. The aggregate money-stock is not depleted by this circulation. [§: implicit; full demonstration in Ch. 20.]

- **Capitalised surplus also recirculates within the capitalist class:** money paid for additional MP and additional labour-power flows back into the capitalist class through the wage-recipients' subsequent consumption of Department II goods and through Department II's MP purchases from Department I. [§: implicit; full demonstration in Ch. 21.]

- **Gold-production is the only source that actually adds to the social money-stock:** `SourceGoldProduction` is a true increment; all other realisation sources merely redistribute the existing money-stock. Test asserts that, in any period, the social money-stock grows by exactly `SourceGoldProduction.Pence`. [§: Marx's implicit answer to the "where does the money come from" puzzle when no credit is available.]

- **Foreign trade in this volume is abstracted to zero:** `RealisationSourceMix.SourceForeignTrade == 0` for the canonical Vol. II fixtures. The category is reserved for later population; non-zero values are admissible but mark the analysis as cross-volume. [§: Marx's explicit methodological abstraction.]

- **Credit, when present, defers but does not eliminate the realisation requirement:** `SourceCredit > 0` reduces the immediate money-realisation requirement by the same amount but adds a `DeferredRealisationPence` claim that must eventually be met. Vol. III owns the modelling; Ch. 17 only records the offset. [§: implicit caveat.]

- **The realisation puzzle is unresolvable at the individual-capital level:** for any single `IndustrialCapital`, asking "where does the money to realise my surplus come from?" is meaningless — the money came from the buyer, who is another capitalist or worker. The puzzle exists ONLY at the social-aggregate level, and is resolvable only by Ch. 20–21's department-mix accounting. [§: the framing insight.]

- **`SocialCapitalAggregate.DepartmentIShare` and `DepartmentIIShare` are placeholders here:** Ch. 17 records them as unallocated; Ch. 20–21 populates them. The Ch. 17 spec defines the field shape so Ch. 20's schema is additive, not breaking. [§: forward-looking schema design.]

- **The aggregate annual surplus-value is the sum of per-capitalist annual rates × variable-capital advances:** `SocialCapitalAggregate.TotalAnnualSurplusPence == Σ_capitalists (VariableCapitalAdvance.Pence × AnnualSurplusRate.AnnualBasisPoints / 10000)` from Ch. 16. This cross-chapter integration is the entry point for Part Three. [§: connection back to Ch. 16.]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — new `internal/reproduction` package, `SurplusCirculationStore`, schema migration `NNNNN_v2_ch17_surplus_circulation.sql` + seed `NNNNN_v2_ch17_seed.sql`). Reads `AnnualSurplusRate` (Ch. 16) and `IndustrialCapital` (Ch. 4) from existing packages.
- New domain types: `SurplusCirculation`, `SurplusCirculationID`, `RealisationSource`, `RealisationSourceMix`, `SocialCapitalAggregate`, `RealisationPuzzle`.
- New HTTP endpoints (all under `/v1/reproduction` and proxied to simulation-engine):
  - `POST /v1/reproduction/surplus-circulations` — create with `period`; server snapshots `TotalSurplusPence` from existing Ch. 16 data.
  - `GET /v1/reproduction/surplus-circulations/{id}` — fetch with the realisation-source mix.
  - `POST /v1/reproduction/surplus-circulations/{id}/realisation-source` — register a `RealisationSource` with `pence`.
  - `GET /v1/reproduction/social-aggregate?period=` — return the `SocialCapitalAggregate` snapshot (with placeholders for department shares).
  - `GET /v1/reproduction/realisation-puzzles` — return the canonical puzzle (for the React panel to display).
- React: extend `web/src/types.ts`; add a Vol. II Ch. 17 panel at `web/src/chapters/vol2/Ch17CirculationOfSurplus.tsx` showing
  1. The "puzzle" statement at the top with a link to Ch. 20–21 where it's resolved.
  2. A Sankey diagram of the canonical 100-spinning-mill fixture: total surplus flows out by source — capitalist consumption (80%), capitalised surplus (20%), gold-production (1%), foreign-trade (0%).
  3. A "where does the money come from?" toy: tweak the mix and see the aggregate stay consistent; flip on credit and watch deferred realisation appear.
  4. A "social aggregate" view that totals all Ch. 16 annual surplus across all simulated capitalists with `DepartmentI` / `DepartmentII` placeholders flagged "populated in Ch. 20".
- Seed migration `NNNNN_v2_ch17_seed.sql`: one `SurplusCirculation` row for the canonical 100-spinning-mill aggregate; its `RealisationSourceMix`; one `SocialCapitalAggregate` snapshot with unallocated department shares; the canonical `RealisationPuzzle` row. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch17` suffix.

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
