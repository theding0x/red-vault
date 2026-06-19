---
chapter: 9
title: "Formation of a General Rate of Profit (Average Rate of Profit) and Transformation of the Values of Commodities into Prices of Production"
volume: III
part: II
status: pending
primary_service: finance-service
text: "[[09-formation-of-a-general-rate-of-profit-average-rate-of-profit-and-transformation-of-the-values-of-commodities-into-prices-of-production]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| General rate of profit | `GeneralProfitRate` | struct | `avgprofit` | Weighted average of all sphere rates; p̄' = ΣS / ΣC |
| General rate ID | `GeneralProfitRateID` | named string | `avgprofit` | 96-bit hex, `NewGeneralProfitRateID()` |
| Average profit | `AverageProfit` | struct | `avgprofit` | Profit at the general rate for a given capital: p = C × p̄' |
| Price of production | `PriceOfProduction` | struct | `avgprofit` | k + average profit; the transformed form of value under competition |
| Price of production ID | `PriceOfProductionID` | named string | `avgprofit` | 96-bit hex, `NewPriceOfProductionID()` |
| Value-price deviation | `ValuePriceDeviation` | struct | `avgprofit` | Difference between commodity value and price of production; positive for high-v spheres, negative for high-c spheres |
| Social capital aggregate | `SocialCapitalAggregate` | struct | `avgprofit` | Collection of production spheres; computes general rate and prices of production |
| Higher-composition capital | `HigherCompositionCapital` | const of `CompositionKind` | `avgprofit` | c proportion > social average; price of production < value |
| Lower-composition capital | `LowerCompositionCapital` | const of `CompositionKind` | `avgprofit` | v proportion > social average; price of production > value |
| Average-composition capital | `AverageCompositionCapital` | const of `CompositionKind` | `avgprofit` | price of production = value |

## Fixtures

- **§five-spheres** I = 80c+20v, II = 70c+30v, III = 60c+40v, IV = 85c+15v, V = 95c+5v (each capital 100, s' = 100%)
  → ΣS = 20+30+40+15+5 = 110; ΣC = 500; p̄' = 110/500 = 22%; average composition = 78c+22v
  → `GeneralProfitRate{Spheres: [I..V]}.Rate == 2200` (bp)
- **§five-spheres** Price of production for each sphere = cost-price + 22:
  sphere I value = 120, price of prod = 122 → deviation +2
  sphere III value = 140, price of prod = 122 → deviation −18
  → `PriceOfProduction{CostPrice: 100, GeneralRate: 2200}.Price == 122`
  → `ValuePriceDeviation{Value: 140, PriceOfProduction: 122}.Deviation == -18`
- **§weighted-average** A = 200 cap, 25v%; B = 300, 40v%; C = 1000, 15v%; D = 4000, 10v%
  → weighted p̄' = (50+120+150+400) / 5500 = 720/5500 ≈ 13.09%
  → `SocialCapitalAggregate.WeightedGeneralRate ≈ 1309` (bp)
- **§price-formula** k = 300, p̄' = 15% → price of production = 300 + 300×15/100 = 345
  → `PriceOfProduction{CostPrice: 300, GeneralRate: 1500}.Price == 345`

## Invariants

- `GeneralProfitRate.Rate == SumSurplusValues * 10000 / SumTotalCapitals` (weighted) [§nine]
- Sum of all prices of production == sum of all commodity values [§nine] (`SocialCapitalAggregate.TotalPricesOfProduction == SocialCapitalAggregate.TotalValues`)
- Sum of all average profits == sum of all surplus-values [§nine]
- `PriceOfProduction.Price == CostPrice + CostPrice * GeneralRate / 10000` [§formula]
- For average-composition sphere: `PriceOfProduction.Price == CommodityValue` [§nine]
- For higher-composition sphere: `PriceOfProduction.Price < CommodityValue` [§nine]
- For lower-composition sphere: `PriceOfProduction.Price > CommodityValue` [§nine]

## Scope

### This chapter builds
- Services: `finance-service` — general rate computation; price-of-production CRUD
- New domain types: `GeneralProfitRate`, `GeneralProfitRateID`, `AverageProfit`, `PriceOfProduction`, `PriceOfProductionID`, `ValuePriceDeviation`, `SocialCapitalAggregate`
- New HTTP endpoints: `POST /v1/avgprofit/general-rate`, `GET /v1/avgprofit/general-rate/{id}`, `POST /v1/avgprofit/price-of-production`, `GET /v1/avgprofit/price-of-production`, `GET /v1/avgprofit/price-of-production/{id}`, `POST /v1/avgprofit/social-aggregate`
- React: `web/src/chapters/vol3/Ch09GeneralRateOfProfit.tsx` — five-sphere table input; computed general rate; per-sphere price-of-production vs value deviation display; `v3-ch09`, `circuitNode: ["C-prime-M-prime"]`, `part: "II"`
- `web/src/types.ts` mirrors: `GeneralProfitRateResponse`, `PriceOfProductionResponse`, `ValuePriceDeviationResponse`, `SocialCapitalAggregateResponse`
- `web/src/api.ts` functions: `computeGeneralProfitRate`, `createPriceOfProduction`, `listPricesOfProduction`, `getPriceOfProduction`, `computeSocialAggregate`

### Explicitly deferred
- Equalisation through market competition and capital mobility — Ch. 10
- Effect of wage fluctuations on prices of production — Ch. 11
- Tendency of the general rate to fall — Ch. 13
