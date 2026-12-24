---
volume: 2
chapter: 14
title: The Time of Circulation
status: proposed
primary_service: market-service
text: "[[14-the-time-of-circulation]]"
---

## Concepts → types

Ch. 5 introduced `CirculationTime` with `SellingTimeNanos` and `BuyingTimeNanos` as a structure; this Part-Two chapter deepens it with **spatial** and **communication-lag** components that quantify why selling-time and buying-time differ. Most types extend or specialise Ch. 5; few are net-new.

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Circulation time (the umbrella) | (existing) `CirculationTime` | type | `circulation` (market-service, from Ch. 5) | Ch. 14 does not redefine; it adds richer sub-records. |
| Selling phase with market-distance and communication-lag detail | `SellingPhaseDetailed` | type | `circulation` | Extends Ch. 5's `SellingPhase`: adds `MarketDistanceMeters int64`, `CommunicationLagMinutes int64`, `BuyerSearchMinutes int64`, `BargainingMinutes int64`, `LegalSettlementMinutes int64`. The four sub-spans sum to the existing `SellingPhase.ClosedAt - OpenedAt`. |
| Buying phase with market-distance and communication-lag detail | `BuyingPhaseDetailed` | type | `circulation` | Extends Ch. 5's `BuyingPhase`: adds `MarketDistanceMeters int64`, `CommunicationLagMinutes int64`, `SupplierSearchMinutes int64`, `OrderProcessingMinutes int64`, `LegalSettlementMinutes int64`. |
| Market-distance to communication-lag relation | `DistanceLagRelation` | type | `circulation` | `MarketID string`, `DistanceMeters int64`, `LagMinutesPerKm int64` (median communication lag per km via the dominant medium — postal, telegraph, etc.). Used to seed default `CommunicationLagMinutes` on new phases. |
| Annual rate of surplus-value penalty from long circulation-time | `AnnualSurplusPenalty` | type | `circulation` | Derived: `IndustrialCapitalID`, `Period`, `IdealAnnualRateBasisPoints int64` (zero-circulation-time case), `ActualAnnualRateBasisPoints int64`, `PenaltyBasisPoints int64` (= ideal − actual). Derived from the turnover's own times: `ideal = 10000`, `actual = 10000 × production / (production + circulation)`, half-up; no time of production is an error. |
| Capital set free or tied up by speed-of-circulation change | (existing) `MoneyCapitalSetFree` / `MoneyCapitalTiedUp` | type | `circulation` (Ch. 4) | Ch. 4 already named these for value-revolution events; Ch. 14 reaffirms that a *circulation-speed* change (telegraph, faster ships) likewise triggers them. |
| Spatial-separation of selling vs buying markets, refined | (existing) `MarketSeparation` | type | `circulation` (Ch. 5) | Reaffirmed; Ch. 14 adds the rule that `DistanceLagRelation` rows feed default values for the buying-market vs selling-market lag. |
| Circulation-speed improvement event | `CirculationSpeedImprovement` | type | `circulation` | `MarketID string`, `OldLagMinutesPerKm int64`, `NewLagMinutesPerKm int64`, `Reason CirculationSpeedReason`, `EffectiveAt time.Time`. Historical examples: telegraph (1840s), steamships (1850s), telephone (1880s). |
| Reason for a speed improvement | `CirculationSpeedReason` | type | `circulation` | `type CirculationSpeedReason string`; constants `ReasonTelegraph`, `ReasonSteamship`, `ReasonTelephone`, `ReasonRailway`, `ReasonOther`. |
| Detailed-circulation-time store contract | `CirculationTimeStoreV2` | type | `store` (market-service, extending Ch. 5 store) | Interface: `UpgradeSellingPhase(detail)` / `UpgradeBuyingPhase(detail)` / `SetDistanceLagRelation` / `RecordSpeedImprovement` |

## Fixtures

- **§ (England–India shipping)** Marx's stock example: a commodity shipped from England to India before steamship/telegraph required ~6 months for buying-time and another ~6 months for selling-time, for a total `CirculationTime` of ~365 days. Test fixture: `SellingPhaseDetailed{MarketDistanceMeters: 12000000, CommunicationLagMinutes: 6*30*1440, BuyerSearchMinutes: 60*1440}` (12,000 km, 6-month lag, 60-day buyer-search).

