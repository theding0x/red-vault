---
volume: 2
chapter: 3
title: The Circuit of Commodity-Capital
status: proposed
primary_service: simulation-engine
text: "[[03-the-circuit-of-commodity-capital]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| The circuit of commodity-capital C′ — M′ — C … P … C′ | `CommodityCircuit` | type | `circulation` (existing pkg in simulation-engine; add file alongside `MoneyCircuit` from Ch.1 and `ProductiveCircuit` from Ch.2) | Records the third lens on the circuit: opens and closes in commodity-form |
| Commodity-capital circuit identity | `CommodityCircuitID` | type | `circulation` | `type CommodityCircuitID string`; 96-bit hex from `crypto/rand` via `NewCommodityCircuitID()` |
| Phase of the commodity-circuit | `CommodityMoment` | type | `circulation` | `type CommodityMoment string`; constants `MomentCPrime`, `MomentCMPrime`, `MomentMC`, `MomentP`, `MomentCPrimeReturn` (six markers; opens at `MomentCPrime`, closes at `MomentCPrimeReturn`) |
| Opening commodity-capital (C′ = C + c) | `OpeningCommodityCapital` | type | `circulation` | The starting state: capital-value already augmented by surplus-value in commodity-form. Holds `CommodityCircuitID`, `CommodityID`, `CapitalValuePence Pence`, `SurplusValuePence Pence`, `Total() Pence` (= C + c) |
| Realisation phase C′ — M′ | `CommodityRealisation` | type | `circulation` | The opening circulation phase: sale of the whole commodity-product. `RealisedPence Pence`, `SoldAt time.Time`; must equal `OpeningCommodityCapital.Total()` when sold at value |
| Branching point m — c (revenue) vs. M — C (reproduction) | `MoneyBranching` | type | `circulation` | Splits realised money into `ReproductionFundPence` (returns to circuit as M for M—C) and `RevenuePence` (leaves the circuit as m for c—m—c); records `CapitalisedPence` if part of m is reinvested (extended reproduction) |
| Purchase phase M — C(L+MP) | `CommodityPurchase` | type | `circulation` | The closing circulation phase: re-acquires labour-power and means of production. `LabourPence Pence`, `MeansPence Pence`, `LabourPowerHours int64`, `MeansCapacityHours int64`; proportional law from Ch.1 still holds |
| Productive phase (P) | `CommodityProductive` | type | `circulation` | The non-circulation phase between the two C′ extremes; `ConstantPence`, `VariablePence` (= the c+v of the just-purchased C), produces the closing C′ |
| Closing commodity-capital (C′ returned) | `ClosingCommodityCapital` | type | `circulation` | The exit state: same form as the opening, possibly larger. `CapitalValuePence Pence`, `SurplusValuePence Pence`, `IsExtended() bool` (true when Total() > opening Total()) |
| Aliquot partial sale (sub-division of C′ into c-pence + v-pence + s-pence per pound) | `AliquotSplit` | type | `circulation` | Per-unit decomposition: `ConstantPerUnit Pence`, `VariablePerUnit Pence`, `SurplusPerUnit Pence`; lets a partial sale recover proportional shares of c, v, s rather than wholesale c-first then s-last |
| Successive (partial) realisation events | `PartialRealisation` | type | `circulation` | `CommodityCircuitID`, `PoundsSold int64`, `RealisedPence Pence`, `ConstantRecoveredPence`, `VariableRecoveredPence`, `SurplusRecoveredPence`; the sum across partials must equal the full C′ |
| External-C presupposition flag | `RequiresExternalCommodities bool` | field of `CommodityCircuit` | `circulation` | Marker that C (= L + MP) must exist *outside* this circuit as another capital's C′; opening the circuit when no external supply exists returns `ErrExternalCommoditiesUnavailable` |
| Commodity-circuit store contract | `CommodityCircuitStore` | type | `store` (simulation-engine) | Interface: Create / Get / List / RecordRealisation / RecordPartialRealisation / RecordBranching / RecordPurchase / RecordProduction / Close |
| Memory store | `Memory.CommodityCircuits` | field | `store` | `map[CommodityCircuitID]CommodityCircuit` |
| MySQL store | `MySQL` methods | code | `store` | New tables `commodity_circuits`, `commodity_circuit_partials`, `commodity_circuit_branchings`; FKs to circuits |

## Fixtures

