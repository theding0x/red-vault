---
volume: 2
chapter: 20
title: Simple Reproduction
status: proposed
primary_service: simulation-engine
text: "[[20-simple-reproduction]]"
---

## Concepts → types

This is the keystone chapter of Vol. II Part Three. Marx derives the SIMPLE REPRODUCTION scheme of total social capital. Two departments:
- Department I (means of production): produces what other capitals consume as MP
- Department II (articles of consumption): produces what workers and capitalists consume personally

The simple-reproduction equation: **I(v + s) == II(c)**. Department I's variable + surplus (in money) must equal Department II's constant (in commodity-MP form) for the total social capital to reproduce on the same scale.

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Departmental capital block (the c+v+s composition for one department) | `DepartmentalCapital` | type | `reproduction` (simulation-engine, extending Ch. 17–18 pkg) | `DepartmentalCapitalID`, `Department CapitalDepartment` (Ch. 18 enum), `Period`, `ConstantPence Pence` (c), `VariablePence Pence` (v), `SurplusPence Pence` (s), `TotalPence Pence` (= c + v + s). |
| Departmental capital identity | `DepartmentalCapitalID` | type | `reproduction` | `type DepartmentalCapitalID string`; 96-bit hex via `NewDepartmentalCapitalID()`. |
| Simple reproduction scheme (the aggregating root) | `SimpleReproductionScheme` | type | `reproduction` | `SimpleReproductionSchemeID`, `Period`, `DepartmentI DepartmentalCapitalID`, `DepartmentII DepartmentalCapitalID`, `IsBalanced bool` (= `I(v+s) == II(c)` holds). |
| Simple reproduction identity | `SimpleReproductionSchemeID` | type | `reproduction` | `type SimpleReproductionSchemeID string`; 96-bit hex. |
| Inter-department exchange (the flow that closes the circuit) | `InterDepartmentExchange` | type | `reproduction` | `SimpleReproductionSchemeID`, `FromDepartment CapitalDepartment`, `ToDepartment CapitalDepartment`, `Pence Pence`, `WhatFlows ExchangeKind` (`MoneyForGoods` vs `GoodsForMoney`), `ExchangeNumber int64` (which of three exchanges this is). |
| Kind of inter-department flow | `ExchangeKind` | type | `reproduction` | `type ExchangeKind string`; constants `ExchangeMoneyForGoods`, `ExchangeGoodsForMoney`. |
| The three exchanges that constitute reproduction | `ReproductionExchanges` | type | `reproduction` | Documentation aggregate: per scheme, three exchanges happen: (1) Department I workers buy Department II consumption goods with their wages, (2) Department I capitalists buy Department II consumption goods with their surplus, (3) Department II capitalists buy Department I means of production with the money received from (1) and (2). |
| Money supply closed loop | `MoneyClosedLoop` | type | `reproduction` | `SimpleReproductionSchemeID`, `MoneyOutPence Pence`, `MoneyReturnedPence Pence`, `LoopBalanced bool`. The money paid out by capitalists returns to them via the three exchanges. |
| Reproduction tick (one cycle of the scheme) | `ReproductionTick` | type | `reproduction` | `SimpleReproductionSchemeID`, `TickNumber int64`, `OccurredAt time.Time`. For animation / period-advancement. |
| Department-I-c-replacement-internal (the c in Department I replaced from Department I itself) | `IntraDepartmentIReplacement` | type | `reproduction` | `SimpleReproductionSchemeID`, `Pence Pence`. The portion of Department I's output that does NOT go to Department II — it stays within Department I to replace Department I's own constant capital. |
| Simple-reproduction store contract | `SimpleReproductionStore` | type | `store` (simulation-engine) | Interface: `CreateScheme` / `GetScheme` / `ListSchemes` / `RecordDepartmentalCapital` / `RecordExchange` / `Tick` / `CheckBalance` |

## Fixtures

