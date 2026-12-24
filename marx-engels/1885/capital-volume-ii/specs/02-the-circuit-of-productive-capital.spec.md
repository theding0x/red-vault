---
volume: 2
chapter: 2
title: The Circuit of Productive Capital
status: proposed
primary_service: simulation-engine
text: "[[02-the-circuit-of-productive-capital]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| The productive-capital circuit P … C'—M'—C … P | `ProductiveCircuit` | type | `circulation` (simulation-engine) | Records the renewal of P: production read as REPRODUCTION. Starts and ends in P; circulation is the connecting link between two functionings of productive capital. |
| Productive-circuit identity | `ProductiveCircuitID` | type | `circulation` | `type ProductiveCircuitID string`; 96-bit hex via `NewProductiveCircuitID()` (`crypto/rand`) |
| Mode of reproduction | `ReproductionMode` | type | `circulation` | `type ReproductionMode string`; constants `ReproductionSimple`, `ReproductionExtended`, `ReproductionMixed` (mixed = partial capitalisation) |
| Capitalist's revenue circulation c—m—c | `RevenueCircuit` | type | `circulation` | The c—m—c of personal consumption that splits off from C'—M' once C' is sold. Holds `ProductiveCircuitID`, `Amount Pence`, `SpentAt time.Time`. Falls OUTSIDE the capital circuit. |
| Latent / hoarded money-capital (m awaiting capitalisation) | `LatentMoneyCapital` | type | `circulation` | The m that has accumulated but not yet reached the technical-minimum increment. `ProductiveCircuitID`, `Accumulated Pence`, `Threshold Pence`, `IsArmed() bool { return Accumulated >= Threshold }` |
| Minimum capitalisation increment (technical proportions of P) | `MinCapitalisationIncrement Pence` | field of `ProductiveCircuit` | `circulation` | The threshold below which m cannot enter the circuit as additional MP+L — "generally calculated to be £1 per newly installed spindle". |
| Capitalisation step (m → additional money-capital) | `CapitalisationStep` | type | `circulation` | The moment a hoard crosses the threshold and is injected. `ProductiveCircuitID`, `AmountInjected Pence`, `DeltaConstantPence Pence`, `DeltaVariablePence Pence`, `OccurredAt time.Time` |
| Reserve fund | `ReserveFund` | type | `circulation` | A part of the accumulation-fund (NOT of active money-capital) held to absorb circulation disturbances. `ProductiveCircuitID`, `Balance Pence` |
| Reserve draw (m used to cover delayed C'—M' or price rise in MP) | `ReserveDraw` | type | `circulation` | `ProductiveCircuitID`, `DrawnPence Pence`, `Reason ReserveDrawReason`, `OccurredAt time.Time` |
| Reason a reserve was drawn | `ReserveDrawReason` | type | `circulation` | `type ReserveDrawReason string`; constants `ReserveDrawDelayedRealisation`, `ReserveDrawPriceRiseInMP` |
| Productive-circuit store contract | `ProductiveCircuitStore` | type | `store` (simulation-engine) | Interface: `Create` / `Get` / `List` / `RecordRevenue` / `Accumulate` / `Capitalise(id, amount, dc, dv)` / `DepositReserve` / `WithdrawReserve(id, amount, reason)` |
| Memory store | `Memory.ProductiveCircuits` | field | `store` | `map[ProductiveCircuitID]ProductiveCircuit` |
| MySQL store | `MySQL` methods | code | `store` | New tables `productive_circuits`, `latent_money_capital`, `capitalisation_steps`, `reserve_funds`, `reserve_draws`; FKs to `productive_circuits.id` |

## Fixtures