- **§ (post-1860 telegraph effect)** After the 1865 trans-Atlantic and 1870 India cable, `CommunicationLagMinutes` for England-India correspondence drops from ~6 months to ~1 day. `CirculationSpeedImprovement{OldLagMinutesPerKm: 720 (~6 months per ~12000 km), NewLagMinutesPerKm: 0.12 (~1 day per ~12000 km), Reason: ReasonTelegraph, EffectiveAt: 1870}`. The circulation time collapses by orders of magnitude.

- **§ (selling vs buying asymmetry, refined)** Marx repeats Ch. 5's "C—M is harder than M—C" point and quantifies it with a typical breakdown: of a 30-day `SellingPhaseDetailed`, 5 days are buyer-search, 5 are bargaining, 15 are communication-lag (waiting for orders from distant buyer), 5 are legal settlement. The default fixture for a spinning-mill's domestic selling phase.

- **§ (distance-lag relation)** `DistanceLagRelation{MarketID: "London-Manchester", DistanceMeters: 320000, LagMinutesPerKm: 5}` (~1600 min ≈ 1 day by 1850s rail-post). `DistanceLagRelation{MarketID: "London-Bombay", DistanceMeters: 12000000, LagMinutesPerKm: 720}` (pre-telegraph) and `0.12` (post-telegraph) — same geographic distance, communication lag varies wildly with the medium.

- **§ (capital-tied-up by long circulation)** A spinning-mill with 30-day selling-time has 30/365 ≈ 8.2% of its annual production permanently tied up as unsold inventory; a comparable mill with 5-day selling-time has 1.4%. `AnnualSurplusPenalty.PenaltyBasisPoints` reflects this directly (the "ideal n" is the zero-CT case).

- **§ (Marx on the railway-as-circulation-speed-improver)** Railways count as a `CirculationSpeedImprovement{Reason: ReasonRailway}` for buying-phase logistics even though the railway is also a transport-leg producer (Ch. 6). The two effects are distinct: railway lowers `LagMinutesPerKm` for the buying-phase AND adds value as a transport-leg.

## Invariants

- **Selling-time and buying-time sub-spans sum to the total:** for any `SellingPhaseDetailed`, `BuyerSearchMinutes + BargainingMinutes + CommunicationLagMinutes + LegalSettlementMinutes == (ClosedAt - OpenedAt) in minutes`. Symmetric invariant for `BuyingPhaseDetailed`. [§: implicit decomposition.]

- **Communication-lag is bounded above by distance × LagMinutesPerKm:** `CommunicationLagMinutes ≤ DistanceLagRelation.LagMinutesPerKm × MarketDistanceMeters / 1000`. A row violating this returns `ErrLagExceedsMaximum`. [§, "C — M and M — C may be separate not only in time but also in space" — and the spatial separation is bounded by the available communication speed.]

- **Speed-improvement events shrink circulation-time symmetrically for both phases:** a `CirculationSpeedImprovement{NewLagMinutesPerKm: x}` applied at time t reduces both `SellingPhaseDetailed.CommunicationLagMinutes` and `BuyingPhaseDetailed.CommunicationLagMinutes` for phases opened after t, in the same `MarketID`. [§, "Improvements in shipbuilding cuts the turnover time of capital invested in shipping" — Marx treats the improvement as symmetric.]

- **Circulation-speed change frees or ties up money-capital:** a `CirculationSpeedImprovement` that reduces `LagMinutesPerKm` emits a `MoneyCapitalSetFree` event of magnitude proportional to the released inventory; a degradation (e.g., telegraph-cable break, war disrupting shipping) emits a `MoneyCapitalTiedUp` event. [§, restating Ch. 4 invariant in the circulation-speed context.]

- **Annual-surplus penalty is non-negative:** `AnnualSurplusPenalty.PenaltyBasisPoints ≥ 0` always; the ideal case is zero circulation-time and any positive circulation-time gives `IdealAnnualRateBasisPoints ≥ ActualAnnualRateBasisPoints`. The exact magnitude is computed by Ch. 16. [§, "A capital's time of circulation therefore limits, generally speaking, its time of production" — the penalty is the quantification.]

- **Spatial separation between selling and buying markets does NOT change the total-circulation-time formula:** `MarketSeparation` may set `SellingMarketID != BuyingMarketID`, and `DistanceLagRelation` may differ for the two, but `CirculationTime.TotalNanos() == SellingTimeNanos + BuyingTimeNanos` still holds. [§, restating Ch. 5 invariant.]

