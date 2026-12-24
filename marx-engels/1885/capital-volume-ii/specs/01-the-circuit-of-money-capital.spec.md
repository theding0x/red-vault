---
volume: 2
chapter: 1
title: The Circuit of Money-Capital
status: proposed
primary_service: simulation-engine
text: "[[01-the-circuit-of-money-capital]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| The circuit of money-capital M — C(LP+MP) … P … C′ — M′ | `MoneyCircuit` | type | `circulation` (new pkg in simulation-engine) | Records the three-stage motion of a single capital advance |
| Money-capital circuit identity | `MoneyCircuitID` | type | `circulation` | `type MoneyCircuitID string`; 96-bit hex from `crypto/rand` via `NewMoneyCircuitID()` |
| Phase of the circuit | `CircuitMoment` | type | `circulation` | `type CircuitMoment string`; constants `MomentM`, `MomentMC`, `MomentP`, `MomentCPrime`, `MomentCMPrime`, `MomentMPrime` |
| Money-form of capital (M) | `MoneyAdvance` | type | `circulation` | The opening state: capital-value as universal means of purchase. Holds `Amount Pence`, `AgentID`, `AdvancedAt time.Time` |
| Purchase phase M — C split into M — L and M — MP | `PurchasePhase` | type | `circulation` | Decomposes the advance: `LabourLeg`, `MeansLeg`, and asserts the proportional law |
| Wage leg M — L | `LabourLeg` | field of `PurchasePhase` | `circulation` | `Amount Pence`, `LabourPowerHours int64`; the money paid for the period's labour-power and the total labour-hours it can render |
| Means-of-production leg M — MP | `MeansLeg` | field of `PurchasePhase` | `circulation` | `Amount Pence`, `MeansCapacityHours int64`; `MeansCapacityHours == LabourPowerHours` (the proportional law from §I — symmetric: insufficient means waste labour, excess means starve) |
| Productive form of capital (P) | `ProductiveState` | type | `circulation` | The transient form: labour-power × means of production combined and ready to function. `MoneyCircuitID`, `EnteredAt`, `ConstantPence`, `VariablePence` (= c + v of the advance) |
| Commodity-capital (C′ = C + c) | `CommodityCapital` | type | `circulation` | The exit form from P: completed commodity bearing surplus-value. `MoneyCircuitID`, `CommodityID`, `ValueOriginal Pence` (= C, the carried-over capital-value), `ValueSurplus Pence` (= c, the surplus-value in commodity form), `Total() Pence { return ValueOriginal + ValueSurplus }` |
| Realisation phase C′ — M′ | `Realisation` | type | `circulation` | The sale that closes the circuit. `MoneyCircuitID`, `SoldAt time.Time`, `RealisedPence Pence`, `SurplusRealised() Pence { return RealisedPence - Advance.Amount }` |
| Surplus-value in money-form (m) | `SurplusRealised Pence` | derived | `circulation` | The Δm of M′ − M; positive ⇒ valorisation; zero or negative ⇒ failed realisation |
| Money-form-returned (M′) | `MoneyReturned Pence` | field of `Realisation` | `circulation` | Equal to `RealisedPence`; the closing state, ready to begin another circuit |
| Circuit store contract | `MoneyCircuitStore` | type | `store` (simulation-engine) | Interface: Create / Get / List / TransitionTo(id, moment) / RecordPhase(id, moment, payload) |
| Memory store | `Memory.MoneyCircuits` | field | `store` | `map[MoneyCircuitID]MoneyCircuit` |
| MySQL store | `MySQL` methods | code | `store` | New tables `money_circuits` and `money_circuit_phases`; FK from phases to circuits |

## Fixtures