- **§I** *"In our illustration we had a commodity-capital C' of 10,000 lbs. of yarn, valued at £500; £422 of this represent the value of the productive capital and continue, as the money-form of 8,440 lbs. of yarn, the capital circulation begun by C', while the surplus value of £78, the money-form of 1,560 lbs. of yarn, the excess of the commodity-product, leaves this circulation and describes a separate course within the general circulation of commodities."* → Spinning Mill 1871, simple-reproduction case: `ProductiveCircuit{ConstantPence: 37200, VariablePence: 5000, Mode: ReproductionSimple}`, output `CommodityCapital{ValueOriginal: 42200, ValueSurplus: 7800}`. The £78 surplus exits as `RevenueCircuit{Amount: 7800}`; the second circuit opens at the same £422 magnitude. (Same numeric fixture as Ch. 1, viewed from the producer's lens.)

- **§II** *"The second circuit begins in our case with a money-capital of £500, instead of £422, as in the first circuit. The money-capital, which opens the circuit, is £78 larger than before."* → Spinning Mill 1871, extended-reproduction case: same starting `ProductiveCircuit{ConstantPence: 37200, VariablePence: 5000}`; a `CapitalisationStep{AmountInjected: 7800}` is recorded; the second circuit opens with `ConstantPence + VariablePence == 50000`. Marx leaves the Δc / Δv split unspecified at this stage; the spec accepts whatever split the caller provides and validates `DeltaConstantPence + DeltaVariablePence == AmountInjected`.

- **§III** *"the surplus-value must therefore have reached a considerable figure (generally calculated to be £1 per newly installed spindle)."* → `MinCapitalisationIncrement` is a per-circuit configurable threshold. Test fixture: `MinCapitalisationIncrement: 100` (£1 = 100 pence per spindle). Accumulation of m below 100 pence stays in `LatentMoneyCapital`; at 100 pence (one spindle) `LatentMoneyCapital.IsArmed()` flips true and the next tick may call `Capitalise()`.

- **§III** *"the owner of a spinning-mill cannot increase the number of his spindles without at the same time purchasing a corresponding number of carders and roving frames, apart from the increased expenditure for cotton and wages which such an expansion of his business demands."* → The technical-proportions constraint: `Capitalise(id, amount, dc, dv)` returns `ErrIndivisibleProductionElement` when `0 < amount < MinCapitalisationIncrement`. Capitalisation is all-or-none at the spindle granularity.

- **§IV** *"in our illustration M is equal to £422, M' to £500. If a part of the capital of £422 exists as a fund of means of payment and purchase, as a money reserve, it is intended … that it should enter wholly into the circuit. … The reserve fund however is a part of the £78 of surplus-value."* → Reserve-fund fixture: a circuit with `MoneyAdvance: 42200` (active capital) and `ReserveFund.Balance: 7800` (drawn from accumulation of m). A delayed realisation triggers `WithdrawReserve(id, 5000, ReserveDrawDelayedRealisation)`; reserve drops to 2800, active capital continues unaffected. The reserve draw must NOT come from the £422 active money-capital.

- **§III** *"so long as it remains in the condition of a hoard it does not function as capital, does not take part in the process of creating surplus-value"* → A `ProductiveCircuit` with `LatentMoneyCapital.Accumulated > 0` does not raise its computed surplus-value rate. Latent capital is excluded from the active `MoneyAdvance` magnitude used by Ch. 16's annual-rate computation.

## Invariants

- **Simple reproduction preserves magnitude:** for any `ProductiveCircuit` with `Mode == ReproductionSimple`, the productive capital opening circuit n+1 equals the productive capital opening circuit n; the surplus m exits the circuit entirely via `RevenueCircuit`. [§I, "the entire surplus-value enters into the individual consumption of the capitalist"]

- **Extended reproduction grows the magnitude by the capitalised m:** `Pₙ₊₁.Constant + Pₙ₊₁.Variable == Pₙ.Constant + Pₙ.Variable + CapitalisationStep.AmountInjected`. [§II, "the second circuit begins … with a money-capital of £500, instead of £422 … £78 larger than before"]

- **Capitalisation conserves value:** `CapitalisationStep.AmountInjected == DeltaConstantPence + DeltaVariablePence`. The Δc / Δv proportional-validation against the existing organic composition is deferred to Vol. II Ch. 8 — Ch. 2 only enforces value conservation. [§II, value conservation]

- **m below the minimum-capitalisation increment cannot enter the circuit:** `Capitalise(id, amount, dc, dv)` returns `ErrIndivisibleProductionElement` when `0 < amount < ProductiveCircuit.MinCapitalisationIncrement`. Until the hoard reaches the threshold, m persists as `LatentMoneyCapital` outside the circuit. [§III, "the surplus-value must therefore have reached a considerable figure (generally calculated to be £1 per newly installed spindle)"]

- **Latent money-capital does NOT function as capital:** `LatentMoneyCapital.Accumulated` does not appear in any valorisation metric (surplus-value rate, annual rate). It earns nothing while hoarded. [§III, "so long as it remains in the condition of a hoard it does not function as capital, does not take part in the process of creating surplus-value"]

- **Reserve draws are sourced from the accumulation-fund, not from active money-capital:** `WithdrawReserve(id, amount, reason)` debits `ReserveFund.Balance` (funded from m), never `MoneyAdvance.Amount`. A draw exceeding `ReserveFund.Balance` returns `ErrInsufficientReserve`. [§IV, "The reserve fund however is a part of the £78 of surplus-value"]

- **C' must realise in full for the circuit to complete normally:** a `ProductiveCircuit` whose `Realisation.RealisedPence < CommodityCapital.Total()` returns `ErrPartialRealisation` and does NOT advance to the next P. Restated here because Ch. 2 grounds it in the reproductive-process lens. [§I, "C' must be sold at its value and in its entirety"]

- **Value-relations among MP elements must hold across a circuit for the form P…P to be normal:** if MP-element values shift mid-circuit, the spec returns `ErrValueRelationShift` when `StrictMode` is set. The chapter names the case and reserves the error type; the validation logic itself lands in Vol. II Ch. 15. [§I, "the value of the means of production vary … this change in the value of the elements of production will be discussed later on"]

- **The revenue circuit is outside the capital circuit:** `RevenueCircuit` rows do not contribute to `ProductiveCircuit.ConstantPence` or `VariablePence` on the next circuit opening, even though they are recorded with a `ProductiveCircuitID` for audit. [§I, "c — m — c falls, on the contrary, outside of this circuit, being a separate act in the general circulation of commodities"]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extends the `internal/circulation` package introduced in Ch. 1 with `ProductiveCircuit` and the reproduction / hoarding / reserve types; new schema migration `NNNNN_v2_ch02_productive_circuits.sql` + seed `NNNNN_v2_ch02_seed.sql`). No other service is touched in Ch. 2.
- New domain types: `ProductiveCircuit`, `ProductiveCircuitID`, `ReproductionMode`, `RevenueCircuit`, `LatentMoneyCapital`, `CapitalisationStep`, `ReserveFund`, `ReserveDraw`, `ReserveDrawReason`.
- New HTTP endpoints (all prefixed `/v1/productive-circuits` and proxied to simulation-engine):
  - `POST /v1/productive-circuits` — open a productive-circuit with `agent_id`, `constant_pence`, `variable_pence`, `mode` (`simple` | `extended` | `mixed`), `min_capitalisation_increment_pence`.
  - `GET /v1/productive-circuits/{id}` — fetch full state including latent capital, reserve fund, capitalisation steps, reserve draws.
  - `GET /v1/productive-circuits` — list, optional `?agent_id=` or `?mode=`.
  - `POST /v1/productive-circuits/{id}/revenue` — record a `RevenueCircuit` with `amount`, `spent_at`.
  - `POST /v1/productive-circuits/{id}/accumulate` — add `amount` to `LatentMoneyCapital`; returns new balance and `is_armed`.
  - `POST /v1/productive-circuits/{id}/capitalise` — inject `amount` (≥ `min_capitalisation_increment_pence`) split into `delta_constant_pence` + `delta_variable_pence`; returns the new productive-capital magnitude.
  - `POST /v1/productive-circuits/{id}/reserve/deposit` — deposit `amount` into `ReserveFund` from accumulated m.
  - `POST /v1/productive-circuits/{id}/reserve/draw` — withdraw `amount` with `reason` (`delayed_realisation` | `price_rise_in_mp`).