- **Distance-lag relations are per-market and time-bound:** a `DistanceLagRelation` row applies only between its `EffectiveAt` (implicit at insertion) and the next `CirculationSpeedImprovement` for the same `MarketID`. Historical lag values are preserved (not overwritten) for backward queries. [§: implicit from speed-improvement semantics.]

- **Detailed phase upgrades are non-destructive of Ch. 5 totals:** `UpgradeSellingPhase(detail)` adds the sub-span breakdown but does NOT alter `SellingPhase.OpenedAt`, `ClosedAt`, or `Outcome`. The Ch. 5 totals are the source of truth for cross-volume queries; the Ch. 14 detail is for diagnosis. [§: implicit from the "Ch. 5 introduced, Ch. 14 deepens" pattern.]

## Scope

### This chapter builds

- Services: `market-service` (primary — extends `internal/circulation` with the detailed phase records and the speed-improvement events; small schema migration `NNNNN_v2_ch14_circulation_time_v2.sql` + seed `NNNNN_v2_ch14_seed.sql`). No new service touched.
- New domain types: `SellingPhaseDetailed`, `BuyingPhaseDetailed`, `DistanceLagRelation`, `AnnualSurplusPenalty`, `CirculationSpeedImprovement`, `CirculationSpeedReason`.
- New HTTP endpoints (all extending `/v1/turnover-time` or new `/v1/circulation-speed`):
  - `POST /v1/turnover-time/{id}/selling-phase/{phaseId}/detail` — upgrade a Ch. 5 `SellingPhase` with sub-span breakdown.
  - `POST /v1/turnover-time/{id}/buying-phase/{phaseId}/detail` — same for buying phases.
  - `POST /v1/distance-lag` — register a `DistanceLagRelation` for a market pair.
  - `POST /v1/circulation-speed-improvements` — register a `CirculationSpeedImprovement` event.
  - `GET /v1/turnover-time/{id}/annual-surplus-penalty?period=` — return the `AnnualSurplusPenalty` for the period.
- React: extend `web/src/types.ts`; add a Vol. II Ch. 14 panel at `web/src/chapters/vol2/Ch14TimeOfCirculation.tsx` showing
  1. The England–India fixture with a before-telegraph / after-telegraph slider that flips the `LagMinutesPerKm` value and shows the circulation-time collapse.
  2. A breakdown widget for a typical 30-day `SellingPhaseDetailed`: buyer-search (5 days), bargaining (5), communication-lag (15), legal settlement (5).
  3. A "speed improvement" timeline showing the four canonical improvements (telegraph 1840s, steamship 1850s, telephone 1880s, railway 1830s) with the resulting `LagMinutesPerKm` curve.
  4. A live `AnnualSurplusPenalty` calculator: tweak the circulation-time, see the penalty in basis-points against the zero-CT ideal.
- Seed migration `NNNNN_v2_ch14_seed.sql`: two `SellingPhaseDetailed` rows (pre- and post-telegraph England-India); three `DistanceLagRelation` rows (London-Manchester, London-Bombay-pre-telegraph, London-Bombay-post-telegraph); four `CirculationSpeedImprovement` rows (railway, steamship, telegraph, telephone); the England–India turnover records its one circuit (4 + 4 months) with an illustrative 240 days of production, and the 1870 telegraph phase sits on a turnover of its own. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch14` suffix.

### Explicitly deferred to later chapters

- **Price-shift effects on the value of in-transit / for-sale commodities** — Vol. II Ch. 15. Ch. 14 stays within timing.
- **Annual rate of surplus-value formal calculation** — Vol. II Ch. 16. Ch. 14 reserves `AnnualSurplusPenalty` and the endpoint; the actual `IdealAnnualRateBasisPoints` and `ActualAnnualRateBasisPoints` calculations land in Ch. 16.
- **Insurance against shipping loss / circulation-disruption risk** — Vol. III. Ch. 14 records circulation-speed events but does not price the risk.
- **Merchant's-capital absorption of circulation time** — Vol. III Part Four. The merchant shifts selling-time off the producer's books, but Ch. 14 doesn't model the merchant.
- **Credit-system effects on circulation-time** — Vol. III. Credit allows a commodity to be "sold" before payment, shortening the producer's perceived selling-time.
- **Spatial-economic geography** (why some markets are far, how transport networks evolve) — out of scope. The `DistanceLagRelation` is a flat reference table.
- **Reproduction-scheme implications of circulation-speed differences across Department I vs Department II** — Vol. II Ch. 20–21.
