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
| Price of production | `PriceOfProduction` | struct | `avgprofit` | k + p̄' × capital advanced (not merely consumed); the transformed form of value under competition |
| Price of production ID | `PriceOfProductionID` | named string | `avgprofit` | 96-bit hex, `NewPriceOfProductionID()` |
| Value-price deviation | `ValuePriceDeviation` | struct | `avgprofit` | Difference between commodity value and price of production; price − value: positive for high-c spheres, negative for high-v spheres |
| Social capital aggregate | `SocialCapitalAggregate` | struct | `avgprofit` | Collection of production spheres; computes general rate and prices of production |
| Higher-composition capital | `HigherCompositionCapital` | const of `CompositionKind` | `avgprofit` | c proportion > social average; price of production > value |
| Lower-composition capital | `LowerCompositionCapital` | const of `CompositionKind` | `avgprofit` | v proportion > social average; price of production < value |
| Average-composition capital | `AverageCompositionCapital` | const of `CompositionKind` | `avgprofit` | price of production = value |

## Fixtures

- **§five-spheres** I = 80c+20v, II = 70c+30v, III = 60c+40v, IV = 85c+15v, V = 95c+5v (each capital 100, s' = 100%)
  → ΣS = 20+30+40+15+5 = 110; ΣC = 500; p̄' = 110/500 = 22%; average composition = 78c+22v
  → `GeneralProfitRate{Spheres: [I..V]}.Rate == 2200` (bp)
- **§five-spheres** Price of production for each sphere = cost-price + 22:
  sphere I value = 120, price of prod = 122 → deviation +2
  sphere III value = 140, price of prod = 122 → deviation −18
  → `PriceOfProduction{CostPrice: 100, CapitalAdvanced: 100, GeneralRate: 2200}.Price == 122`
  → `ValuePriceDeviation{Value: 140, PriceOfProduction: 122}.Deviation == -18`
- **§weighted-average** A = 200 cap, 25v%; B = 300, 40v%; C = 1000, 15v%; D = 4000, 10v%
  → weighted p̄' = (50+120+150+400) / 5500 = 720/5500 ≈ 13.09%
  → `SocialCapitalAggregate.WeightedGeneralRate ≈ 1309` (bp)
  → average profits sum to 720 and prices of production to 6,220, with no rounding residue
- **§used-up c** the same five spheres, of whose constant capital only 50, 51, 51, 40 and 10 pass into the product
  → cost-prices 70, 81, 91, 55, 15; values 90, 111, 131, 70, 20; average profit 22 each
  → prices of production 92, 103, 113, 77, 37; Σ prices == Σ values == 422
- **§price-formula** "a capital of 500, of which 100 is fixed capital", 10% of it worn out; average profit 10%: "410 cost-price plus (10% profit on 500) 50 = 460"
  → `PriceOfProduction{CostPrice: 410, CapitalAdvanced: 500, GeneralRate: 1000}.Price == 460`
- **§price-formula** all capital used up: k = C = 300, p̄' = 15% → price of production = 300 + 300×15/100 = 345
  → `PriceOfProduction{CostPrice: 300, CapitalAdvanced: 300, GeneralRate: 1500}.Price == 345`

## Invariants

- `GeneralProfitRate.Rate == SumSurplusValues * 10000 / SumTotalCapitals` (weighted) [§nine]
- Sum of all prices of production == sum of all commodity values [§nine] (`SocialCapitalAggregate.TotalPricesOfProduction == SocialCapitalAggregate.TotalValues`)
- Sum of all average profits == sum of all surplus-values [§nine]
- `PriceOfProduction.Price == CostPrice + CapitalAdvanced * GeneralRate / 10000` [§formula]: the profit falls "on the total capital invested (not merely consumed)". `CapitalAdvanced == CostPrice` only where the whole constant capital passes into the product
- Within a `SocialCapitalAggregate`, each profit is the capital's share of ΣS itself, not of the rounded rate; the rounding residue is assigned, so both sums above hold exactly
- `Composition` compares v/C with the social average ΣV/ΣC exactly (`ClassifyByCapital`) wherever those are known (the aggregate; the endpoint with `variable_capital`, `social_variable_capital`, `social_total_capital`). Only without them is it read from the sign of the deviation, which assumes an equal s' (#611)
- `AverageProfit.Amount == CapitalAdvanced * GeneralRate / 10000`, rounded half-up
- For average-composition sphere: `PriceOfProduction.Price == CommodityValue` [§nine]
- At an equal s', for higher-composition sphere: `PriceOfProduction.Price > CommodityValue` [§nine]
- At an equal s', for lower-composition sphere: `PriceOfProduction.Price < CommodityValue` [§nine]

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

## Amendments: capital-simulator#600

- **Merchant's capital enters the equalisation (#600):** `commercial_capital` B (default 0) gives `p̄′ = ΣS / (ΣC + B)`. In the social aggregate B draws its pro rata share of ΣS, so that `Σprice + merchant_profit == Σvalue` and `Σaverage profit + merchant_profit == ΣS` (Ch. 17: 1,062 + 18 = 1,080). `MerchantCapitalRequired(purchases, n)` = ⌈purchases / n⌉ states Ch. 18's effect of turnover on B.

- **The general rate from stored records (#600 follow-up):** a sphere may name a `money_circuit_id`, taking c, v and s from the circuit in decimal pence, s exactly and s′ derived from it. B may come from `commercial_capital_ids` (their sum) or from `merchant_turnover_id` with `annual_purchases` (B = ⌈purchases / n⌉, Ch. 18). A record is counted once, a figure is not both named and stated, and typed figures remain for Marx's own tables.