- React: add `ProductiveCircuit` and related phase types to `web/src/types.ts`; add a Vol. II Ch. 2 panel at `web/src/chapters/vol2/Ch02CircuitProductiveCapital.tsx` showing
  1. The P → C'—M'—C → P diagram with the active state highlighted, side-by-side with Ch. 1's M—C…P…C'—M' diagram so the two lenses on the same circuit are visible together.
  2. A toggle between simple-reproduction (P…P) and extended-reproduction (P…P') views, with side-by-side balance-sheets at the start of circuit n and n+1.
  3. A "latent capital" gauge showing m accumulating toward `MinCapitalisationIncrement`, with the threshold drawn as a horizontal line; the bar turns green once `IsArmed`.
  4. A "reserve fund" panel with current balance and a history of draws annotated by reason.
- Seed migration `NNNNN_v2_ch02_seed.sql`: two `ProductiveCircuit` exemplars — Spinning Mill 1871 simple-reproduction (P=£422, m=£78 spent as revenue) and Spinning Mill 1871 extended-reproduction (P=£422 → P'=£500 after a `CapitalisationStep{AmountInjected: 7800}`). Seed IDs follow the `5eed00000000000000` magic-prefix convention with a `v2-ch02` suffix; the exact hex layout follows whatever the Ch. 1 PR settled on for the volume-aware variant.

### Explicitly deferred to later chapters

- **The commodity-capital circuit C'…C'** as the third lens — Vol. II Ch. 3.
- **The unified treatment of all three circuit-forms** — Vol. II Ch. 4.
- **Time of circulation** that quantifies how long m must hoard before realisation — Vol. II Ch. 5 and Ch. 14.
- **Turnover-time bookkeeping and the annual rate of surplus-value** — Vol. II Ch. 7 and Ch. 16. Latent money-capital's *non*-contribution to the annual rate is asserted here but the rate itself isn't computed until Ch. 16.
- **The fixed vs. circulating composition** of the productive capital that constrains the Δc / Δv proportional split on capitalisation — Vol. II Ch. 8.
- **Value-relation shifts inside the circuit** (price changes of MP, L, or output mid-turnover) — Vol. II Ch. 15. Ch. 2 names `ErrValueRelationShift` and reserves it; the validation logic lands in Ch. 15.
- **Where the additional MP and L come from at the social level** when many capitals capitalise simultaneously — Vol. II Ch. 20–21 (reproduction schemes).
- **Interest-bearing or credit-form holdings of latent capital** (bank deposits, bills of exchange, securities) — Vol. III. Ch. 2 only models the actual-hoard form; §III flags the other forms but defers them.
- **The reproduction of the labour-force** that makes `M—L` a draft on future labour — Marx flags this at §I but defers to Vol. II Part Three.

## Amendments (capital-simulator#598)

Revenue, hoard (including what is later capitalised) and reserve (including what is later drawn) are all parts of the s of the circuit's C′ and together cannot exceed it. None can be claimed before C′ is recorded (`ErrNoCommodityCapital`); an excess is `ErrSurplusExceeded`. Since a circuit holds one C′, it is recorded before any capitalisation.
