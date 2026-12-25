---
volume: 2
chapter: 6
title: The Costs of Circulation
status: proposed
primary_service: market-service
text: "[[06-iii-costs-of-transportation]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Cost of circulation (root concept) | `CirculationCost` | type | `costs` (new pkg in market-service) | `CirculationCostID`, `IndustrialCapitalID`, `Kind CirculationCostKind`, `Nature CostNature`, `Pence Pence`, `IncurredAt time.Time`. Kind drives nature: only `CostTransportation` is `NatureValueAdding`. |
| Circulation-cost identity | `CirculationCostID` | type | `costs` | `type CirculationCostID string`; 96-bit hex via `NewCirculationCostID()` (`crypto/rand`). |
| Kind of circulation cost (one of the six) | `CirculationCostKind` | type | `costs` | `type CirculationCostKind string`; constants `CostPurchaseSaleTime`, `CostBookKeeping`, `CostMoneyAsFauxFrais`, `CostSupplyFormation`, `CostCommoditySupply`, `CostTransportation`. The first five are *faux frais*; only `CostTransportation` produces value. |
| Nature of a circulation cost (value-preserving vs value-adding) | `CostNature` | type | `costs` | `type CostNature string`; constants `NatureValuePreserving` (faux frais — deducted from surplus-value), `NatureValueAdding` (added to commodity-value). |
| Circulation agent (wage-labourer in buying/selling/book-keeping) | `CirculationAgent` | type | `costs` | `IndustrialCapitalID`, `AgentID`, `Role CirculationAgentRole`, `WageRatePence Pence`, `LabourMinutesNecessary int64`, `LabourMinutesSurplus int64`. Neither necessary nor surplus labour creates value — see invariants. |
| Role of a circulation agent | `CirculationAgentRole` | type | `costs` | `type CirculationAgentRole string`; constants `RoleBuyer`, `RoleSeller`, `RoleBookKeeper`, `RoleCashier`, `RoleStorekeeper`. |
| Money-as-faux-frais (gold/silver mass tied up in circulation) | `MoneyAsFauxFrais` | type | `costs` | `IndustrialCapitalID` (or system-wide aggregate), `Pence`, `AnnualReplacementPence Pence`. Represents the wearing-down of metal-money that the society must continually replace from social labour. |
| Commodity-supply (stock held in commodity-form) | `CommoditySupply` | type | `costs` | `IndustrialCapitalID`, `CommodityID`, `Pence`, `HeldSince time.Time`, `IsVoluntary bool`. Voluntary = held as buffer for steady sale; involuntary = produced but cannot be sold (stagnation). |
| Storage cost of a supply | `StorageCost` | type | `costs` | `CommoditySupplyID`, `BuildingPence Pence`, `LabourPence Pence`, `PreservationLabourPence Pence`. The `PreservationLabourPence` portion — labour that fights the deterioration of the substance of the product — may be admitted as value-adding in special cases; the building and pure-storage labour are faux frais. |
| Modes of supply-deterioration cost | `SupplyDeteriorationKind` | type | `costs` | `type SupplyDeteriorationKind string`; constants `DeteriorationQuantitative` (mass loss), `DeteriorationQualitative` (spoilage), `DeteriorationLabour` (preservation outlay). |
| Transport leg (real spatial movement of a commodity) | `TransportLeg` | type | `costs` | `CommodityID`, `Quantity int64`, `OriginID string`, `DestinationID string`, `DistanceMeters int64`, `WeightGrams int64`, `VolumeCubicMillimeters int64`, `LabourCostPence Pence`, `MeansOfTransportPence Pence` (value transferred from wear of transport-MP), `SurplusPence Pence`. |
| Value added by a transport leg | `TransportValue` | type | `costs` | Method on `TransportLeg`: `AddedValue() Pence { return LabourCostPence + MeansOfTransportPence + SurplusPence }`. This value DOES enter the commodity's value (unlike the other five cost kinds). |
| Transport tariff (rate model) | `TransportTariff` | type | `costs` | `CommodityID`, `BasePencePerTonMile Pence`, `FragilityMultiplierBasisPoints int64`, `BreakageRiskMultiplierBasisPoints int64`. Used by `TransportLeg.AddedValue()` for pricing. |
| Circulation-cost store contract | `CirculationCostStore` | type | `store` (market-service) | Interface: `Create` / `Get` / `List` / `RecordAgent` / `RecordCommoditySupply` / `RecordStorageCost` / `RecordTransportLeg` / `SetTransportTariff` / `AggregateForCapital(industrialCapitalID, period)` |

## Fixtures