- **§I** *"If for instance in a spinning-mill the weekly wage of its 50 labourers amounts to £50, £372 must be spent for means of production, if this is the value of the means of production which a weekly labour of 3,000 hours, 1,500 of which are surplus-labour, transforms into yarn."* → `MoneyAdvance{Amount: 42200}` (£422 in pence) splits into `LabourLeg{Amount: 5000, LabourPowerHours: 3000}` and `MeansLeg{Amount: 37200, MeansCapacityHours: 3000}` — the means must accept exactly the labour-hours purchased. (Of those 3,000 labour-hours, 1,500 are necessary and 1,500 surplus — but that split was already settled in Vol. I Ch. 7; Vol. II Ch. 1 treats labour-hours as a single quantity bought.)
- **§I** *"If the means of production at hand were insufficient, the excess labour at the disposal of the purchaser could not be utilised; his right to dispose of it is futile. If there were more means of production than available labour, they would not be saturated with labour, would not be transformed into products."* → `PurchasePhase.Validate()` returns `ErrLabourMeansMismatch` when `MeansLeg.MeansCapacityHours != LabourLeg.LabourPowerHours` (exact match required for full utilisation; a tolerance band is deferred to Ch. 5–6 where circulation time enters).
- **§II** *"The 10,000 lbs. of yarn therefore represent a value of £500."* → Spinning Mill 1871 fixture: a closed circuit with `MoneyAdvance.Amount = 42200`, `ProductiveState{ConstantPence: 37200, VariablePence: 5000}`, output `CommodityCapital{ValueOriginal: 42200, ValueSurplus: 7800}` (= £500 yarn), realisation `Realisation{RealisedPence: 50000}` returning £500 in money-form. Surplus realised = £78. Rate of surplus-value = 78 ÷ 50 = 156 %.
- **§III** *"If he had paid his labourers £64 in wages instead of £50 his surplus-value would only be £64 instead of £78"* → companion fixture Spinning Mill 1871 (parallel), with `VariablePence: 6400`, `ValueSurplus: 6400`, same total yarn value £500. Rate of surplus-value = 100 %. Same commodity-capital total, different internal composition.
- **§III** *"If the capitalist succeeds in selling only 7,440 lbs. at their value of £372, he has replaced only the value of his constant capital."* → Partial realisation cases: a `Realisation` with `RealisedPence = 37200` means `SurplusRealised() = -5000` (constant recovered, variable lost, no valorisation). `RealisedPence = 42200` ⇒ surplus = 0 (break-even). Only `RealisedPence ≥ 50000` realises the full ΔM.
- **§II** *"Productive capital, in performing its functions, consumes its own component parts for the purpose of transforming them into a mass of products of a higher value."* → `MoneyCircuit.AdvanceTransition(MomentMC → MomentP)` consumes the `PurchasePhase` and emits a `ProductiveState` whose `ConstantPence + VariablePence == PurchasePhase.LabourLeg.Amount + PurchasePhase.MeansLeg.Amount`. The advance's £-magnitude is preserved across the form-change; only the form changes.

## Invariants

- **Form-change preserves magnitude (in M—C and again in P→C′):** `MoneyAdvance.Amount == LabourLeg.Amount + MeansLeg.Amount`, and `MoneyAdvance.Amount == ProductiveState.ConstantPence + ProductiveState.VariablePence`. Marx is explicit at §I: "M is the same capital-value as P, only it has a different mode of existence." [§I, §II]
- **Proportional law of M—L and M—MP:** `PurchasePhase.LabourLeg.LabourPowerHours == PurchasePhase.MeansLeg.MeansCapacityHours`. Means must absorb exactly the labour purchased — insufficient means waste labour, excess means starve. [§I, "If the means of production at hand were insufficient…"]
- **Surplus-value arises only in P:** `CommodityCapital.ValueSurplus > 0` requires a non-empty `ProductiveState` between the `PurchasePhase` and the `CommodityCapital`. A `MoneyCircuit` that transitions M—C → C′ without P returns `ErrNoProductionPhase`. Both purchase and sale phases are value-preserving. [§III]
- **C′ = C + c:** `CommodityCapital.Total() == CommodityCapital.ValueOriginal + CommodityCapital.ValueSurplus`. The commodity-capital carries its capitalist birthmark in its internal composition, not its absolute price. [§III]
- **M′ = M + m closes a valorising circuit:** `Realisation.SurplusRealised() == RealisedPence - MoneyAdvance.Amount`. Positive ⇒ valorising; zero ⇒ simple reproduction; negative ⇒ loss. [§III]
- **Phases are linear and non-skipping:** `MoneyCircuit.Phases` must appear in order M → M-C → P → C′ → C′—M′ → M′. `TransitionTo()` returns `ErrInvalidPhaseTransition` on attempts to skip P or re-enter a completed phase. [§I introduction]
- A sourced purchase sends into P exactly what was advanced: `v` is the wage bill of the named labour-power purchase (with its at/below/above-value reading), `c` is commodity-service's value of the named quantity of means of production, and a value that is not a whole number of pence is refused, not rounded

## Scope

