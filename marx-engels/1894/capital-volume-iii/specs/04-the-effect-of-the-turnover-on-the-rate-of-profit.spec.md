---
chapter: 4
title: "The Effect of the Turnover on the Rate of Profit"
volume: III
part: I
status: pending
primary_service: finance-service
text: "[[04-the-effect-of-the-turnover-on-the-rate-of-profit]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Annual rate of profit | `AnnualProfitRate` | struct | `profit` | p' = s'·n·(v/C); incorporates turnover count n |
| Annual rate of surplus-value | `AnnualSurplusValueRate` | named int64 (basis points) | `profit` | S' = s'·n; the rate that matches what the annual rate of profit implies |
| Turnover count (n) | `TurnoverCount` | named int64 | `profit` | Number of times variable capital turns over per year |
| Turnover analysis ID | `TurnoverAnalysisID` | named string | `profit` | 96-bit hex, `NewTurnoverAnalysisID()` |
| Turnover analysis | `TurnoverAnalysis` | struct | `profit` | Records C, v, s', n; computes annual p' and S' |
| Variable capital per turnover | `VariableCapitalPerTurnover` | named int64 (LabourMinutes) | `profit` | v in a single turnover period; v_total / n |

## Fixtures

- **§main** Capital A: 80c + 20v = 100C, n = 2, s' = 100% → annual p' = 40%
  → `TurnoverAnalysis{C: 100, V: 20, SRate: 10000, N: 2}.AnnualProfitRate == 4000` (bp)
- **§main** Capital B: 160c + 40v = 200C, n = 1, s' = 100% → annual p' = 20%; equal composition, half the rate of A
  → `TurnoverAnalysis{C: 200, V: 40, SRate: 10000, N: 1}.AnnualProfitRate == 2000` (bp)
- **§main** Capital I: fixed £10,000, circulating c £500, v £500, n = 10, s' = 100%
  → C = £11,000; annual s = £5,000; p' = 5,000/11,000 = 45 5/11%
  → `TurnoverAnalysis{C: 11000, V: 500, SRate: 10000, N: 10}.AnnualProfitRate ≈ 4545` (bp)
- **§Manchester** Cotton spinnery 1871: C = £12,500, v = £318, s' = 153 11/13%, n ≈ 8.5
  → `TurnoverAnalysis.AnnualProfitRate ≈ 3327` (bp) (33.27%)
  → `TurnoverAnalysis.AnnualSurplusValueRate ≈ 130709` (bp) (1307.09%)

## Invariants

- `AnnualProfitRate == SurplusValueRate * TurnoverCount * VariableCapital / TotalCapital` [§formula]
- `AnnualSurplusValueRate == SurplusValueRate * TurnoverCount` [§formula]
- With equal composition and equal s': `p'_A / p'_B == n_A / n_B` [§main]
- `TurnoverAnalysis.AnnualProfitRate <= AnnualSurplusValueRate` (since v ≤ C) [§formula]
- Halving n halves annual p' when composition and s' are constant [§main]
- The turnover analysis may take n from a recorded Vol. II turnover number (`turnover_id`); any n also stated must agree (capital-simulator#597)

## Scope

### This chapter builds
- Services: `finance-service` — annual profit rate with turnover; extends Ch. 4 `profit` package
- New domain types: `AnnualProfitRate`, `AnnualSurplusValueRate`, `TurnoverCount`, `TurnoverAnalysisID`, `TurnoverAnalysis`, `VariableCapitalPerTurnover`
- New HTTP endpoints: `POST /v1/profit/turnover-analysis`, `GET /v1/profit/turnover-analysis`, `GET /v1/profit/turnover-analysis/{id}`
- React: `web/src/chapters/vol3/Ch04TurnoverEffect.tsx` — input form for n, C, v, s'; displays annual p' vs single-turnover p'; Manchester spinnery seed pre-loaded; `v3-ch04`, `circuitNode: ["M-C", "C-prime-M-prime"]`, `part: "I"`
- `web/src/types.ts` mirrors: `TurnoverAnalysisResponse`
- `web/src/api.ts` functions: `createTurnoverAnalysis`, `listTurnoverAnalyses`, `getTurnoverAnalysis`

### Explicitly deferred
- Turnover of merchant capital and its distinct pricing effects — Ch. 18
- Credit shortening effective turnover time — Ch. 25–27