- **Opening identity** *"The general formula for the circuit of commodity-capital is: C' — M' — C ... P ... C'."* → A `CommodityCircuit` always opens at `MomentCPrime` with an `OpeningCommodityCapital` and closes at `MomentCPrimeReturn` with a `ClosingCommodityCapital`. Unlike `MoneyCircuit` (which opens at M) and `ProductiveCircuit` (which opens at P), this circuit's opening extreme carries both capital-value *and* surplus-value.
- **C′ is two-fold from the start** *"As commodity-capital it is always two-fold … from the point of view of value, it is the capital-value P plus the surplus-value s produced by the functioning of P."* → `OpeningCommodityCapital.Validate()` requires `SurplusValuePence > 0` (a C′ with zero surplus would be a C, not a C′; that opens a `ProductiveCircuit` from Ch.2, not a `CommodityCircuit`).
- **Spinning Mill 1871, full sale (carried from Ch.1)** *"the 10,000 lbs. of yarn worth £500"*, of which *"the value of 8,440 lbs., equal to £422, is equal to the capital-value less the surplus-value"* → `OpeningCommodityCapital{CapitalValuePence: 42200, SurplusValuePence: 7800}`, `Total() = 50000`, `CommodityRealisation{RealisedPence: 50000}`. Wholesale path: replace c+v (£422) and book s (£78) as revenue or accumulation.
- **Wholesale partial sale (constant first)** *"If the capitalist sells first 8,440 lbs. of yarn at £422, then these 8,440 lbs. of yarn represent C, the capital-value in commodity-form. The surplus-product of 1,560 lbs. of yarn, contained besides in C' and equal to a surplus value of £78, does not circulate until later."* → A `PartialRealisation{PoundsSold: 8440, RealisedPence: 42200, ConstantRecoveredPence: 37200, VariableRecoveredPence: 5000, SurplusRecoveredPence: 0}` followed by a second partial selling the remaining 1,560 lbs for £78 of surplus. The two partials sum to the whole C′.
- **Two-step c then v** *"Or if he sells 7,440 lbs. of yarn worth £372, and then 1,000 lbs. of yarn worth £50, he might replace the means of production (the constant capital c) with the first part of C, and the variable capital v, the labour-power, with the second part of C"* → A two-`PartialRealisation` sequence: `{PoundsSold: 7440, ConstantRecoveredPence: 37200}` then `{PoundsSold: 1000, VariableRecoveredPence: 5000}`, leaving 1,560 lbs to circulate the surplus.
- **Aliquot decomposition per pound** *"c = 0.744 lbs. of yarn = 8.928 d. / v = 0.100 lbs. of yarn = 1.200 d. / s = 0.156 lbs. of yarn = 1.872 d. / c + v + s = 1 lb. of yarn = 12 d."* → `AliquotSplit{ConstantPerUnit: 8, VariablePerUnit: 1, SurplusPerUnit: 2}` per pound (sum = 12 pence, then with rounding-residue tracked separately so partial sums close exactly on the £500 grand total). **Note: 8.928 + 1.200 + 1.872 = 12.000 in fractional pence; the spec models pence as int64, so the aliquot row carries a `ResidueDeciPence int64` field that sums to zero across all pounds in a circuit.**
- **Three-partial aliquot reconciliation (the worked grand-total table)** *"Grand Total: Constant capital 7,440 lbs. of yarn = £372 / Variable capital 1,000 lbs. of yarn = £50 / Surplus-value 1,560 lbs. of yarn = £78 / Total 10,000 lbs. of yarn = £500"* → The fixture `SpinningMill1871Aliquot` exercises three `PartialRealisation` rows whose `ConstantRecoveredPence` sum to 37200, `VariableRecoveredPence` sum to 5000, `SurplusRecoveredPence` sum to 7800, and `PoundsSold` sum to 10000. The first-row split (5,535.360 + 744.000 + 1,160.640 lbs ⇒ £276.768 + £37.200 + £58.032) is captured as `PartialRealisation{PoundsSold: 7440, ConstantRecoveredPence: 27677, VariableRecoveredPence: 3720, SurplusRecoveredPence: 5803, ResidueDeciPence: 0}` (rounding deferred to the cross-partial residue). **The £57 figure in Marx's "Grand Total" line for Variable capital is a print error in the source — the column sums to £50; the spec uses £50 to keep the invariants closed.**
- **Branching at M′** *"In Form III the self-expanded capital, in the shape of the total commodity-product, forms the starting-point… Not until its transformation into money has been accomplished does the movement branch out into movements of capital and of revenue."* → `MoneyBranching` runs *after* `CommodityRealisation` and *before* `CommodityPurchase`: `{ReproductionFundPence: 42200, RevenuePence: 7800, CapitalisedPence: 0}` for simple reproduction; `{ReproductionFundPence: 42200, RevenuePence: 0, CapitalisedPence: 7800}` for fully-accumulating extended reproduction; or any split in between. The sum `ReproductionFundPence + RevenuePence + CapitalisedPence == CommodityRealisation.RealisedPence`.
- **Closing C′ ≥ opening C′** *"if simple reproduction takes place in this form, the C' at the terminal point is equal in size to the C' at the starting-point. If a part of the surplus-value enters into the capital circuit, C'', an enlarged C', appears at the close instead of C'."* → `ClosingCommodityCapital.Total() >= OpeningCommodityCapital.Total()`; equality is simple reproduction, strict inequality is extended reproduction (`IsExtended() == true`). The strict inequality requires `MoneyBranching.CapitalisedPence > 0` in the preceding cycle.
- **External-C presupposition** *"C' ... C' on the contrary presupposes the existence of C (equal to L plus MP) as commodities of others in the hands of others"* → Opening a `CommodityCircuit` requires `RequiresExternalCommodities == true` to be acknowledged at construction; the `RecordPurchase` step returns `ErrExternalCommoditiesUnavailable` if no other circuit (or external supply seed) can furnish the L+MP that `CommodityPurchase` consumes. The first `MoneyCircuit` (Ch.1) carries no such precondition; this is the structural break.