### This chapter builds
- Services: `simulation-engine` (primary — new `internal/circulation` package, new `MoneyCircuitStore`, new HTTP endpoints, schema migration `00027_v2_ch01_money_circuits.sql` + seed `00028_v2_ch01_seed.sql`); `agent-service` (touched — existing `CapitalCircuit` from Vol. I Ch. 4 gets an optional `MoneyCircuitID` link so a Ch. 4 record can point to its Vol. II Ch. 1 phase decomposition without breaking older records).
- New domain types:
  - `MoneyCircuit` — root aggregate, holds `MoneyCircuitID`, `AgentID`, current `CircuitMoment`, timestamps, references to each phase
  - `CircuitMoment` — typed enum naming each of the six moments
  - `MoneyAdvance`, `PurchasePhase` (`LabourLeg`, `MeansLeg`), `ProductiveState`, `CommodityCapital`, `Realisation` — the six phase records
- New HTTP endpoints (all prefixed `/v1/money-circuits` and proxied to simulation-engine):
  - `POST /v1/money-circuits` — open a circuit at moment M with an `agent_id` and `amount`
  - `GET /v1/money-circuits/{id}` — fetch the full circuit including all recorded phases
  - `GET /v1/money-circuits` — list, optionally filter `?agent_id=` or `?moment=`
  - `POST /v1/money-circuits/{id}/purchase` — record the M—C phase: `labour_leg`, `means_leg`; validates the proportional law
  - `POST /v1/money-circuits/{id}/produce` — record the P phase: `constant_pence`, `variable_pence`; magnitude must match the advance
  - `POST /v1/money-circuits/{id}/commodity` — record C′: `commodity_id`, `value_original`, `value_surplus`
  - `POST /v1/money-circuits/{id}/realise` — record C′—M′: `realised_pence`, `sold_at`; computes `SurplusRealised()` and closes the circuit at M′
- React: add `MoneyCircuit` and all six phase types to `web/src/types.ts`; add a Vol. II Ch. 1 panel at `web/src/chapters/vol2/Ch01CircuitMoneyCapital.tsx` showing
  1. A horizontal timeline of the six moments with the active node highlighted
  2. The Spinning Mill 1871 fixture pre-loaded as a click-through demo
  3. A live calculator that takes M, the share of M—L vs M—MP, and the planned surplus-value rate, and projects M′ + surplus realised
- Seed migration `00028_v2_ch01_seed.sql`: two `MoneyCircuit` exemplars from §III — Spinning Mill 1871 at 156% rate (V=£50, S=£78) and Spinning Mill 1871 at 100% rate (V=£64, S=£64). Seed IDs follow the existing `5eed…` magic-prefix convention with a volume-aware suffix; the exact hex layout is settled in the implementation PR (CLAUDE.md's Seeds convention still describes the Vol. I prefix only — extending it to encode volume + chapter is itself a small follow-up to the spec sweep).

### Explicitly deferred to later chapters
- **The circuit of productive capital** P…C′—M′—C…P as the production-form lens — Vol. II Ch. 2.
- **The circuit of commodity-capital** C′—M′—C…P…C′ as the commodity-form lens — Vol. II Ch. 3.
- **The unified treatment of all three circuit-forms** — Vol. II Ch. 4.
- **Time of circulation** (selling time, buying time, capital held in metamorphosis) — Vol. II Ch. 5.
- **Costs of transportation and other circulation costs** — Vol. II Ch. 6.
- **Turnover time and the number of turnovers** — Vol. II Ch. 7+.
- **Fixed vs. circulating capital** — Vol. II Ch. 8 onward.
- **Where surplus-value comes from** — already covered in Vol. I Ch. 7 (labour-process & valorisation). Vol. II Ch. 1 *uses* the result; it does not re-derive it. The `ProductiveState` field simply records the magnitudes; the law that c-prime arises from unpaid surplus-labour is enforced by the existing Vol. I machinery, not re-enforced here.
- **Multi-circuit interaction** (one capitalist's M—C is another's C′—M′) — Vol. II Ch. 18+ (reproduction of total social capital).

## Amendment: capital-simulator#596

- **§I labour-hours.** The fixture's `LabourPowerHours: 3000` cannot be implemented beside §II's figures. 3,000 hours with 1,500 surplus implies s = v, while §II gives s = £78 on v = £50 and £128 of new value. The code keeps the money magnitudes and derives **5,120** hours (£128 at the MELT). Read 5,120 wherever this spec's §I fixture says 3,000.
