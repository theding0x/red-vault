---
volume: 2
chapter: 16
title: The Turnover of Variable Capital
status: proposed
primary_service: simulation-engine
text: "[[16-the-turnover-of-variable-capital]]"
---

## Concepts → types

This is one of the load-bearing chapters of Vol. II. Marx derives the ANNUAL RATE of surplus-value. The per-circuit rate is `s/v`; the annual rate is `n × s / v` where `n` is the number of turnovers per year of the variable capital. Two capitals with the same `s/v` but different `n` have very different annual rates. Marx's canonical contrast: capitalist A (5-week turnover, n = 10) vs capitalist B (50-week turnover, n = 1).

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Variable capital advance | `VariableCapitalAdvance` | type | `valorisation` (new pkg in simulation-engine) | `VariableCapitalAdvanceID`, `IndustrialCapitalID`, `Pence Pence`, `TurnoverPeriodMinutes int64` (= the working period × labour-power purchase cycle), `TurnoversPerYearBasisPoints int64`. |
| Advance identity | `VariableCapitalAdvanceID` | type | `valorisation` | `type VariableCapitalAdvanceID string`; 96-bit hex via `NewVariableCapitalAdvanceID()` (`crypto/rand`). |
| Per-turnover surplus-value rate (Vol. I unit) | `PerCircuitSurplusRate` | type | `valorisation` | `VariableCapitalAdvanceID`, `SurplusPence Pence`, `VariablePence Pence`, `BasisPoints int64` (= 10000 × s / v). The familiar s/v. |
| ANNUAL rate of surplus-value | `AnnualSurplusRate` | type | `valorisation` | `VariableCapitalAdvanceID`, `Period`, `n_BasisPoints int64` (from Ch. 7's TurnoverNumber), `PerCircuitBasisPoints int64`, `AnnualBasisPoints int64` (= n_BasisPoints × PerCircuitBasisPoints / 10000). The central new Vol. II concept. |
| Capitalist A vs capitalist B canonical contrast | `AnnualSurplusRateContrast` | type | `valorisation` | `CapitalAID`, `CapitalBID`, `CapitalAAnnualBasisPoints int64`, `CapitalBAnnualBasisPoints int64`, `RatioBasisPoints int64`. The 5-week vs 50-week pair Marx contrasts in §I. |
| Working-period-bounded variable-capital advance | `WorkingPeriodAdvance` | type | `valorisation` | `VariableCapitalAdvanceID`, `WorkingPeriodID` (Ch. 12), `AdvanceMultiplier int64` (= WorkingPeriod.WorkingDayCount). The variable-capital advance grows linearly with working-period length even when daily outlay is fixed. |
| Turnover of variable capital with reproduction | `VariableCapitalReproduction` | type | `valorisation` | `VariableCapitalAdvanceID`, `YearReferenceMinutes int64`, `TotalVariablePaidAnnualPence Pence` (= advance × n), `TotalSurplusAnnualPence Pence`. The two annual aggregates derived from one advance. |
| The "same advance produces n× the surplus per year" rule | `TurnoverLeverageRule` | rule (documented) | `valorisation` | Stated as an invariant; not a separate type. Reaffirms that the same v can produce drastically different annual surplus depending on n. |
| Asymmetry: working period bounds n but does not bound s/v | (rule) | rule | `valorisation` | Documentation: the working period sets a floor on `TurnoverPeriodMinutes` (and thus a ceiling on `n`), but the per-circuit s/v is determined by Vol. I machinery (labour-process) and is unaffected by turnover. |
| Annual rate store contract | `AnnualSurplusRateStore` | type | `store` (simulation-engine) | Interface: `CreateAdvance` / `RecordPerCircuitRate` / `ComputeAnnualRate` / `RecordContrast` / `ListAnnualRates(industrialCapitalID, period)` |

## Fixtures

- **§I (canonical Capitalist A vs Capitalist B)** *"Capitalist A (5-week turnover, n=10) vs capitalist B (50-week turnover, n=1)."* → Two `VariableCapitalAdvance` fixtures, same per-circuit `PerCircuitSurplusRate`:
  - Capitalist A: `Pence: 50000` (£500), `TurnoverPeriodMinutes: 5 * 7 * 1440 = 50400`, `TurnoversPerYearBasisPoints: 10 * 10000 / 1 = 100000` (n = 10). With `s/v = 100%` (BasisPoints: 10000), `AnnualSurplusRate.AnnualBasisPoints = 10 * 10000 = 100000` → 1000% annual surplus-value rate.
  - Capitalist B: `Pence: 500000` (£5000, ten times larger to keep weekly wage outlay equal — both capitalists hire the same weekly labour), `TurnoverPeriodMinutes: 50 * 7 * 1440 = 504000`, `TurnoversPerYearBasisPoints: 1 * 10000 = 10000` (n = 1). Same `s/v = 100%`. `AnnualBasisPoints = 1 * 10000 = 10000` → 100% annual surplus-value rate.
  - `AnnualSurplusRateContrast{CapitalAAnnualBasisPoints: 100000, CapitalBAnnualBasisPoints: 10000, RatioBasisPoints: 100000}` (Capital A's annual rate is 10× Capital B's despite identical per-circuit rate).

- **§I (the same weekly-labour observation)** Both capitalists hire the same weekly labour and extract the same weekly surplus: the difference is that A's £500 covers only 5 weeks of operations (then it returns to him and he advances it again), whereas B's £5,000 must cover all 50 weeks at once. A's £500 produces £5,000 of annual surplus from £5,000 of total annual variable-capital paid; B's £5,000 produces £5,000 of annual surplus from £5,000 of total annual variable-capital paid. Same total surplus, but A advanced 10× less capital.

- **§II (variable interruption case)** A capitalist whose working period is 5 weeks but who stands idle for 25 weeks of the 50-week year (Ch. 12 `WorkingPeriodInterruption`) effectively has n = 5 instead of n = 10. `AnnualSurplusRate.AnnualBasisPoints` drops from 100000 to 50000 (5 × 10000). Test fixture documents this halving.

- **§III (compound effect: working period × per-circuit rate)** A capitalist whose s/v doubles (Vol. I-style productivity improvement reduces necessary labour) AND whose n doubles (turnover speed-up from Ch. 7) sees a 4× rise in annual surplus. Test fixture: `AnnualBasisPoints = 2 * (n × 10000) * 2 * (s/v × 10000) / 10000`.

- **§ (long-working-period industries)** A locomotive-works (`WorkingPeriod.WorkingDayCount: 84`, n ≈ 4.3) versus a spinning-mill (`WorkingDayCount: 7`, n ≈ 52). Same s/v = 100%, annual rates: ~430% vs ~5200%. The locomotive-works requires 12× the variable-capital advance to extract roughly 1/12 the annual surplus rate. This is the structural reason Marx flags for capital concentration in long-working-period industries.

- **§IV (Marx's spinning-mill calibrated example)** Spinning Mill 1871: variable advance £50, weekly turnover, n = 52. With s/v = 156% (Ch. 1 fixture), `AnnualSurplusRate.AnnualBasisPoints = 52 * 15600 = 811200` → 8112% annual rate of surplus-value. (Compare the per-circuit 156% — the annual rate is two orders of magnitude larger because of the fast turnover.)

## Invariants

- **Annual rate equals n × per-circuit rate:** `AnnualSurplusRate.AnnualBasisPoints == n_BasisPoints * PerCircuitBasisPoints / 10000`. The two factors multiply; doubling either doubles the annual rate. [§I: the central derivation.]

- **Per-circuit rate is determined by the labour-process (Vol. I), not by turnover:** `PerCircuitSurplusRate.BasisPoints` is independent of `TurnoversPerYearBasisPoints` for a given labour-process. Turnover affects ONLY the annual rate; it does not change the rate at which surplus-value is extracted within a single circuit. [§I, the foundational asymmetry that justifies the annual-rate concept.]

- **Same weekly labour means same total annual surplus, regardless of n:** `Σ_year SurplusPence` is determined by the labour-process and the labour-force size, NOT by the variable-capital advance magnitude. A faster-turnover capitalist achieves the same annual surplus with less advanced capital. [§I: the structural insight Marx pulls out.]

- **Working period sets a floor on TurnoverPeriodMinutes:** `VariableCapitalAdvance.TurnoverPeriodMinutes ≥ WorkingPeriod.WorkingDayCount × WorkingPeriod.WorkingDayLengthMinutes`. The variable-capital cannot return to the capitalist faster than the product can be sold. [§: implicit from Ch. 12 / Ch. 16 integration.]

- **`n` is the TurnoverNumber.BasisPoints of the variable-capital component specifically:** for a given `IndustrialCapital`, the `n` used in the annual-rate formula is NOT the aggregate-turnover `n` (from Ch. 9) — it is the turnover of the *variable-capital component* specifically. (For the spinning-mill case where v turns weekly while the steam-engine wears over 20 years, the v-specific n is 52, not the aggregate.) [§III: Marx is careful to distinguish v-turnover from total-turnover.]

- **Interruptions reduce `n` proportionally:** a `WorkingPeriodInterruption` of duration d in a year reduces effective `n` by `n_old × d / year_minutes`. The `AnnualSurplusRate` recomputed after interruption is correspondingly reduced. [§II: implicit from working-period/turnover relation.]

- **Total annual variable-capital paid scales with `n`, not with advance:** `VariableCapitalReproduction.TotalVariablePaidAnnualPence == VariableCapitalAdvance.Pence × TurnoversPerYearBasisPoints / 10000`. A small advance can pay out a large total annual wage bill if `n` is high. [§I, "the £500 covers only 5 weeks of operations" — the £500 advance pays £5,000 of total annual wages.]

- **Total annual surplus equals total annual variable paid (when s/v = 100%):** at `PerCircuitBasisPoints == 10000`, `TotalSurplusAnnualPence == TotalVariablePaidAnnualPence`. Both capitalists A and B in Marx's example produce £5,000 of annual surplus, equal to their £5,000 of annual variable-capital paid. [§I: derivable.]

- **Ratio of annual rates equals ratio of `n` values (when s/v is equal):** `AnnualSurplusRateContrast.RatioBasisPoints == n_A_BasisPoints / n_B_BasisPoints * 10000`. Capitalist A's 10× higher `n` produces a 10× higher annual rate when the per-circuit rates match. [§I: derivable.]

- **Compound effect when both `n` and s/v change:** doubling both `n` and `s/v` quadruples `AnnualSurplusRate.AnnualBasisPoints`. The two factors are multiplicative, not additive. [§III: derivable.]

- **Annual-rate is sensitive to the specific period:** `AnnualSurplusRate.Period` is the calendar reference (typically a year); recomputing the same advance over a different period (e.g., 1857 vs 1858) may yield different annual rates if interruptions or price-revolutions intervened. The persisted rate is for the queried period. [§: implicit.]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — new `internal/valorisation` package, `AnnualSurplusRateStore`, schema migration `NNNNN_v2_ch16_annual_surplus_rate.sql` + seed `NNNNN_v2_ch16_seed.sql`). Reads `TurnoverNumber` (Ch. 7), `WorkingPeriod` (Ch. 12), `CapitalComponent` (Ch. 8) from existing simulation-engine packages.
- New domain types: `VariableCapitalAdvance`, `VariableCapitalAdvanceID`, `PerCircuitSurplusRate`, `AnnualSurplusRate`, `AnnualSurplusRateContrast`, `WorkingPeriodAdvance`, `VariableCapitalReproduction`.
- New HTTP endpoints (all prefixed `/v1/annual-surplus-rates` and proxied to simulation-engine):
  - `POST /v1/variable-capital-advances` — create with `industrial_capital_id`, `pence`, `turnover_period_minutes`.
  - `GET /v1/variable-capital-advances/{id}` — fetch with all derived rates.
  - `POST /v1/variable-capital-advances/{id}/per-circuit-rate` — record `s` and `v`; server computes `BasisPoints`.
  - `POST /v1/variable-capital-advances/{id}/compute-annual-rate?period=` — compute and persist `AnnualSurplusRate`.
  - `GET /v1/annual-surplus-rates` — list, filter `?industrial_capital_id=`, `?period=`.
  - `POST /v1/annual-surplus-rate-contrasts` — create the canonical `AnnualSurplusRateContrast` with two advance IDs.
  - `GET /v1/variable-capital-reproductions/{id}?year_minutes=` — return `TotalVariablePaidAnnualPence` and `TotalSurplusAnnualPence`.
- React: extend `web/src/types.ts`; add a Vol. II Ch. 16 panel at `web/src/chapters/vol2/Ch16TurnoverOfVariableCapital.tsx` showing
  1. The Capitalist A vs Capitalist B contrast as a side-by-side: A (5-week turnover, n=10, advance £500), B (50-week turnover, n=1, advance £5,000). Both produce the same £5,000 annual surplus; both have 100% per-circuit s/v; but A's annual rate is 1000%, B's is 100%.
  2. The compound formula `annual_s = n × (s/v)` rendered live with sliders for both factors; the 2×2 grid shows the quadrupling when both double.
  3. The locomotive-works (n ≈ 4.3) vs spinning-mill (n ≈ 52) industry comparison.
  4. An interruption widget: simulate a Ch. 12 `WorkingPeriodInterruption` and see `AnnualSurplusRate` halve.
  5. The Spinning Mill 1871 calibrated example showing the 156% per-circuit rate becoming 8,112% annual rate.
- Seed migration `NNNNN_v2_ch16_seed.sql`: four `VariableCapitalAdvance` rows (Spinning Mill, Locomotive Works, Capitalist A, Capitalist B); their `PerCircuitSurplusRate` and `AnnualSurplusRate` rows; the one canonical `AnnualSurplusRateContrast`. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch16` suffix.

### Explicitly deferred to later chapters

- **The circulation of surplus-value at the social level** — Vol. II Ch. 17. Ch. 16 is one capitalist; Ch. 17 is the bridge to social-capital reproduction.
- **Reproduction schemes (simple and extended) consuming the total annual surplus** — Vol. II Ch. 20–21. The `TotalSurplusAnnualPence` from Ch. 16 is what the reproduction schemes redistribute across Departments I and II.
- **General rate of profit and how it differs from the rate of surplus-value** — Vol. III Part Two. Profit-rate is `s/(c+v)`, not `s/v`; the redistribution to a single average rate is Vol. III.
- **Prices of production and their divergence from values** — Vol. III. Ch. 16 stays within the value-form world.
- **Credit-financed variable-capital advances** — Vol. III. Ch. 16 assumes the capitalist holds the £500 / £5,000 himself.
- **Wage-form variations** (piece-wages, time-wages, payment intervals) — Vol. I Part Six covered the wage forms; Ch. 16 treats wages uniformly.
- **The detailed labour-power reproduction cycle** — Vol. I Ch. 6 / Ch. 23. Ch. 16 uses labour-power as a black-box variable-capital component.
- **Sectoral variation in `n`** (why some industries have inherently higher turnover than others) — flagged but the explanatory work is in earlier chapters (Ch. 12 working-period, Ch. 13 production-time).
- **Crisis-cycle effects on annual rates** — Vol. III crisis theory. Ch. 16 records per-period rates; the multi-period dynamics belong elsewhere.

## Amendments (capital-simulator#598)

In the interruption invariant, d is the whole time interrupted during the year: `n' = n × (year − d) / year` (so halving Capital A's n = 10 takes 25 idle weeks of 50, not one 5-week interruption). The working-period floor is checked when an advance names a `working_period_id`.
