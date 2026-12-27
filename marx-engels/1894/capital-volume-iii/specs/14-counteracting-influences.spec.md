---
chapter: 14
title: "Counteracting Influences"
volume: III
part: III
status: pending
primary_service: finance-service
text: "[[14-counteracting-influences]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Counteracting force | `CounteractingForce` | struct | `tendency` | One of the six forces that retard but do not abolish the falling-rate tendency |
| Counteracting force kind | `CounteractingForceKind` | named string + consts | `tendency` | `KindIntensifiedExploitation`, `KindDepressedWages`, `KindCheaperConstantCapital`, `KindRelativeOverpopulation`, `KindForeignTrade`, `KindStockCapital` |
| Exploitation intensity effect | `ExploitationIntensityEffect` | struct | `tendency` | Rise in s' (longer working day, more intensity) that slows p' fall |
| Constant capital cheapening | `ConstantCapitalCheapening` | struct | `tendency` | Productivity gain reduces value of constant capital elements; lowers C, raises p' |
| Foreign trade effect | `ForeignTradeEffect` | struct | `tendency` | Cheaper inputs and higher colonial s' partially counter falling p' in home country |
| Counteracting scenario | `CounteractingScenario` | struct | `tendency` | Applies one or more forces to a `CompositionTrajectory`. The forces act on c, v and s cumulatively from the second period on: §I and §IV raise s, §II moves part of v from wages to s, §III and §V cheapen c, §VI stays outside. How much each does per period is a calibration of the code, not a figure of Marx's |
| Counteracting scenario ID | `CounteractingScenarioID` | named string | `tendency` | 96-bit hex, `NewCounteractingScenarioID()` |

## Fixtures

- **§I** s' rises from 100% to 200% as c grows; partly offsets the fall in p'
  → `ExploitationIntensityEffect{OldSRate: 10000, NewSRate: 20000, C: 400, V: 100}.ModifiedProfitRate > BaselineProfitRate`
  where `BaselineProfitRate = 100*10000/500 = 2000` (bp, 20%), `ModifiedProfitRate = 200*10000/500 = 4000` (bp, 40%)
- **§III** Constant capital materials halve in value (productivity gain): c = 400 → 200 at same physical volume
  → `ConstantCapitalCheapening{OriginalC: 400, NewC: 200, V: 100, S: 100}.NewProfitRate == 3333` (bp, 33.3% vs old 20%)
- **§V** Foreign trade lowers c (cheap raw materials) and raises s' (colonial super-exploitation)
  → `ForeignTradeEffect{CheapeningFactor: 80, SRateBoost: 2000}.NetProfitRateEffect > 0`
- **§VI** Stock capital (railways etc.) yields only interest, not average profit; excluded from general rate levelling
  → `CounteractingForce{Kind: KindStockCapital}.ExcludedFromGeneralRate == true`
- **§V, conclusion** `counter-effects, which hamper, retard, and partly paralyse this fall`: v = 100, s' = 100%, c = 50, 100, 200, 300, 400, with forces I–V acting
  → `CounteractingScenario.BaseTrajectory.ProfitRates == [6667, 5000, 3333, 2500, 2000]` (bp; falls 70% of its starting level), `CounteractingScenario.ModifiedRates == [6667, 5440, 3986, 3295, 2913]` (bp; falls 56%). The c series and the modified rates are illustrative, not Marx's

## Invariants

- `CounteractingForce` does not abolish the law, only retards it: `CounteractingScenario.FinalProfitRate < CounteractingScenario.InitialProfitRate` after many periods even with all forces active [§general]
- Retardation: with at least one of forces I–V, `(InitialProfitRate - FinalProfitRate) / InitialProfitRate` is smaller than the same relative fall of `BaseTrajectory.ProfitRates`, up to basis-point rounding; a uniform rise of the whole path does not satisfy this [§V, conclusion]
- `CounteractingScenario.ModifiedRates[0] == BaseTrajectory.ProfitRates[0]`: the first period is the starting-point, where no force has acted yet [structural]
- `KindStockCapital` changes no element of `ModifiedRates` [§VI]
- `ExploitationIntensityEffect.ModifiedProfitRate > BaselineProfitRate` for same C [§I]
- `ConstantCapitalCheapening.NewProfitRate > OldProfitRate` when `NewC < OldC` and s, v unchanged [§III]
- `CounteractingScenario.Forces` length ≥ 1 [structural]

## Scope

### This chapter builds
- Services: `finance-service` — counteracting-force modelling in `tendency` package
- New domain types: `CounteractingForce`, `CounteractingForceKind` (const group), `ExploitationIntensityEffect`, `ConstantCapitalCheapening`, `ForeignTradeEffect`, `CounteractingScenario`, `CounteractingScenarioID`
- New HTTP endpoints: `POST /v1/tendency/scenario`, `GET /v1/tendency/scenario`, `GET /v1/tendency/scenario/{id}`, `POST /v1/tendency/counteracting-force`, `GET /v1/tendency/counteracting-force/{id}`
- React: `web/src/chapters/vol3/Ch14CounteractingForces.tsx` — force selector checkboxes (six kinds); modified vs baseline trajectory chart; `v3-ch14`, `circuitNode: ["P"]`, `part: "III"`
- `web/src/types.ts` mirrors: `CounteractingScenarioResponse`, `CounteractingForceResponse`
- `web/src/api.ts` functions: `createCounteractingScenario`, `getCounteractingScenario`, `createCounteractingForce`

### Explicitly deferred
- Crises as violent resolution when counteracting forces are exhausted — Ch. 15
- The other side of §V, not modelled: foreign trade also hastens accumulation and shrinks v relative to c, `and thus hastens a fall in the rate of profit`, and `in the long run it again has an opposite effect`. `ForeignTradeEffect` and the scenario compute only the cheapening side
