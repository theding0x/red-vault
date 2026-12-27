---
chapter: 36
title: "Pre-Capitalist Relationships"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/36-pre-capitalist-relationships.md
---

# Ch. 36 — Pre-Capitalist Relationships

## Summary

Interest-bearing capital (usurer's capital) is the oldest "antediluvian" form of capital, existing in ancient Rome, the Middle Ages, and all pre-capitalist societies. Unlike industrial capital, which requires wage-labour and capitalist production, usurer's capital requires only commodity circulation and the money form. In pre-capitalist contexts usury extracts interest from small producers, peasants, and nobles without transforming the mode of production — it is parasitic on existing forms rather than revolutionary. As capitalism develops, usurer's capital is subordinated to the credit system and disciplined by the general rate of profit, just as merchant's capital was (Ch. 20). The chapter closes Part V by historicising interest-bearing capital.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Usurer's capital | `UsurersCapital` | `credit` | Pre-capitalist interest-bearing capital; exploits without transforming mode of production |
| Usurer's capital ID | `UsurersCapitalID` | `credit` | `string`; 96-bit hex via `NewUsurersCapitalID()` |
| Pre-capitalist credit form | `PreCapitalistCreditForm` | `credit` | Form of interest-bearing capital before capitalist production |
| Pre-capitalist credit form ID | `PreCapitalistCreditFormID` | `credit` | `string`; 96-bit hex via `NewPreCapitalistCreditFormID()` |
| Usury development stage | `UsyuryDevelopmentStage` | `credit` | `int` enum: `StageAntiquity=1`, `StageMediaeval=2`, `StageTransition=3`, `StageSubordinated=4` |
| Usury subordination | `UsyurySubordination` | `credit` | How usurer's capital is disciplined by industrial capital's credit system |
| Historical interest rate | `HistoricalInterestRate` | `credit` | Interest rate in named historical period; basis points |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Ancient Rome | `Stage=StageAntiquity`, `Borrowers=["plebeians","small_producers","nobles"]`, `InterestRateBP=nil` (Marx states no Roman rate), `WageLabour=false` | Ch. 36 |
| Medieval Catholic Church | Church universities recognised legitimacy of interest for commercial loans; prohibited usury for consumption loans | Ch. 36 |
| Modern subordination | Under capitalism: usurer's capital = bank credit disciplined by general rate of profit; `Stage=StageSubordinated` | Ch. 36 |

## Invariants

1. `UsurersCapital.WageLabour == false` for `Stage == StageAntiquity` or `StageMediaeval`.
2. `UsyuryDevelopmentStage` must be one of the four defined constants.
3. `UsurersCapital.InterestRateBP` is nil (unstated) or >= 0; `HistoricalInterestRate.RateBP >= 0`.
4. `UsyurySubordination.SubordinatedTo == "industrial_capital"` for `Stage == StageSubordinated`.

## Scope

### New domain files
- `services/finance-service/internal/credit/precapitalist_usury.go` — `UsurersCapital`, `UsurersCapitalID`, `NewUsurersCapitalID()`, `PreCapitalistCreditForm`, `PreCapitalistCreditFormID`, `NewPreCapitalistCreditFormID()`, `UsyuryDevelopmentStage` consts, `UsyurySubordination`, `HistoricalInterestRate`

### New store methods
```go
CreateUsurersCapital(ctx, *UsurersCapital) error
GetUsurersCapital(ctx, UsurersCapitalID) (*UsurersCapital, error)
ListUsurersCapitals(ctx) ([]*UsurersCapital, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00056_v3_ch36_precapitalist_usury.sql`
- `services/finance-service/internal/store/migrations/00057_v3_ch36_seed.sql` — seed ID prefix `5eed000000000000003600`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/usurers-capital` | `handleCreateUsurersCapital` | Record a historical usury form |
| GET | `/v1/credit/usurers-capital` | `handleListUsurersCapitals` | Returns `[]` not `null` |
| GET | `/v1/credit/usurers-capital/{id}` | `handleGetUsurersCapital` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch36PreCapitalistRelationships.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch36", volume: 3, part: 5, circuitNode: ["M", "M_prime"], status: "pending" }`
- `web/src/types.ts`: mirror `UsurersCapital`, `PreCapitalistCreditForm`, `HistoricalInterestRate`
- `web/src/api.ts`: `createUsurersCapital`, `listUsurersCapitals`, `getUsurersCapital`

### docs/architecture.md
- Flip Ch. 36 row from `Pending` to `Done`
- Add `### Ch. 36 — Pre-Capitalist Relationships` section
