---
chapter: 34
title: "The Currency Principle and the English Bank Legislation of 1844"
volume: III
part: V
status: pending
primary_service: finance-service
text: marx-engels/1894/capital-volume-iii/texts/34-the-currency-principle-and-the-english-bank-legislation-of-1844.md
---

# Ch. 34 — The Currency Principle and the English Bank Legislation of 1844

## Summary

The Currency School (Overstone, Torrens, Norman) applied Ricardo's quantity theory to argue that note issue must mechanically mirror gold flows: gold in → issue more notes; gold out → withdraw notes. This became law in Peel's Bank Act of 1844, which divided the Bank of England into an issue department (note-issuing, backed by gold) and a banking department (ordinary banking operations). The Act intensified crises by restricting note supply precisely when most needed, forcing hoarding and panic. It was suspended in both 1847 and 1857 crises, exposing its failure. The Banking School (Tooke, Fullarton) rebutted the Currency Principle but incompletely. Hubbard empirically shows gold movements do not correlate with commodity prices — they track interest rates, not price levels.

## Concepts → Go types

| Concept | Go type | Package | Notes |
|---------|---------|---------|-------|
| Bank act regime | `BankActRegime` | `credit` | `int` enum: `RegimePreAct1844=1`, `RegimeAct1844=2`, `RegimeSuspended=3` |
| Note issue constraint | `NoteIssueConstraint` | `credit` | Legal maximum note issue; `MaxNotes`, `GoldBacking`, `UnbackedLimit`; all pence |
| Note issue constraint ID | `NoteIssueConstraintID` | `credit` | `string`; 96-bit hex via `NewNoteIssueConstraintID()` |
| Bank department | `BankDepartment` | `credit` | `int` enum: `DeptIssue=1`, `DeptBanking=2` — Bank Act separates these |
| Currency principle analysis | `CurrencyPrincipleAnalysis` | `credit` | Records gold inflow/outflow vs commodity price to test currency theory |
| Currency principle analysis ID | `CurrencyPrincipleAnalysisID` | `credit` | `string`; 96-bit hex via `NewCurrencyPrincipleAnalysisID()` |
| Gold drain | `GoldDrain` | `credit` | Outflow from the reserve; `Amount` pence; `IsExport bool` (false = domestic drain); inflows are not drains |

## Fixtures (Marx's examples)

| Name | Values | Source |
|------|--------|--------|
| Bank Act 1844 — issue department | `GoldBacking=14000000` p×100 (£14m securities unbacked), `MaxUnbacked=14000000` p×100; gold 1:1 note beyond that; banking dept. reserve = surplus notes | Ch. 34 |
| Crisis Oct 1847 | `Phase=PhaseCrisis`, `Regime=RegimeAct1844`; banking dept. near bankruptcy; govt suspends Act Oct 25; crisis eases; `NotesBeyondMax ≈ 0` (mere threat of issue sufficed) | Ch. 34 |
| Crisis Nov 1857 | `Regime=RegimeSuspended`; `NotesBeyondMax=488830` p×100 daily average (£488,830 above legal max for 17 days) | Ch. 34 |
| Hubbard tables 1834-1843 | 15 commodities (cotton, wool, sugar, etc.): prices move independently of gold reserve; interest rate tracks gold reserve | Ch. 34 |

## Invariants

1. `NoteIssueConstraint.MaxNotes == GoldBacking + UnbackedLimit` (under Act of 1844 and its suspension). Before the Act there was no statutory maximum: `UnbackedLimit == 0` and `MaxNotes == 0` meaning none.
2. `BankActRegime` must be one of the three defined constants.
3. `BankDepartment` must be one of the two defined constants.
4. `GoldDrain.Amount >= 0`.
5. `CurrencyPrincipleAnalysis.GoldDrainCorrelatesWithPrices == false` — empirical refutation (Hubbard finding).

## Scope

### New domain files
- `services/finance-service/internal/credit/currency_principle.go` — `BankActRegime` consts, `NoteIssueConstraint`, `NoteIssueConstraintID`, `NewNoteIssueConstraintID()`, `BankDepartment` consts, `CurrencyPrincipleAnalysis`, `CurrencyPrincipleAnalysisID`, `NewCurrencyPrincipleAnalysisID()`, `GoldDrain`

### New store methods
```go
CreateNoteIssueConstraint(ctx, *NoteIssueConstraint) error
GetNoteIssueConstraint(ctx, NoteIssueConstraintID) (*NoteIssueConstraint, error)
ListNoteIssueConstraints(ctx) ([]*NoteIssueConstraint, error)
```

### New migrations
- `services/finance-service/internal/store/migrations/00052_v3_ch34_currency_principle.sql`
- `services/finance-service/internal/store/migrations/00053_v3_ch34_seed.sql` — seed ID prefix `5eed000000000000003400`

### New HTTP endpoints
| Method | Path | Handler | Notes |
|--------|------|---------|-------|
| POST | `/v1/credit/note-issue-constraints` | `handleCreateNoteIssueConstraint` | Record a note issue constraint regime |
| GET | `/v1/credit/note-issue-constraints` | `handleListNoteIssueConstraints` | Returns `[]` not `null` |
| GET | `/v1/credit/note-issue-constraints/{id}` | `handleGetNoteIssueConstraint` | 404 on missing |

### New React
- `web/src/chapters/vol3/Ch34CurrencyPrinciple.tsx`
- `web/src/chapters/registry.ts`: add `{ id: "v3-ch34", volume: 3, part: 5, circuitNode: ["M"], status: "pending" }`
- `web/src/types.ts`: mirror `NoteIssueConstraint`, `CurrencyPrincipleAnalysis`, `GoldDrain`
- `web/src/api.ts`: `createNoteIssueConstraint`, `listNoteIssueConstraints`, `getNoteIssueConstraint`

### docs/architecture.md
- Flip Ch. 34 row from `Pending` to `Done`
- Add `### Ch. 34 — Currency Principle and Bank Act of 1844` section

## Amendment: capital-simulator#596

- `CurrencyPrincipleAnalysis.InterestRunsCounterToGold()` states Hubbard's positive law: gold out, interest up; gold in, interest down.

## Amendment: capital-simulator#630

- `IssueAccount.Drain(GoldDrain)`: issuable notes fall pound for pound out of the banking reserve; the reserve can be exhausted while the issue department still holds metal.