- **§I (a)** *"He may receive daily the value of the product of eight working-hours, yet functions ten. But the two hours of surplus-labour he performs do not produce value anymore than his eight hours of necessary labour"* → `CirculationAgent{Role: RoleSeller, WageRatePence: <equiv 8h>, LabourMinutesNecessary: 480, LabourMinutesSurplus: 120}`. Both the 480 necessary and the 120 surplus minutes are recorded but neither is added to `CommodityValue`. The 120 surplus minutes reduce the capitalist's circulation-cost burden — they are a *deduction from the deduction* — but they create no new value for society.

- **§I (b)** *"Apart from the actual buying and selling, labour-time is expended on book-keeping, which besides absorbs materialised labour such as pens, ink, paper, desks, office paraphernalia."* → `CirculationCost{Kind: CostBookKeeping, Pence: <labour + materials>, Nature: NatureValuePreserving}`. Test fixture: a Spinning Mill 1871 book-keeper at 1,000 pence/week + 200 pence/week of stationery = 1,200 pence/week deduction.

- **§I (c)** *"Gold and silver as money-commodities mean circulation costs to society which arise solely out of the social form of production."* → `MoneyAsFauxFrais{Pence: <gold reserve magnitude>, AnnualReplacementPence: <wear-replacement>}`. Test fixture: a national gold-reserve of 1,000,000 pence with 1% annual wear ⇒ 10,000 pence/year of social labour devoted purely to replacement.

- **§II (b)** *"a continual extension of the circle of buyers is counted upon. … the part which stagnates while the rest is fluent decreases steadily, just as the size of the supply itself decreases until it is all sold."* → Voluntary commodity-supply fixture: `CommoditySupply{Pence: 100000, IsVoluntary: true}` held over a sale cycle; `StorageCost{BuildingPence: 500, LabourPence: 300, PreservationLabourPence: 200}`. Involuntary fixture (stagnation): `CommoditySupply{Pence: 100000, IsVoluntary: false}`; storage costs are identical but are pure loss because the sale isn't materialising.

- **§II (a)** *"The costs of supply formation consist: 1) of a quantitative diminution of the mass of the products (for instance in the case of a flour supply); 2) of a deterioration of quality; 3) of the materialised and living labour required for the preservation of the supply."* → Three `StorageCost` sub-entries per supply, tagged by `SupplyDeteriorationKind` so the dashboard can break down the deduction into Marx's three buckets.

- **§III (Birmingham carriage)** *"Glass, which was formerly worth £11 per crate, is now worth only £2 since the improvements which have taken place in manufactures, and since the abolition of the duty; but the rate for carriage is the same as it was formerly, and higher than it was previously, when carried by canal. Formerly … glass and glass wares for the plumbers' trade carried at about 10 s. per ton, within 50 miles of Birmingham. At the present time, the rate to cover risk of breakage is three times that amount."* → `TransportTariff{CommodityID: glass, BasePencePerTonMile: <derived from 10s/ton/50mi = 120d per ton over 50mi ⇒ 2.4d/ton-mile = 240 decapence/ton-mile>, BreakageRiskMultiplierBasisPoints: 30000}` (3×). Two test fixtures: one Birmingham glass `TransportLeg` at the historic 10s/ton rate, one modern `TransportLeg` at 30s/ton; their `AddedValue()` differs by 3×, while the underlying commodity-value (£2/crate) is the same — illustrating the inverse-value relation Marx flags.

- **§III** *"The absolute magnitude of the value which transportation adds to the commodities stands in inverse proportion to the productive power of the transport industry and in direct proportion to the distance traveled"* → `TransportValue` invariant test: for a fixed productivity, doubling `DistanceMeters` doubles `AddedValue()`; for a fixed distance, doubling productivity (modelled as halving `BasePencePerTonMile`) halves `AddedValue()`.

## Invariants

- **The five faux-frais cost kinds do NOT add to commodity-value:** for any `CirculationCost` with `Nature == NatureValuePreserving` (i.e., `Kind ∈ { CostPurchaseSaleTime, CostBookKeeping, CostMoneyAsFauxFrais, CostSupplyFormation, CostCommoditySupply }`), it is deducted from `IndustrialCapital.SurplusValuePence` and does NOT appear in the commodity's `CommodityCapital.Total()`. [§intro of III, "all costs of circulation, which arise only from changes in the forms of commodities do not add to their value"]

- **Transportation alone adds value among circulation costs:** for any `CirculationCost` with `Kind == CostTransportation`, `Nature == NatureValueAdding` and the cost's `Pence` is added to the transported commodity's value (specifically to `CommodityCapital.ValueOriginal`, not to `ValueSurplus` directly). The `SurplusPence` portion of the `TransportLeg` is what the transport-capitalist appropriates as surplus from transport-labour. [§III, "The productive capital invested in this industry imparts value to the transported products, partly by transferring value from the means of transportation, partly by adding value through the labour performed in transport."]

