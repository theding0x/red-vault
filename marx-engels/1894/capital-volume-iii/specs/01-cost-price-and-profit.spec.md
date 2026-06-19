---
chapter: 1
title: Cost-Price and Profit
volume: III
part: I
status: pending
primary_service: finance-service
text: "[[01-cost-price-and-profit]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Cost-price (k) | `CostPrice` | struct | `profit` | k = c + v; what the commodity costs the capitalist |
| Capital outlay | `CapitalOutlay` | struct | `profit` | Total capital advanced: fixed + circulating c, plus v |
| Constant capital (c) | `ConstantCapital` | named int64 (LabourMinutes) | `profit` | Value transferred from means of production; does not create new value |
| Variable capital (v) | `VariableCapital` | named int64 (LabourMinutes) | `profit` | Capital advanced for labour-power; source of surplus-value |
| Surplus-value (s) | `SurplusValue` | named int64 (LabourMinutes) | `profit` | Unpaid labour; s = S' × v |
| Commodity value (C) | `CommodityValueV3` | struct | `profit` | C = c + v + s = k + s; Vol. III framing of value formula |
| Profit (p) | `Profit` | struct | `profit` | Mystified form of surplus-value; p = s, attributed to total capital |
| Profit form | `ProfitForm` | struct | `profit` | Transformation C = k + s → C = k + p; conceals origin of surplus |
| Fixed capital share | `FixedCapitalShare` | struct | `profit` | Portion entering cost-price via depreciation only |
| Circulating capital share | `CirculatingCapitalShare` | struct | `profit` | Portion entering cost-price in full |
| Cost-price ID | `CostPriceID` | named string | `profit` | 96-bit hex, `NewCostPriceID()` |

## Fixtures

- **§1** `400c + 100v + 100s = £600`; cost-price k = £500 = 400c + 100v; s' = 100%, p = £100
  → `ComputeCostPrice(CapitalOutlay{Constant: 400, Variable: 100})` returns `CostPrice{K: 500}`
- **§1** Fixed capital £1,200 with £20 annual wear-and-tear; circulating constant £380; variable £100
  → `CostPrice.FixedComponent == 20` (depreciation only), `CostPrice.CirculatingComponent == 480`
- **§1** Selling price £510 on a commodity worth £600 (k = £500): profit = £10 even though sold below value
  → `Profit{SellingPrice: 510, CostPrice: 500}.Amount == 10` and `Profit.BelowValue == true`
- **§2** `C = k + p` where p = s = £100
  → `ProfitForm{CostPrice: 500, SurplusValue: 100}.Profit == 100` and `ProfitForm.MystifiesOrigin == true`

## Invariants

- `CostPrice.K == ConstantCapital + VariableCapital` [§1]
- `CommodityValueV3.Total == CostPrice.K + SurplusValue` [§1]
- `CostPrice.K < CommodityValueV3.Total` always in capitalist production (s > 0) [§1]
- `Profit.Amount == SurplusValue` in this chapter (equality before general rate is formed) [§2]
- `ProfitForm.Profit == ProfitForm.SurplusValue` [§2]
- `Profit.Amount > 0` whenever `SellingPrice > CostPrice.K` regardless of relation to value [§1]

## Scope

### This chapter builds
- Services: `finance-service` (port 8085) — foundational Vol. III domain types; cost-price and profit-form endpoints
- New domain package: `services/finance-service/internal/profit/`
- New domain types: `CostPrice`, `CostPriceID`, `CapitalOutlay`, `ConstantCapital`, `VariableCapital`, `SurplusValue` (Vol. III aliases), `CommodityValueV3`, `Profit`, `ProfitForm`, `FixedCapitalShare`, `CirculatingCapitalShare`
- New HTTP endpoints: `POST /v1/profit/cost-price`, `GET /v1/profit/cost-price`, `GET /v1/profit/cost-price/{id}`, `POST /v1/profit/profit-form`
- New api-gateway proxy rule: `/v1/profit/` → `finance-service:8085`
- React: `web/src/chapters/vol3/Ch01CostPriceAndProfit.tsx` — capital decomposition form, cost-price/profit display; registered in registry as `v3-ch01`, `circuitNode: ["P", "C-prime-M-prime"]`, `part: "I"`
- `web/src/types.ts` mirrors: `CostPriceResponse`, `ProfitFormResponse`
- `web/src/api.ts` functions: `computeCostPrice`, `getProfitForm`

### Explicitly deferred to later chapters
- General (average) rate of profit — Ch. 9 (`finance-service`)
- Prices of production — Ch. 9
- Interest as a further subdivision of profit — Ch. 21–22
- Ground rent as a further subdivision — Ch. 37+
- Rate of profit formula with turnover — Ch. 4