## Invariants

- **Form III opens with C′, not C, and not M, not P:** `CommodityCircuit.OpeningCommodityCapital.SurplusValuePence > 0` is required. A circuit constructed with zero surplus at the opening extreme returns `ErrNotCommodityCapital`. *"C' as C does not appear in the circuit of an individual industrial capital as a form of this capital but as a form of some other industrial capital"* [§I, on the asymmetry of C vs C′].
- **Phase order is C′ → C′—M′ → branching → M—C → P → C′ (return):** `RecordRealisation` must precede `RecordBranching`, which must precede `RecordPurchase`, which must precede `RecordProduction`, which must precede `Close`. Out-of-order calls return `ErrInvalidPhaseTransition`. [§ on Form III: *"the two phases of the circulation process open the circuit … next follows P … the circuit closes with the result of the process of production, C'"*]
- **Realisation at value:** When the simulation is run at value (no price-value divergence yet — that lens lands in Vol. III), `CommodityRealisation.RealisedPence == OpeningCommodityCapital.Total()`. *"it is assumed besides that C' is sold at its value, so that it is only a question of its transformation from the commodity-form into the money-form."* [§ on C′—M′]. Price-value divergence is flagged for Vol. III and explicitly **not** modelled here.
- **Branching closes the realised money:** `MoneyBranching.ReproductionFundPence + MoneyBranching.RevenuePence + MoneyBranching.CapitalisedPence == CommodityRealisation.RealisedPence`. The reproduction fund must cover the next M—C in full: `MoneyBranching.ReproductionFundPence == CommodityPurchase.LabourPence + CommodityPurchase.MeansPence`. [§ on Form III: *"the movement branch[es] out into movements of capital and of revenue"*]
- **Partial sales sum to the whole C′:** Σ `PartialRealisation.PoundsSold == OpeningCommodityCapital.PoundsTotal`; Σ `PartialRealisation.ConstantRecoveredPence == OpeningCommodityCapital.CapitalValuePence × (c-share)`; Σ `PartialRealisation.VariableRecoveredPence == OpeningCommodityCapital.CapitalValuePence × (v-share)`; Σ `PartialRealisation.SurplusRecoveredPence == OpeningCommodityCapital.SurplusValuePence`; Σ `PartialRealisation.ResidueDeciPence == 0`. [§ on aliquot parts of C′: *"All the elements — c, v and s — contained in the yarn are divisible into the same component parts"*]
- **Simple vs. extended reproduction:** `ClosingCommodityCapital.Total() >= OpeningCommodityCapital.Total()`. Equality ⇔ `MoneyBranching.CapitalisedPence == 0` in the preceding pass. Strict inequality ⇔ `MoneyBranching.CapitalisedPence > 0` in the preceding pass. *"if simple reproduction takes place in this form, the C' at the terminal point is equal in size to the C' at the starting-point."* [§ on Form III's reproduction lens]
- **External-C is a precondition, not a side-effect:** `CommodityCircuit.RequiresExternalCommodities` is always `true` (an invariant of Form III itself, not a per-circuit flag); attempts to `RecordPurchase` without a registered external L+MP source return `ErrExternalCommoditiesUnavailable`. *"C is presupposed twice outside the circuit"* [§ on C′—M′—C].
- **Magnitude (not just form) changes across the productive phase:** Unlike Ch.1's M—C → P (form change, magnitude preserved) and unlike Ch.2's M—C → P (likewise), here the closing C′ may exceed the opening C′ in magnitude when accumulation occurs. The store must record both magnitudes and not collapse them. *"the transformation, in the first place, does not merely concern the functional form of capital but also the magnitude of its value"* [§ on the C′ ↔ C′ asymmetry vs Forms I/II].

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extend the existing `internal/circulation` package introduced in Ch.1 and grown in Ch.2; add `CommodityCircuit` alongside `MoneyCircuit` and `ProductiveCircuit`; new `CommodityCircuitStore`; schema migration `NNNNN_v2_ch03_commodity_circuits.sql` + seed `NNNNN_v2_ch03_seed.sql`). `api-gateway` (touched — new proxy rules for `/v1/commodity-circuits`). `market-service` is *not* touched; the external-C precondition is represented by a flag on the circuit, not by a runtime call to another service in this chapter.
- New domain types:
  - `CommodityCircuit` — root aggregate, holds `CommodityCircuitID`, `AgentID`, current `CommodityMoment`, timestamps, references to all phases and partials
  - `CommodityMoment` — typed enum naming the six markers of Form III
  - `OpeningCommodityCapital`, `CommodityRealisation`, `MoneyBranching`, `CommodityPurchase`, `CommodityProductive`, `ClosingCommodityCapital` — the phase records
  - `PartialRealisation`, `AliquotSplit` — sub-records of `CommodityRealisation` for the aliquot worked example