- **§I (Marx's canonical scheme)** *"In our illustration, Department I has 4000c + 1000v + 1000s = 6000; Department II has 2000c + 500v + 500s = 3000."* (representative magnitudes Marx uses across §§I–IV) → Canonical `SimpleReproductionScheme` fixture:
  - `DepartmentalCapital{Department: DepartmentI, ConstantPence: 400000, VariablePence: 100000, SurplusPence: 100000, TotalPence: 600000}`.
  - `DepartmentalCapital{Department: DepartmentII, ConstantPence: 200000, VariablePence: 50000, SurplusPence: 50000, TotalPence: 300000}`.
  - `IsBalanced: true` because `I(v+s) = 100000 + 100000 = 200000 == II(c) = 200000`.

- **§ (the three exchanges in pence)** Three `InterDepartmentExchange` rows per cycle:
  - Exchange 1: `I.Variable = 100000` flows from Department I capitalists to Department I workers (wages); workers then spend it on Department II goods. Money flows I → II, goods II → I.
  - Exchange 2: `I.Surplus = 100000` flows from Department I capitalists to Department II for personal consumption. Money flows I → II, goods II → I.
  - Exchange 3: `II.Constant = 200000` worth of MP flows from Department I to Department II. Money flows II → I (reversing the previous two flows).
  - The three exchanges together: `200000` flows from I → II in money, `200000` flows back from II → I in money — net zero money flow at year-end, but real goods have rotated.

- **§II (intra-Department-I MP replacement)** Department I's own constant capital (4000c) is replaced INTERNALLY: Department I producers buy MP from each other. `IntraDepartmentIReplacement{Pence: 400000}` records this loop. (This doesn't cross departments; it's purely internal to Department I.)

- **§II (intra-Department-II revenue flow)** Within Department II, workers and capitalists consume Department II's output (v + s = 100000) directly. This flow is internal to Department II — neither department's accounting changes from the cross-department perspective.

- **§III (the closed money loop)** With £20,000 of social money-stock circulating at velocity 10× (Ch. 18 fixture): all three exchanges are executed and the money returns to its initial distribution within the year. `MoneyClosedLoop{MoneyOutPence: 2000000, MoneyReturnedPence: 2000000, LoopBalanced: true}`.

- **§IV (balance check)** Annual balance verification: `I(c) + II(c) == I(c) + II(c)` (constant capital replaced); `I(v) + II(v) == I(v) + II(v)` (wages reproduced); `I(s) + II(s) == revenue consumed` (surplus consumed). No accumulation; the scheme repeats next year identically.

- **§ (departure from the canonical magnitudes)** A misbalanced fixture for testing: `DepartmentalCapital{Department: DepartmentI, VariablePence: 100000, SurplusPence: 100000}` but `DepartmentalCapital{Department: DepartmentII, ConstantPence: 150000}` — gives `I(v+s) = 200000 ≠ II(c) = 150000`. `IsBalanced: false`; the scheme cannot reproduce because Department II demands less MP than Department I needs to dispose of. Test asserts the imbalance is flagged.

## Invariants

- **The keystone equation:** for any well-formed `SimpleReproductionScheme`, `IsBalanced == true` iff `DepartmentI.VariablePence + DepartmentI.SurplusPence == DepartmentII.ConstantPence`. This is the **I(v + s) == II(c)** equation. [§I-IV: the central derivation.]

- **Department-I constant capital is replaced INTERNALLY:** `IntraDepartmentIReplacement.Pence == DepartmentI.ConstantPence`. Department I producers sell to each other; the MP they consume in production is the MP they produce. (The intra-Department-I loop is invisible to the cross-department balance.) [§II: explicit Marx insight.]

- **Department II's v+s is consumed INTERNALLY within Department II:** `DepartmentII.VariablePence + DepartmentII.SurplusPence` worth of Department II's output is consumed by Department II's own workers and capitalists. (Like the Department I loop, this is invisible to the cross-department balance.) [§II: parallel to the Department I rule.]

- **Total social output equals total social value:** `DepartmentI.TotalPence + DepartmentII.TotalPence == Σ_all_capitalists Annual_Output` from Ch. 17. The two departments partition the entire social product. [§: implicit.]

- **Direction of an exchange row:** `FromDepartment` → `ToDepartment` is the direction of the money. Dept I's labourers and capitalists buy articles of consumption from II (I → II); II buys means of production from I (II → I). A row within one department crosses no boundary and is left out of the money loop. The money-loop endpoint computes `IsClosed` and the net flow from the recorded rows. [§III.]

- **The three exchanges sum to zero net money flow:** over one cycle, `Σ InterDepartmentExchange{From: I, To: II}.Pence == Σ InterDepartmentExchange{From: II, To: I}.Pence`. Money flows out of Department I in exchanges 1 and 2; flows back from Department II in exchange 3. [§III: the closed-loop demonstration.]

- **Money supply suffices for the cycle:** `MoneySupplyApportionment.TotalCirculatingMoneyPence` (Ch. 18) × velocity ≥ total annual exchanges across departments. A money-stock too small for the exchanges triggers a `RealisationPuzzle{Unresolved}` and a Ch. 17-style `UnrealisedSurplusPence > 0`. [§: implicit from Ch. 18 cross-link.]

- **No accumulation in simple reproduction:** for any `SimpleReproductionScheme`, the next cycle's `DepartmentalCapital` magnitudes are IDENTICAL to this cycle's. Surplus is entirely consumed; no part is capitalised. (This is the defining feature distinguishing simple from extended reproduction.) [§: definitional.]

- **An imbalanced scheme cannot reproduce:** `IsBalanced == false` means either Department I overproduces MP (surplus MP cannot be absorbed) or Department II overproduces consumption goods (surplus consumption cannot find buyers). The scheme triggers a `StageBlock` (Ch. 4) in the deficit department. [§: implicit; the structural fragility.]

- **Department II's surplus is consumed by capitalists of BOTH departments:** Marx is explicit that Department II's `v + s` includes consumption by Department I capitalists (their luxury and personal goods). The accounting still balances within Department II for the v+s magnitude, but the buyers are mixed. [§ exchange-2 detail.]

- **Schema follows v + s on Department I side, c on Department II side:** the imbalance test fixture verifies that the equation is one-directional: changing Department I's v+s without changing Department II's c breaks the balance; changing both keeps it. [§: structural.]

- **Constant capital replacement is in-kind, not just in-value:** Department II must receive ACTUAL means-of-production goods from Department I, not just money. A scheme where Department I produces value-equivalent £200000 of consumption goods instead of MP is degenerate and reduces to an aggregate-output identity without departmental specialisation. [§ implicit.]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extends `internal/reproduction` from Ch. 17–18 with the simple-reproduction scheme; schema migration `NNNNN_v2_ch20_simple_reproduction.sql` + seed `NNNNN_v2_ch20_seed.sql`). This is the largest single-chapter spec addition in Vol. II by line-count.
- New domain types: `DepartmentalCapital`, `DepartmentalCapitalID`, `SimpleReproductionScheme`, `SimpleReproductionSchemeID`, `InterDepartmentExchange`, `ExchangeKind`, `ReproductionExchanges` (documentation aggregate), `MoneyClosedLoop`, `ReproductionTick`, `IntraDepartmentIReplacement`.
- New HTTP endpoints (all under `/v1/reproduction/simple` and proxied to simulation-engine):
  - `POST /v1/reproduction/simple/schemes` — create a `SimpleReproductionScheme` for a period.
  - `GET /v1/reproduction/simple/schemes/{id}` — fetch with both departments, exchanges, and balance status.
  - `GET /v1/reproduction/simple/schemes` — list, optional `?period=`.
  - `POST /v1/reproduction/simple/schemes/{id}/departments` — register the `DepartmentalCapital` for one department.
  - `POST /v1/reproduction/simple/schemes/{id}/exchanges` — record the three `InterDepartmentExchange` rows.
  - `POST /v1/reproduction/simple/schemes/{id}/tick` — advance one cycle.
  - `GET /v1/reproduction/simple/schemes/{id}/balance-check` — verify `I(v+s) == II(c)` and return diagnostic info.
  - `POST /v1/reproduction/simple/schemes/{id}/money-loop` — verify and record `MoneyClosedLoop` for the cycle.