- **Circulation-agent labour creates no value, regardless of necessary/surplus split:** for any `CirculationAgent`, `LabourMinutesNecessary + LabourMinutesSurplus` contributes zero to `CommodityCapital.Total()`. `WageRatePence` is the whole wage paid for the day: it is the value of the necessary hours and buys necessary and surplus minutes alike, so surplus-labour shortens the circulation time the capitalist pays for without any further fraction being taken off the wage. [§I (a), "in the first place, looking at it from the standpoint of society, labour-power is used up now as before for ten hours in a mere function of circulation. It cannot be used for anything else"]

- **Voluntary and involuntary commodity-supply incur the same storage cost but have opposite economic meaning:** for two `CommoditySupply` rows with identical `Pence` and `StorageCost`, the `IsVoluntary == true` case yields `Nature == NatureValuePreserving` (a normal faux frais of circulation, accepted), the `IsVoluntary == false` case ALSO yields `Nature == NatureValuePreserving` but additionally fires a `StagnationEvent` referencing Ch. 4's `StageBlock`. [§II (a), "Whether the formation of a supply is voluntary or involuntary, that is to say, whether the commodity-producer keeps a supply intentionally or whether his products form a supply in consequence of the sales resistance offered by the conditions of the process of circulation itself cannot effect the matter essentially"]

- **Preservation labour against substance-deterioration is value-preserving, not value-adding:** `StorageCost.PreservationLabourPence` is recorded but does not increase `CommodityCapital.Total()`. (Marx admits exceptions for certain industries; the spec keeps the strict rule and defers exceptions to per-industry follow-ups.) [§II (a), "the increase in the value of commodities caused by them distributes these costs simply pro rata over the different commodities … these costs are as much as ever deductions from the social wealth"]

- **Transport value scales with distance and inversely with productivity:** `TransportLeg.AddedValue()` is monotonic in `DistanceMeters` (fixing all else) and antitonic in the productivity reflected by `TransportTariff.BasePencePerTonMile`. Doubling `DistanceMeters` doubles `AddedValue()`; halving productivity (= doubling `BasePencePerTonMile`) doubles `AddedValue()`. [§III, "The absolute magnitude of the value which transportation adds to the commodities stands in inverse proportion to the productive power of the transport industry and in direct proportion to the distance traveled"]

- **Relative transport-cost share is inversely proportional to commodity value:** the ratio `TransportLeg.AddedValue() / CommodityCapital.ValueOriginal` rises as the underlying commodity cheapens. Test asserts the Birmingham-glass case explicitly: same distance, same tariff, but commodity-value dropping from £11 to £2 means the transport-share roughly quintuples. [§III, "The relative part of the value added to the prices of commodities by the costs of transportation … is … inversely proportional to their value."]

- **Money-as-faux-frais is a system-level deduction independent of any one circuit:** `MoneyAsFauxFrais` records a society-wide cost. An aggregate query `/v1/circulation-costs/system-faux-frais` returns the total tied up in money plus the annual replacement burden. [§I (c), "They are *faux frais* of commodity production in general"]