- New HTTP endpoints (all prefixed `/v1/commodity-circuits` and proxied to simulation-engine, mux syntax `"METHOD /v1/..."`):
  - `POST /v1/commodity-circuits` — open a circuit at moment C′ with an `agent_id`, `commodity_id`, `capital_value_pence`, `surplus_value_pence`, `pounds_total`
  - `GET /v1/commodity-circuits/{id}` — fetch the full circuit including all recorded phases and partials
  - `GET /v1/commodity-circuits` — list, optionally filter `?agent_id=` or `?moment=`
  - `POST /v1/commodity-circuits/{id}/realise` — record C′—M′ as a wholesale event: `realised_pence`, `sold_at`
  - `POST /v1/commodity-circuits/{id}/realise-partial` — append one `PartialRealisation` row: `pounds_sold`, `realised_pence`, `constant_recovered_pence`, `variable_recovered_pence`, `surplus_recovered_pence`, `residue_deci_pence`
  - `POST /v1/commodity-circuits/{id}/branch` — record the m vs M split: `reproduction_fund_pence`, `revenue_pence`, `capitalised_pence`
  - `POST /v1/commodity-circuits/{id}/purchase` — record M—C(L+MP): `labour_pence`, `means_pence`, `labour_power_hours`, `means_capacity_hours`
  - `POST /v1/commodity-circuits/{id}/produce` — record P: `constant_pence`, `variable_pence`
  - `POST /v1/commodity-circuits/{id}/close` — record the closing C′: `capital_value_pence`, `surplus_value_pence`, `pounds_total`; computes `IsExtended()` and seals the circuit
