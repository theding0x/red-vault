---
chapter: 6
title: "The Effect of Price Fluctuation"
volume: III
part: I
status: pending
primary_service: finance-service
text: "[[06-the-effect-of-price-fluctuation]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Raw material price fluctuation | `RawMaterialPriceFluctuation` | struct | `profit` | Change in price of raw-material component of c; affects p' directly |
| Price fluctuation kind | `PriceFluctuationKind` | named string + consts | `profit` | `KindRise`, `KindFall`; direction of change |
| Constant capital price effect | `ConstantCapitalPriceEffect` | struct | `profit` | How price change in material elements of c ripples into p' |
| Capital release | `CapitalRelease` | struct | `profit` | When raw-material prices fall, capital previously tied up in stock is freed |
| Capital tie-up | `CapitalTieUp` | struct | `profit` | When raw-material prices rise, more capital must be advanced for same quantity |
| Supply regulation | `SupplyRegulation` | struct | `profit` | Capitalist's response to price signals: expand/contract output, stockpile/reduce inventory |
| Price fluctuation analysis ID | `PriceFluctuationAnalysisID` | named string | `profit` | 96-bit hex, `NewPriceFluctuationAnalysisID()` |
| Price fluctuation analysis | `PriceFluctuationAnalysis` | struct | `profit` | Records original and new raw-material price, original c, v, s; computes new p' |

## Fixtures

- **§I** Cotton at original price: c = £400 (80c = materials), v = £100, s = £100 → p' = 20%
  If cotton price doubles: c rises to £480 (materials double), C' = £580 → p' = 100/580 ≈ 17.2%
  → `PriceFluctuationAnalysis{OriginalMaterialC: 380, PriceFactor: 200, V: 100, S: 100}.NewProfitRate ≈ 1724` (bp)
- **§I** Conversely cotton halves: material c = £190, C' = £310 → p' = 100/310 ≈ 32.3%
  → `PriceFluctuationAnalysis{PriceFactor: 50}.NewProfitRate ≈ 3226` (bp)
- **§II** When raw-material prices fall: capital previously advanced for a 3-month stock freed; surplus capital released
  → `CapitalRelease{StockMonths: 3, OriginalPricePerUnit: 10, NewPricePerUnit: 7, StockUnits: 1000}.Released == 9000`
- **§II** When prices rise: same stock quantity requires greater advance; capital tied up increases
  → `CapitalTieUp{StockMonths: 3, OriginalPricePerUnit: 7, NewPricePerUnit: 10, StockUnits: 1000}.TiedUp == 9000`
- The £10 / £7 stock fixture above is illustrative, not Marx's: Ch. 6 §II gives no stock of months or units and no such price

## Invariants

- `PriceFluctuationAnalysis.NewProfitRate == SurplusValue / NewTotalCapital` [§I]
- `NewTotalCapital == NewConstantCapital + VariableCapital` [§I]
- `NewConstantCapital == FixedCapital + NewCirculatingConstant` (only circulating raw-material component changes) [§I]
- Price rise → `NewProfitRate < OldProfitRate` when s, v unchanged [§I]
- Price fall → `NewProfitRate > OldProfitRate` when s, v unchanged [§I]
- `CapitalRelease.Released + CapitalTieUp.TiedUp == 0` (they are the same quantity with opposite sign) [§II]

## Scope

### This chapter builds
- Services: `finance-service` — price fluctuation effects on profit rate
- New domain types: `RawMaterialPriceFluctuation`, `PriceFluctuationKind` (const group), `ConstantCapitalPriceEffect`, `CapitalRelease`, `CapitalTieUp`, `SupplyRegulation`, `PriceFluctuationAnalysisID`, `PriceFluctuationAnalysis`
- New HTTP endpoints: `POST /v1/profit/price-fluctuation`, `GET /v1/profit/price-fluctuation`, `GET /v1/profit/price-fluctuation/{id}`
- React: `web/src/chapters/vol3/Ch06PriceFluctuation.tsx` — raw material price slider; live p' recalculation; capital release/tie-up indicator; `v3-ch06`, `circuitNode: ["M-C"]`, `part: "I"`
- `web/src/types.ts` mirrors: `PriceFluctuationAnalysisResponse`, `CapitalReleaseResponse`
- `web/src/api.ts` functions: `createPriceFluctuationAnalysis`, `listPriceFluctuationAnalyses`, `getPriceFluctuationAnalysis`

### Explicitly deferred
- Price fluctuation as counteracting influence on the falling rate of profit — Ch. 14
- Depreciation of existing capital stock during price falls — Ch. 15