- **Commodity-supply is the inverse of latent productive capital (Ch. 5):** `CommoditySupply.Pence` corresponds to capital held in `StageCommodity`, where `LatentProductiveCapital.Pence` (Ch. 5) corresponds to capital held as MP-in-readiness. The two together sum to the capital that is *not* currently absorbing labour. [§II (b), "the commodity-supply is nothing but the commodity-form of the product which at a particular level of social production would exist either as a productive supply (latent production fund) or as a consumption-fund (reserve of means of consumption) if it did not exist as a commodity-supply"]
- A transport leg's added value enters the carried quantity: `DeliveredValuePence == OriginValuePence + AddedValue()` when the origin value is known (glass, £11 and £2 a crate). It does not change the value of every product of that kind
- A sale of carried goods names the leg (`Exchange.GiverTransportLegID`): the whole consignment exchanges at `commodity.Value(qty) + AddedValue()`, once. Stock never carried keeps the value of its kind (capital-simulator#597)

## Scope

### This chapter builds

- Services: `market-service` (primary — new `internal/costs` package, `CirculationCostStore`, schema migration `NNNNN_v2_ch06_circulation_costs.sql` + seed `NNNNN_v2_ch06_seed.sql`). Read-only references to `IndustrialCapital` (Ch. 4), `CommodityCircuit` (Ch. 3), and `LatentProductiveCapital` (Ch. 5).
- New domain types: `CirculationCost`, `CirculationCostID`, `CirculationCostKind`, `CostNature`, `CirculationAgent`, `CirculationAgentRole`, `MoneyAsFauxFrais`, `CommoditySupply`, `StorageCost`, `SupplyDeteriorationKind`, `TransportLeg`, `TransportValue` (method), `TransportTariff`.
- New HTTP endpoints (all prefixed `/v1/circulation-costs` and proxied to market-service):
  - `POST /v1/circulation-costs` — record a `CirculationCost` with `industrial_capital_id`, `kind`, `pence`, `incurred_at`.
  - `GET /v1/circulation-costs/{id}` — fetch a single cost record.
  - `GET /v1/circulation-costs` — list, filter by `?industrial_capital_id=`, `?kind=`, `?nature=`.
  - `POST /v1/circulation-agents` — register a `CirculationAgent` with `role`, `wage_rate_pence`, `labour_minutes_necessary`, `labour_minutes_surplus`.
  - `POST /v1/commodity-supplies` — open a `CommoditySupply` with `pence`, `commodity_id`, `is_voluntary`.
  - `POST /v1/commodity-supplies/{id}/storage-cost` — add a `StorageCost` with the three Marx sub-buckets.
  - `POST /v1/transport-tariffs` — define a `TransportTariff` for a commodity.
  - `POST /v1/transport-legs` — record a `TransportLeg`; server computes `AddedValue()` from the tariff and adds it to the linked commodity.
  - `GET /v1/circulation-costs/aggregate?industrial_capital_id=&period=` — total faux-frais deductions for the period (used by Ch. 16's annual-rate corrections).
  - `GET /v1/circulation-costs/system-faux-frais?period=` — society-wide aggregate of `MoneyAsFauxFrais` and other system-level costs.
- React: extend `web/src/types.ts`; add a Vol. II Ch. 6 panel at `web/src/chapters/vol2/Ch06CostsOfCirculation.tsx` showing
  1. A three-column layout: "Genuine Costs of Circulation" (purchase/sale time, book-keeping, money), "Costs of Storage" (supply formation, commodity supply), "Costs of Transportation" — with each cell flagged value-preserving (red) or value-adding (green).
  2. A live calculator for a `TransportLeg`: enter distance, weight, tariff, fragility; see `AddedValue()` and the share-of-commodity-value chart.
  3. The Birmingham-glass historical comparison side by side (£11 vs £2 crate, same carriage rate becoming 3× for breakage risk).
  4. A `CirculationAgent` widget showing the 8/2-hour decomposition with the "social labour devoted to circulation" highlighted as red and the "capitalist's reduction in faux frais" as a separate (smaller) green annotation.
- Seed migration `NNNNN_v2_ch06_seed.sql`: one `CirculationAgent` (Spinning Mill seller, 480 necessary + 120 surplus minutes); one `BookKeepingExpense` (1,000 pence/week labour + 200 pence/week stationery); one `MoneyAsFauxFrais` (system-wide, 1,000,000 pence reserve, 10,000 pence annual replacement); two `CommoditySupply` rows (one voluntary, one involuntary, identical `Pence` and `StorageCost`); two `TransportTariff` rows for Birmingham glass (historic + modern); two `TransportLeg` exemplars. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch06` suffix.

### Explicitly deferred to later chapters

- **The connection between supply formation and stagnation events** — Vol. II Ch. 5 owns `StageBlock`; Ch. 6 links `CommoditySupply{IsVoluntary: false}` to a `StageBlock` but does not re-define the block machinery.
- **Fixed vs circulating components of transport-industry capital** (locomotives, ships as fixed; coal, axle-grease as circulating) — Vol. II Ch. 8.
- **Working period of transport (e.g., a 6-month sea voyage)** — Vol. II Ch. 12.
- **Turnover effects of long-distance transport** — Vol. II Ch. 7 and Ch. 14.
- **Price-change effects on stored supplies** — Vol. II Ch. 15.
- **Annual-rate-of-surplus-value corrections for faux frais** — Vol. II Ch. 16. Ch. 6 provides the `aggregate` endpoint that Ch. 16 consumes.
- **Merchant's capital as a distinct form** (the merchant who relieves the producer of supply-formation costs and earns a margin) — Vol. III Part Four. Ch. 6 explicitly says "we shall not discuss the merchant as a capitalist and merchant's capital until later".
- **Insurance and risk-pooling as faux-frais distribution** — Vol. III. Ch. 6 mentions insurance once but defers the modelling.
- **Credit-system effects on commodity-supply** (the credit-amplified "bulging supply" that masks stagnation) — Vol. III.
- **Money's wear-and-replacement at world-money scale** — partially treated; full world-money is Vol. III Part Five.
- **Distortion of transport-cost classifications by railway companies** (Marx's wry comment on "the railway kings show greater ingenuity in the invention of fantastic species than do botanists and zoologists") — left as a historical note in the React panel; no code modelling.

## Amendments: capital-simulator#600

- **s for the circulation deductions (#600):** `GET /v1/circulation-costs/aggregate?surplus_source=circuit` reads s from the capital's own commodity circuit in simulation-engine and converts it from 100 to 240 pence per pound. `surplus_value_pence` remains, stated at 240; the two are exclusive.