- React: add `CommodityCircuit` and all phase types to `web/src/types.ts`; add corresponding API functions to `web/src/api.ts`; add a Vol. II Ch. 3 panel at `web/src/chapters/vol2/Ch03CircuitCommodityCapital.tsx` showing
  1. A horizontal timeline with C′ at both ends and the branching point rendered as an explicit fork between m→revenue and M→reproduction
  2. The Spinning Mill 1871 fixture pre-loaded, with two views toggleable: wholesale realisation and three-partial aliquot realisation
  3. A live reproduction-mode toggle (Simple vs. Extended) that drives the `MoneyBranching` split and shows the resulting opening vs. closing C′ magnitudes side-by-side
  4. A small badge calling out the external-C precondition (Marx's *"C is presupposed twice outside the circuit"*) — this is the chapter's most load-bearing structural claim
- Seed migration `NNNNN_v2_ch03_seed.sql`: two `CommodityCircuit` exemplars from §III — `SpinningMill1871Simple` (simple reproduction: opening C′ = closing C′ = £500, `MoneyBranching.RevenuePence = 7800`) and `SpinningMill1871Extended` (extended reproduction: opening C′ = £500, closing C′ = £578, `MoneyBranching.CapitalisedPence = 7800`, `RevenuePence = 0`). Plus the three-row `SpinningMill1871Aliquot` `PartialRealisation` set on the first exemplar. Seed IDs follow `5eed00000000000000` + chapter code `03` + per-row suffix (e.g. `5eed00000000000000030001` for the simple circuit).
- Roadmap: flip `docs/architecture.md` row for Vol. II Ch. 3 to `Done` and add a `### Ch. 03 — what was built` section.

### Explicitly deferred to later chapters

- **The unified treatment of all three circuit-forms** (showing the three circuits as one continuous movement of industrial capital) — Vol. II Ch. 4. This chapter intentionally treats C′…C′ in isolation as the third lens, not as the synthesis.
- **Time of circulation** (selling time as a non-zero duration; capital held idle in the C′—M′ phase) — Vol. II Ch. 5. Here `SoldAt` is a single timestamp; the *interval* over which a sale unfolds, and the consequences for valorisation, are out of scope.
- **Costs of circulation** (storage, transport, bookkeeping costs that eat into surplus during C′—M′ and M—C) — Vol. II Ch. 6. The realised pence here equals the value sold; no deductions.
- **Turnover time and the number of turnovers per year** — Vol. II Ch. 7+. The closing C′ is the next opening C′ of the *same* circuit only in the Ch.3 lens; treating a year's worth of repeated C′…C′ as one aggregate movement waits.
- **Fixed vs. circulating capital** — Vol. II Ch. 8+. `CommodityPurchase.MeansPence` here is treated as a single bucket; the distinction between machinery (slowly transferred) and raw materials (fully consumed) is deferred.
- **The reproduction schemes (Department I / Department II)** — Vol. II Ch. 18+. The external-C precondition motivates the schemes but does not construct them; the `RequiresExternalCommodities` flag is a placeholder for the inter-departmental flows that Ch. 18+ will model.
- **Price-value divergence** (selling above or below value, the effect on realised surplus) — Vol. III. Marx is explicit here: *"it is assumed besides that C' is sold at its value"*. The spec honours that assumption.
- **Profit, average rate of profit, prices of production** — Vol. III (finance-service).
- **Joint-stock and state capital aggregation** — flagged by Marx in this chapter as part of the social-capital lens, but the simulation models only individual industrial capitals until the reproduction schemes (Vol. II Ch. 18+).
- **Quesnay's *Tableau économique* as a worked precedent** — referenced in Marx's closing paragraph as the historical use of Form III, but reproducing the *Tableau* itself is out of scope for this chapter and not on any later chapter's roadmap.
---
volume: 2
chapter: 3
title: The Circuit of Commodity-Capital
status: proposed
primary_service: simulation-engine
text: "[[03-the-circuit-of-commodity-capital]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| The commodity-capital circuit C'—M'—C … P … C' | `CommodityCircuit` | type | `circulation` (simulation-engine) | The third lens on the circuit, starting and ending in C' (commodity-capital, = capital-value + surplus-value). |
| Commodity-circuit identity | `CommodityCircuitID` | type | `circulation` | `type CommodityCircuitID string`; 96-bit hex via `NewCommodityCircuitID()` (`crypto/rand`) |
| C'' — augmented C' that closes an extended-reproduction circuit | `CommodityAugmented` | type | `circulation` | Records C' at circuit close when `Mode == ReproductionExtended`; carries `ValueOriginal`, `ValueSurplus`, and `Capitalised Pence` (the portion of surplus already converted to additional productive elements). |
| Per-pound value decomposition (c / v / s components of any aliquot share of C') | `ValueComposition` | type | `circulation` | Pure-value record: `ConstantShare Pence`, `VariableShare Pence`, `SurplusShare Pence`. Embedded in `CommodityCircuit` and in every `SuccessivePartialSale`. |
| Successive partial sale (piecemeal realisation of C') | `SuccessivePartialSale` | type | `circulation` | A realisation slice when C' is sold in tranches. `CommodityCircuitID`, `Quantity`, `RealisedPence Pence`, `Decomposition ValueComposition`, `SoldAt time.Time`. The sum across all sales' `Decomposition` must equal the circuit's total. |
| MP-source presupposition (C as another capital's C') | `MeansOfProductionSource` | type | `circulation` | The second-extreme C of M—C: `CommodityCircuitID` (this circuit), `SourceCommodityCircuitID` (the supplier's circuit, nullable for merchant/import), `SourceKind` (`ProducerCircuit` \| `MerchantHolding` \| `Import`). Records the intertwining of circuits. |
| Source kind for the second-extreme C | `MeansOfProductionSourceKind` | type | `circulation` | `type MeansOfProductionSourceKind string`; constants `SourceProducerCircuit`, `SourceMerchantHolding`, `SourceImport` |
| Material adequacy of accumulation (the additional MP must already exist in C') | `MaterialAdequacyCheck` | type | `circulation` | Method on `CommodityCircuit`: `EnsureMaterialAdequacy(extraCapitalisation Pence) error` returns `ErrInsufficientMaterialBase` when the capitalised surplus cannot be matched by existing MP elements at constant productivity. |
| Social-capital lens flag | `SocialCapitalLens` | type | `circulation` | `type SocialCapitalLens bool`; when set on a `CommodityCircuit`, list/aggregate endpoints expose the circuit as a contributor to total-social-capital movement (Vol. II Ch. 18–21 picks this up). |
| Commodity-circuit store contract | `CommodityCircuitStore` | type | `store` (simulation-engine) | Interface: `Create` / `Get` / `List` / `RecordPartialSale` / `LinkMPSource` / `Close(id, terminalC')` |
| Memory store | `Memory.CommodityCircuits` | field | `store` | `map[CommodityCircuitID]CommodityCircuit` |
| MySQL store | `MySQL` methods | code | `store` | New tables `commodity_circuits`, `successive_partial_sales`, `mp_sources`; FKs to `commodity_circuits.id` |

## Fixtures

- **C′ is the product of P** *"the capital-value P plus the surplus-value s produced by the functioning of P"* → the Spinning Mill 1871 C′ carries `LivingLabourMinutes == 307200` (£128 of new value at 24 minutes to the penny); less v = £50 this yields `SurplusPence == 7800`. Its C″ carries 363,960 minutes: v″ = 5924 yields s″ = 9241. A C′ claiming any other s returns `ErrSurplusNotFromLabour`.

- **§intro** *"In any event C' always inaugurates the circuit as a commodity-capital which is equal to capital-value plus surplus-value."* → Spinning Mill 1871 fixture for C'…C': `CommodityCircuit{Initial: CommodityCapital{ValueOriginal: 42200, ValueSurplus: 7800}, Total: 50000}` (Pence). The opening magnitude is £500, not £422 — this distinguishes the lens from Ch. 1's M…M'.

- **Per-pound decomposition table** *"c = 0.744 lbs. of yarn = 8.928 d. / v = 0.100 lbs. of yarn = 1.200 d. / s = 0.156 lbs. of yarn = 1.872 d. / c + v + s = 1 lb. of yarn = 12 d."* → For any partial sale, `ValueComposition{ConstantShare: ⌊quantity * 0.744 * unitPricePence⌋, VariableShare: ⌊quantity * 0.100 * unitPricePence⌋, SurplusShare: ⌊quantity * 0.156 * unitPricePence⌋}`. The per-pound shares (in decapence: 89, 12, 19) are the canonical Spinning Mill ratios. Tests assert the sums match Marx's three-partial-sale tables exactly.

- **Three successive partial sales** *(text gives three subdivisions of the 10,000 lbs)* —
  - Sale 1: 7,440 lbs at £372 → decomposes as `ValueComposition{ConstantShare: 27676.8, VariableShare: 3720, SurplusShare: 5803.2}` decipence (using Marx's fractional shares 5,535.360 / 744 / 1,160.640 lbs).
  - Sale 2: 1,000 lbs at £50 → `ValueComposition{ConstantShare: 3720, VariableShare: 500, SurplusShare: 780}`.
  - Sale 3: 1,560 lbs at £78 → `ValueComposition{ConstantShare: 5803.2, VariableShare: 780, SurplusShare: 1216.8}`.
  - Grand total across the three: c = £372, v = £50, s = £78. (Marx's tabulated subtotals — the spec uses these as the canonical regression fixture for partial-sale decomposition.)

- **Reproduction-mode parity** *"if simple reproduction takes place in this form, the C' at the terminal point is equal in size to the C' at the starting-point. If a part of the surplus-value enters into the capital circuit, C'', an enlarged C', appears at the close instead of C'."* → Two test fixtures: simple-reproduction circuit closes with `CommodityAugmented.Total == CommodityCircuit.Initial.Total`; extended-reproduction circuit closes with `CommodityAugmented.Total > CommodityCircuit.Initial.Total` and `Capitalised > 0`.

- **MP-source intertwining** *"coal, machinery, etc., represent the commodity-capital of the mine-owner, of the capitalist machine-manufacturer"* → Test fixture: a Spinning Mill commodity-circuit `LinkMPSource(spinningCircuitID, mineCircuitID, SourceProducerCircuit)` for coal; `LinkMPSource(spinningCircuitID, machineMakerCircuitID, SourceProducerCircuit)` for spindles; `LinkMPSource(spinningCircuitID, nil, SourceImport)` for raw cotton. The `mp_sources` table records the dependency graph between circuits.

- **Material adequacy of accumulation** *"reproduction on an extended scale, productivity remaining otherwise constant, can take place only when the part of the surplus-product to be capitalised already contains the material elements of the additional productive capital"* → `EnsureMaterialAdequacy(7800)` on the Spinning Mill 1871 circuit returns `ErrInsufficientMaterialBase` unless the corresponding `mp_sources` already produce enough additional MP to absorb £78 of capitalisation. (The actual social-capital balancing is deferred to Ch. 20–21; Ch. 3 only enforces the per-circuit material-presence check.)

## Invariants

- **s is derived, in Form III as in Forms I and II (#599):** at the opening and at the close, `SurplusPence == RoundHalfUp(LivingLabourMinutes / 24) - VariablePence`. Form III begins with C′, but C′ is the result of a preceding P; to treat its s as given would sever the form from the production that it presupposes. Only a first investment with neither s nor labour is exempt. The labour is stated by the caller, so the rule secures consistency and does not observe production. [§I, L-Cp2]

- **C'…C' opens with capital-value PLUS surplus-value:** `CommodityCircuit.Initial.Total == ValueOriginal + ValueSurplus` and `ValueSurplus > 0` for every well-formed circuit (a circuit with zero surplus is a degenerate first-investment case, allowed only when explicitly flagged `IsFirstInvestment: true`). [§intro, "C' always inaugurates the circuit as a commodity-capital which is equal to capital-value plus surplus-value"]

- **Simple reproduction in C'…C' preserves the terminal magnitude:** `CommodityAugmented.Total == CommodityCircuit.Initial.Total` when `Mode == ReproductionSimple`. [§intro, "if simple reproduction takes place in this form, the C' at the terminal point is equal in size to the C' at the starting-point"]

- **Extended reproduction in C'…C' produces C'' > C':** `CommodityAugmented.Total > CommodityCircuit.Initial.Total` and `CommodityAugmented.Capitalised > 0` when `Mode == ReproductionExtended`. [§intro, "C'', an enlarged C', appears at the close instead of C'"]

- **Per-pound decomposition is closed under summation:** for any complete set of `SuccessivePartialSale` rows for a circuit, `Σ Decomposition.ConstantShare == ValueOriginal_c`, `Σ Decomposition.VariableShare == ValueOriginal_v`, and `Σ Decomposition.SurplusShare == ValueSurplus`. [Marx's three-partial-sale tables show this explicitly.]

- **Every aliquot share of C' carries the same c/v/s ratio:** `Decomposition.ConstantShare / RealisedPence == ValueOriginal_c / Initial.Total` (and similarly for v and s) up to integer-pence rounding. [Marx: "All the elements — c, v and s — contained in the yarn are divisible into the same component parts, and so is every individual pound of yarn"]

- **The second-extreme C must trace back to a producer, a merchant, or an import:** every `MeansOfProductionSource` row has `SourceKind != ""` and, for `SourceProducerCircuit`, `SourceCommodityCircuitID` must reference an existing circuit. A C without a source is a presupposition the simulation cannot satisfy and `Create` returns `ErrUnsourcedMeansOfProduction`. [§: "C is presupposed twice outside the circuit"]

- **Material adequacy precedes value adequacy for accumulation:** `Capitalise()` (from Ch. 2) when called against a `CommodityCircuit` first invokes `EnsureMaterialAdequacy(amount)` and fails with `ErrInsufficientMaterialBase` if the material elements are absent, even if the monetary surplus is present. [§: "Increased productivity can increase only the substance of capital but not its value; but therewith it creates additional material for the self-expansion of that value."]

- **C'…C' as social-capital lens exposes aggregation:** when `SocialCapitalLens == true`, `List` returns rows formatted for aggregation; an aggregate endpoint sums `Initial.Total` and `CommodityAugmented.Total` across all circuits of a given period. The actual two-department breakdown is deferred to Ch. 20–21. [§: "C'…C' as a form of movement of social capital as well as of the surplus-value, or surplus-product, generated by it"]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extends `internal/circulation` with `CommodityCircuit` and friends; new schema migration `NNNNN_v2_ch03_commodity_circuits.sql` + seed `NNNNN_v2_ch03_seed.sql`). No other service is touched.
- New domain types: `CommodityCircuit`, `CommodityCircuitID`, `CommodityAugmented`, `ValueComposition`, `SuccessivePartialSale`, `MeansOfProductionSource`, `MeansOfProductionSourceKind`, `MaterialAdequacyCheck` (method), `SocialCapitalLens`.
- New HTTP endpoints (all prefixed `/v1/commodity-circuits` and proxied to simulation-engine):
  - `POST /v1/commodity-circuits` — open a commodity-circuit with `agent_id`, `value_original_pence`, `value_surplus_pence`, `mode`, `is_first_investment`.
  - `GET /v1/commodity-circuits/{id}` — fetch full state including all partial sales and MP-source links.
  - `GET /v1/commodity-circuits` — list, optional `?agent_id=`, `?mode=`, `?social_lens=true`.
  - `POST /v1/commodity-circuits/{id}/partial-sales` — record a `SuccessivePartialSale` with `quantity`, `realised_pence`, `sold_at`; server computes and stores the `Decomposition` from the circuit's per-pound ratios.
  - `POST /v1/commodity-circuits/{id}/mp-source` — link a `MeansOfProductionSource` with `source_commodity_circuit_id` (nullable), `source_kind`.
  - `POST /v1/commodity-circuits/{id}/close` — close the circuit, producing a `CommodityAugmented` terminal record; validates that `Σ partial sales == Initial.Total` (simple) or `> Initial.Total` (extended).
  - `GET /v1/commodity-circuits/aggregate` — when `?social_lens=true`, aggregates initial and terminal totals across circuits in a date range (preview of the social-capital lens).
- React: add `CommodityCircuit` and related types to `web/src/types.ts`; add a Vol. II Ch. 3 panel at `web/src/chapters/vol2/Ch03CircuitCommodityCapital.tsx` showing
  1. The C'—M'—C…P…C' diagram with the active state highlighted, side-by-side with Ch. 1's and Ch. 2's diagrams so all three lenses on the same circuit are visible together.
  2. A per-pound decomposition widget: enter a quantity in lbs, see the c / v / s breakdown computed from the Spinning Mill ratios (0.744 / 0.100 / 0.156 lbs per lb).
  3. A three-partial-sales calculator pre-loaded with Marx's tabulated subdivisions; the user can edit quantities and see the sum reconcile to the total.
  4. A small "MP sources" graph view that shows the spinning-mill circuit's dependencies on a coal-mine circuit, a machine-maker circuit, and an import (raw cotton).
- Seed migration `NNNNN_v2_ch03_seed.sql`: one `CommodityCircuit` Spinning Mill 1871 with the three `SuccessivePartialSale` rows from Marx's tables (5,535.360 + 744 + 1,160.640 lbs etc.); two stub `MeansOfProductionSource` rows (one `SourceProducerCircuit`, one `SourceImport`). Seed IDs follow the `5eed00000000000000` magic-prefix convention with a `v2-ch03` suffix.

### Explicitly deferred to later chapters

- **The unified treatment of all three circuit-forms** — Vol. II Ch. 4. Ch. 3 names the lens and the Quesnay link; Ch. 4 ties M…M', P…P, and C'…C' into one industrial-capital model.
- **Time of circulation that conditions successive partial sales** — Vol. II Ch. 5 and Ch. 14.
- **Costs of circulation (storage, transport, book-keeping)** that affect partial-sale tranches — Vol. II Ch. 6.
- **Turnover-time and the annual rate of surplus-value** — Vol. II Ch. 7 and Ch. 16.
- **Fixed vs. circulating composition** of the productive capital that constrains how much of C' is itself recurring vs. one-time — Vol. II Ch. 8.
- **Critical historical engagement with Quesnay's Tableau Économique** — Vol. II Ch. 19. Ch. 3 only flags the link.
- **The social-capital reproduction schemes (Department I + Department II)** — Vol. II Ch. 20–21. Ch. 3 only exposes the `SocialCapitalLens` flag and a stub aggregate endpoint; the actual two-department balancing is the keystone of Ch. 20.
- **Foreign trade as a way of resolving material-adequacy gaps** — Marx flags this parenthetically; deferred to a later treatment, since Vol. II abstracts from foreign trade and Vol. III only touches it.
- **Joint-stock and state capital aggregation** under the social-capital lens — Marx notes these contribute to social capital; the simulator's `SocialCapitalLens` accepts them but the distinct ownership-form modelling is deferred to Vol. III.

## Amendments: capital-simulator#600

- **The fork capitalises no more than s (#600):** `MoneyBranching.CapitalisedPence ≤ Initial.SurplusPence`, the same bound as `ValidateTerminal`. What M′ fetched above c + v + s and was not spent as revenue is `PriceTransferPence`: value passed from the buyer, not surplus-value (L-CM2). `ReproductionFundPence + RevenuePence + CapitalisedPence + PriceTransferPence == RealisedPence`.
