---
volume: 2
chapter: 7
title: The Turnover Time and the Number of Turnovers
status: proposed
primary_service: simulation-engine
text: "[[07-the-turnover-time-and-the-number-of-turnovers]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Turnover of capital (a periodically repeated circuit) | `Turnover` | type | `turnover` (new pkg in simulation-engine) | `TurnoverID`, `IndustrialCapitalID`, `Lens CircuitLens`, `TurnoverTimeMinutes int64` (= production-time + circulation-time, in minutes), `Cycles []TurnoverCycleID`. The turnover is *not* one circuit but the periodicity of repeating it. |
| Turnover identity | `TurnoverID` | type | `turnover` | `type TurnoverID string`; 96-bit hex via `NewTurnoverID()` (`crypto/rand`). |
| Turnover cycle (one completed circuit period) | `TurnoverCycle` | type | `turnover` | `TurnoverCycleID`, `TurnoverID`, `StartedAt time.Time`, `EndedAt time.Time`, `AdvancePence Pence`, `ReturnedPence Pence`, `ProductionMinutes int64`, `CirculationMinutes int64`. One row per completed period. |
| Turnover-cycle identity | `TurnoverCycleID` | type | `turnover` | `type TurnoverCycleID string`; 96-bit hex via `NewTurnoverCycleID()`. |
| Number of turnovers per year (n = T/t) | `TurnoverNumber` | type | `turnover` | `TurnoverID`, `YearReferenceMinutes int64` (= T, default 525600 for a 365-day year), `TurnoverTimeMinutes int64` (= t), `BasisPoints int64` (= 10000 × T / t). No `float64`; the ratio is carried as integer basis-points and the numerator/denominator are both kept for exact reconstruction. |
| Lens (Form I vs Form II) used to read the turnover | `CircuitLens` | type | `turnover` | `type CircuitLens string`; constants `LensMoney` (M…M' — for surplus-value-formation analysis), `LensProductive` (P…P — for product-formation analysis), `LensCommodity` (C'…C' — explicitly *not* usable for turnover analysis; `Create` returns `ErrLensNotApplicableForTurnover` for this value). |
| Year (the natural unit for measuring turnovers) | `YearReferenceMinutes` | constant | `turnover` | `const YearReferenceMinutes int64 = 525600` (365 × 24 × 60). The "natural basis" Marx names is that the most important crops of the temperate zone are annual products. |
| Turnover store contract | `TurnoverStore` | type | `store` (simulation-engine) | Interface: `CreateTurnover` / `GetTurnover` / `ListTurnovers` / `RecordCycle` / `RecomputeNumber(turnoverID)` |

## Fixtures

- **§** *"If we designate the year as the unit of measure of the turnover time by T, the time of turnover of a given capital by t, and the number of its turnovers by n, then n = T/t."* → Canonical formula fixture: `TurnoverNumber{YearReferenceMinutes: 525600, TurnoverTimeMinutes: t, BasisPoints: 10000 * 525600 / t}` for any positive `t`.

- **§** *"If, for instance, the time of turnover t is 3 months, then n is equal to 12/3, or 4; capital is turned over four times per year."* → Three-month turnover fixture: `t = 3 * 30 * 24 * 60 = 129600 minutes`; `TurnoverNumber{TurnoverTimeMinutes: 129600, BasisPoints: 10000 * 525600 / 129600 ≈ 40555}` (≈ 4.06 turnovers/year using a 365-day year, or exactly 4 using Marx's implied 12-month / 30-day calendar). The spec uses the 365-day calendar internally and reports the integer-rounded `4` as a derived field for human display.

- **§** *"If t = 18 months, then n = 12/18 = ⅔, or capital completes only two-thirds of its turnover in one year."* → Multi-year turnover fixture: `t = 18 * 30 * 24 * 60 = 777600 minutes`; `TurnoverNumber{TurnoverTimeMinutes: 777600, BasisPoints: 10000 * 525600 / 777600 ≈ 6759}` (≈ ⅔). The "less than 1" case is valid and important — it represents capital with a turnover spanning multiple years (e.g., shipbuilding).

- **§** *"Apart from the individual adventures which may accelerate or shorten the time of turnover of certain capitals, this time differs in the different spheres of investment."* → Test fixture for the spinning-mill (n = 50 turnovers/year, weekly cycles), the locomotive-maker (n = ⅔, 18-month cycle), and the wine-maturer (n = ¼, 4-year cycle). Each is a separate `Turnover` row with the same `Lens` (probably `LensProductive`) but different `TurnoverTimeMinutes`.

- **§** *"The natural basis of this unit is the circumstance that the most important crops of the temperate zone, which is the mother country of capitalist production, are annual products."* → `YearReferenceMinutes` constant is set to 525600 (365 days × 24 × 60). The agricultural-year semantics are documented; a leap-year variant is not modelled (Marx does not require finer-grained calibration).

## Invariants

- **Turnover time decomposes into production and circulation:** for any `Turnover`, `TurnoverTimeMinutes == Σ_cycles (ProductionMinutes + CirculationMinutes) / count(cycles)` (averaged over completed cycles); for a single open cycle, `TurnoverTimeMinutes` is the current best estimate, recomputed by `RecomputeNumber()`. [§intro, "We have seen that the entire time of turnover of a given capital is equal to the sum of its time of circulation and its time of production."]

- **n = T/t exactly, as integer basis-points:** `TurnoverNumber.BasisPoints == 10000 * YearReferenceMinutes / TurnoverTimeMinutes` (integer division). The basis-points field is the source of truth; any float human-display is derived. [§, "n = T/t"]

- **Commodity-capital lens is rejected for turnover analysis:** `Create(Turnover{Lens: LensCommodity, …})` returns `ErrLensNotApplicableForTurnover`. Marx is explicit: Form III "is not to be used in connection with the turnover of capital, which always begins with the advance of capital-value". Form I and Form II are admissible. [§, "But it is not to be used in connection with the turnover of capital"]

- **A turnover cycle closes when the advanced capital-value has returned in its starting form:** `TurnoverCycle.ReturnedPence ≥ AdvancePence` AND the capital is back in its starting functional form. `RecordCycle` returns `ErrCycleNotComplete` if the value falls short, and `ErrCycleNotInStartingForm` if the optional `returned_form` differs from the lens's form (`money` or `productive`). A request that omits `returned_form` is read as returned in the lens's form. [§, "An individual circuit is but a constantly repeated section in the life of a capital"]

- **Lens choice determines analytical use, not the underlying turnover-time:** `Lens == LensMoney` is the analytical view for surplus-value formation (used by Ch. 16); `Lens == LensProductive` is the view for product formation (used by Ch. 9 for aggregate turnover). The `TurnoverTimeMinutes` value is the same regardless of lens. [§, "Of the circuits I and II, the former is of service in a study primarily of the influence of the turnover on the formation of surplus-value and the latter in a study of its influence on the creation of the product."]

- **One capital, one n:** the seeded weekly spinning mill names no `industrial_capital_id`; the Ch. 4 mill of £5,000 turns its circulating part five times a year and is a different example.

- **Year unit is fixed at 525600 minutes:** `YearReferenceMinutes` is a constant, not configurable per turnover. Multi-year turnovers report `BasisPoints < 10000`; sub-year turnovers report `BasisPoints > 10000`. [§, "Just as the working day is the natural unit for measuring the function of labour-power, so the year is the natural unit for measuring the turnovers of functioning capital."]

- **From the capitalist's standpoint, turnover-time is the advance-recovery interval:** `TurnoverTimeMinutes` is the interval between two successive moments at which the capitalist holds the original-form advance. This is the operational definition for any Ch. 16 annual-rate calculation. [§, "From the point of view of the capitalist, the time of turnover of his capital is the time for which he must advance his capital in order to create surplus-value with it and receive it back in its original shape."]
- The year is named by the caller (Ch. 7's 365 days or the 50-week year); a turnover time that is not positive is an error, not `n = 0`

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — new `internal/turnover` package, `TurnoverStore`, schema migration `NNNNN_v2_ch07_turnover.sql` + seed `NNNNN_v2_ch07_seed.sql`). Reads `ProductionTime` and `CirculationTime` (Ch. 5) from market-service via gateway-proxied queries.
- New domain types: `Turnover`, `TurnoverID`, `TurnoverCycle`, `TurnoverCycleID`, `TurnoverNumber`, `CircuitLens`, `YearReferenceMinutes` (constant).
- New HTTP endpoints (all prefixed `/v1/turnovers` and proxied to simulation-engine):
  - `POST /v1/turnovers` — create a `Turnover` with `industrial_capital_id`, `lens`.
  - `GET /v1/turnovers/{id}` — fetch the turnover, the current `TurnoverNumber`, and the most recent cycles.
  - `GET /v1/turnovers` — list, optional `?industrial_capital_id=`, `?lens=`.
  - `POST /v1/turnovers/{id}/cycles` — record a completed `TurnoverCycle` with `started_at`, `ended_at`, `advance_pence`, `returned_pence`, `production_minutes`, `circulation_minutes`. Server validates the close-condition.
  - `POST /v1/turnovers/{id}/recompute-number` — recompute `TurnoverNumber` from the cycles' averages and persist it.
  - `GET /v1/turnovers/{id}/number` — return the current `TurnoverNumber`.
- React: extend `web/src/types.ts`; add a Vol. II Ch. 7 panel at `web/src/chapters/vol2/Ch07TurnoverTime.tsx` showing
  1. The formula `n = T / t` at the top, with sliders for `t` in months and the resulting `n` (basis-points form) recomputed live.
  2. Three pre-loaded fixtures (Spinning Mill n ≈ 50, Locomotive-maker n ≈ ⅔, Wine-maturer n ≈ ¼) as cards.
  3. A lens-toggle (Money vs Productive) that re-labels the same underlying turnover with the appropriate analytical use ("for surplus-value formation" vs "for product formation"); the Commodity lens is greyed-out with a tooltip citing Marx's exclusion.
  4. A cycle-history strip showing each completed `TurnoverCycle` as a coloured bar with its production-time / circulation-time decomposition stacked.
- Seed migration `NNNNN_v2_ch07_seed.sql`: three `Turnover` rows (Spinning Mill, Locomotive-maker, Wine-maturer), each with two or three `TurnoverCycle` exemplars, and the computed `TurnoverNumber` for each. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch07` suffix.

### Explicitly deferred to later chapters

- **Two new forms which accrue to capital from the process of circulation** — Marx flags them at the end of Ch. 7 ("we must investigate two new forms which accrue to capital from the process of circulation and affect the form of its turnover"); these are fixed vs circulating capital, introduced in Vol. II Ch. 8.
- **Aggregate turnover of a mixed (fixed + circulating) capital** — Vol. II Ch. 9.
- **Historical theory of fixed vs circulating capital** — Vol. II Ch. 10 (Physiocrats, Smith) and Ch. 11 (Ricardo).
- **Working period** (the integer-multiple-of-working-days needed for one finished product) — Vol. II Ch. 12. Distinct from `TurnoverTimeMinutes`; a working period sits inside production-time.
- **Production-time and circulation-time, refined** — Vol. II Ch. 13 and Ch. 14. Ch. 7 inherits the Ch. 5 definitions; the refinements deepen them.
- **Effects of price changes mid-turnover** — Vol. II Ch. 15.
- **Turnover of variable capital specifically and the ANNUAL RATE of surplus-value** — Vol. II Ch. 16. Ch. 7 introduces `n` but the formula `annual_s = n × s / v` lands in Ch. 16; that chapter consumes `TurnoverNumber.BasisPoints` directly.
- **Aggregation of individual turnovers into the social-capital reproduction schemes** — Vol. II Ch. 18–21.
- **Calendar refinements** (leap years, working-day calendars, holidays) — not modelled; `YearReferenceMinutes` is fixed at 525600.
