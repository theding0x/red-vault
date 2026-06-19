---
chapter: 22
title: "Division of Profit. Rate of Interest. Natural Rate of Interest"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/22-division-of-profit-rate-of-interest-natural-rate-of-interest.md
---

# Ch. 22 — Division of Profit. Rate of Interest. Natural Rate of Interest

## Summary

The rate of interest has no "natural" or law-governed level — it is determined empirically by supply and demand in the money market. Its maximum limit is the total average profit (above which no borrower could profit); its minimum is indeterminate and can fall nearly to zero. Unlike the rate of profit (which is a tendency derived from underlying production relations), the rate of interest is a directly observable, uniform, daily-quoted magnitude. The chapter analyzes the relationship between profit and interest, the cyclical behaviour of the interest rate, and the reasons why the interest rate cannot be derived from a general law.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Rate of interest | `RateOfInterest` | `credit` | Percentage of advanced capital paid as interest; basis points |
| Rate of interest ID | `RateOfInterestID` | `credit` | `string`; 96-bit hex via `NewRateOfInterestID()` |
| Interest rate analysis | `InterestRateAnalysis` | `credit` | Relates interest rate to average profit rate |
| Interest rate analysis ID | `InterestRateAnalysisID` | `credit` | `string`; 96-bit hex via `NewInterestRateAnalysisID()` |
| Industrial cycle phase | `IndustrialCyclePhase` | `credit` | `int` enum: `PhaseInactivity=1`, `PhaseRevival=2`, `PhaseProsperity=3`, `PhaseOverproduction=4`, `PhaseCrisis=5` |
| Interest rate bound | `InterestRateBound` | `credit` | Maximum and minimum bounds; both basis points |
| Market interest rate | `MarketInterestRate` | `credit` | Daily-quoted rate in money market; basis points |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Average profit 20%, interest = ¼ | `AverageProfitRateBP=2000`, `InterestRateBP=500` (¼ of 2000 = 500 bp = 5%), `ProfitOfEnterpriseBP=1500` | Ch. 22 |
| Interest = 1/5 of profit at various rates | profit 10% → interest 2%; profit 20% → 4%; profit 25% → 5%; profit 30% → 6%; profit 35% → 7% — all in basis points | Ch. 22 |
| Prosperity 1843 → crisis 1847 | Interest fell to 150 bp (1.5%) in Sept. 1843; rose to 800 bp (8%+) in crisis of 1847 | Ch. 22 |

## Invariants

1. `RateOfInterest.RateBP < AverageProfitRate.RateBP` — interest cannot equal or exceed total profit sustainably.
2. `RateOfInterest.RateBP >= 0` — interest rate cannot be negative.
3. `InterestRateAnalysis.ProfitOfEnterpriseBP == AverageProfitRateBP - InterestRateBP` — profit of enterprise = total profit minus interest.
4. `IndustrialCyclePhase` must be one of the five defined constants.

## Scope

### New domain files
- `services/finance-service/internal/credit/rate_of_interest.go` — `RateOfInterest`, `RateOfInterestID`, `NewRateOfInterestID()`, `InterestRateAnalysis`, `InterestRateAnalysisID`, `NewInterestRateAnalysisID()`, `IndustrialCyclePhase` consts, `InterestRateBound`, `MarketInterestRate`

### New store methods
```go
CreateRateOfInterest(ctx, *RateOfInterest) error
GetRateOfInterest(ctx, RateOfInterestID) (*RateOfInterest, error)
ListRatesOfInterest(ctx) ([]*RateOfInterest, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00028_v3_ch22_rate_of_interest.sql`
- `services/finance-service/internal/store/migrations/00029_v3_ch22_seed.sql` — seed ID prefix `5eed000000000000002200`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/rate-of-interest` | `handleCreateRateOfInterest` | Record an interest rate observation |
| GET | `/v1/credit/rate-of-interest` | `handleListRatesOfInterest` | Returns `[]` not `null` |
| GET | `/v1/credit/rate-of-interest/{id}` | `handleGetRateOfInterest` | 404 on missing |
| POST | `/v1/credit/interest-rate-analysis` | `handleCreateInterestRateAnalysis` | Compute profit-of-enterprise from total profit minus interest |

### New React
- `web/src/chapters/vol3/Ch22RateOfInterest.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch22", volume: 3, part: 5, circuitNode: ["M", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `RateOfInterest`, `InterestRateAnalysis`, `InterestRateBound`
- `web/src/api.ts`: `createRateOfInterest`, `listRatesOfInterest`, `getRateOfInterest`, `createInterestRateAnalysis`

### docs/architecture.md
- Flip Ch. 22 row from `Pending` to `Done`
- Add `### Ch. 22 — Rate of Interest` section
