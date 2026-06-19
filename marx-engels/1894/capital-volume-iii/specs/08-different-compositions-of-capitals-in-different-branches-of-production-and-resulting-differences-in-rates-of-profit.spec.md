---
chapter: 8
title: "Different Compositions of Capitals in Different Branches of Production and Resulting Differences in Rates of Profit"
volume: III
part: II
status: pending
primary_service: finance-service
text: "[[08-different-compositions-of-capitals-in-different-branches-of-production-and-resulting-differences-in-rates-of-profit]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Production sphere | `ProductionSphere` | struct | `avgprofit` | A branch of production with a given organic composition and its individual rate of profit |
| Production sphere ID | `ProductionSphereID` | named string | `avgprofit` | 96-bit hex, `NewProductionSphereID()` |
| Technical composition | `TechnicalComposition` | struct | `avgprofit` | Physical ratio: units of means of production per worker; real basis of organic composition |
| Organic composition | `OrganicComposition` | struct | `avgprofit` | Value-ratio c:(c+v) as percentage, reflecting technical composition in value terms |
| Composition kind | `CompositionKind` | named string + consts | `avgprofit` | `KindHigher`, `KindAverage`, `KindLower` relative to social average |
| Sphere rate of profit | `SphereProfitRate` | named int64 (basis points) | `avgprofit` | Individual p' = s/C for this sphere; will diverge from general rate before equalisation |
| Labour-power index | `LabourPowerIndex` | named int64 (LabourMinutes per £100v) | `avgprofit` | Quantity of living labour set in motion per 100 of total capital |

## Fixtures

- **§main** Sphere A: 600c + 100v = 700C, s' = 100% → s = 100, p' = 100/700 = 14 2/7% ≈ 1429 bp
  → `ProductionSphere{C: 700, V: 100, SRate: 10000}.IndividualProfitRate == 1429` (bp)
- **§main** Sphere B: 100c + 600v = 700C, s' = 100% → s = 600, p' = 600/700 = 85 5/7% ≈ 8571 bp
  → `ProductionSphere{C: 700, V: 600, SRate: 10000}.IndividualProfitRate == 8571` (bp)
- **§international** European capital: 84c + 16v, s' = 100% → p' = 16%; Asian: 16c + 84v, s' = 25% → p' = 21%
  → `ProductionSphere{C: 100, V: 16, SRate: 10000}.IndividualProfitRate == 1600` (bp) — European
  → `ProductionSphere{C: 100, V: 84, SRate: 2500}.IndividualProfitRate == 2100` (bp) — Asian (higher p' despite lower s')
- **§composition** 90c + 10v: p' = 10%, lower organic composition relative to 10c + 90v: p' = 90%
  → demonstrates that equal total capital, equal exploitation → unequal profit due to v/C difference

## Invariants

- `ProductionSphere.IndividualProfitRate == SurplusValue * 10000 / TotalCapital` [§main]
- `ProductionSphere.SurplusValue == SurplusValueRate * VariableCapital / 10000` [§main]
- Sphere A with higher v/C → higher surplus-value produced per 100 of C [§main]
- Sphere with v = 0 → `IndividualProfitRate == 0` [structural]
- `OrganicComposition.VariablePercent == VariableCapital * 100 / TotalCapital` [§main]

## Scope

### This chapter builds
- Services: `finance-service` — new domain package `avgprofit`; production sphere CRUD
- New domain package: `services/finance-service/internal/avgprofit/`
- New domain types: `ProductionSphere`, `ProductionSphereID`, `TechnicalComposition`, `OrganicComposition`, `CompositionKind` (const group), `SphereProfitRate`, `LabourPowerIndex`
- New HTTP endpoints: `POST /v1/avgprofit/spheres`, `GET /v1/avgprofit/spheres`, `GET /v1/avgprofit/spheres/{id}`
- New api-gateway proxy rule: `/v1/avgprofit/` → `finance-service:8085`
- React: `web/src/chapters/vol3/Ch08CompositionDifferences.tsx` — multi-sphere table showing v/C → p' across branches; international comparison panel; `v3-ch08`, `circuitNode: ["P"]`, `part: "II"`
- `web/src/types.ts` mirrors: `ProductionSphereResponse`, `OrganicCompositionResponse`
- `web/src/api.ts` functions: `createProductionSphere`, `listProductionSpheres`, `getProductionSphere`

### Explicitly deferred
- Equalisation of different sphere rates into a general rate — Ch. 9
- Surplus-profit earned by below-average composition — Ch. 10