- React: extend `web/src/types.ts`; add a Vol. II Ch. 20 panel at `web/src/chapters/vol2/Ch20SimpleReproduction.tsx` showing
  1. A two-department balance-sheet view of the canonical Marx fixture: Department I (4000c + 1000v + 1000s = 6000) | Department II (2000c + 500v + 500s = 3000), with the `I(v+s) == II(c)` equation rendered as the explicit balance check.
  2. A three-exchange Sankey diagram of the money flows: Department I workers' wages → Department II consumption → Department II's MP purchase from Department I.
  3. A "Tick" button that advances one cycle and shows the magnitudes returning to identical values (the defining feature of simple reproduction).
  4. An "Imbalance" toy: tweak one of the magnitudes and watch the balance check fail; the violating department gets a `StageBlock` annotation.
  5. The intra-Department-I MP-replacement loop visualised separately (closed within Department I).
  6. The money closed-loop verification: £20,000 of social money circulates the £200,000 of inter-department exchanges and ends the year at its starting distribution.
- Seed migration `NNNNN_v2_ch20_seed.sql`: one `SimpleReproductionScheme` row (the canonical Marx fixture); two `DepartmentalCapital` rows (Department I and II); three `InterDepartmentExchange` rows (the three exchanges); one `IntraDepartmentIReplacement` row; one `MoneyClosedLoop` row; one `ReproductionTick` row for animation. Plus one IMBALANCED scheme for testing. Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch20` suffix.

### Explicitly deferred to later chapters

- **Extended reproduction (accumulation)** — Vol. II Ch. 21. Ch. 20 sets the baseline; Ch. 21 builds on it with departmental growth.
- **The complication of credit money replacing metallic money** — Vol. III Part Five.
- **The complication of foreign trade altering one department's apparent imbalance** — out of scope (Vol. II abstracts).
- **General rate of profit and how surplus-value redistributes across departments** — Vol. III Part Two. The v+s of Department I and Department II have different organic compositions in real industry, but Vol. II treats them as having the same s/v ratio.
- **Crisis as failure of inter-department balance** — Vol. III crisis theory. Ch. 20 names the imbalance case; Vol. III analyses crisis dynamics.
- **Departments with very different fixed-vs-circulating compositions** (Department I has more fixed capital than Department II, on average) — Vol. III's profit-rate equalisation handles this.
- **The dynamics of how a balanced simple reproduction is HISTORICALLY ESTABLISHED** — not modelled; Ch. 20 assumes the scheme is already in equilibrium.
- **The fact that real economies are NEVER in simple reproduction** (always either accumulating or contracting) — Marx's note; the simple-reproduction scheme is an analytical tool, not a description.
- **Multi-period dynamics (cycle to cycle changes)** — partial; the `ReproductionTick` mechanism is supplied but the period-to-period variation logic is Ch. 21.
- **Departmental-MP-supply matching by sector** (Department I producing the SPECIFIC kinds of MP that Department II needs, not just "MP in general") — Marx's note that the goods must match in use-form; the spec records `IntraDepartmentIReplacement` magnitude but does not model sectoral specialisation within departments.
