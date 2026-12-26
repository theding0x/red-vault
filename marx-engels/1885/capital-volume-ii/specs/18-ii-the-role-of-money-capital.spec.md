---
volume: 2
chapter: 18
title: The Role of Money Capital
status: proposed
primary_service: simulation-engine
text: "[[18-ii-the-role-of-money-capital]]"
---

## Concepts → types

Ch. 18 examines the money-capital required to sustain social reproduction — how the aggregate money-supply must be apportioned across departments and capitalists for the circuit to keep flowing. It is preparatory work for the reproduction tables of Ch. 20–21.

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| Aggregate money-supply apportionment | `MoneySupplyApportionment` | type | `reproduction` (simulation-engine, extending Ch. 17 pkg) | `MoneySupplyApportionmentID`, `Period`, `TotalCirculatingMoneyPence Pence`, `DepartmentIReservePence Pence`, `DepartmentIIReservePence Pence`, `WageRotationFundPence Pence`, `IdleHoardPence Pence`. The four components sum to the total. |
| Apportionment identity | `MoneySupplyApportionmentID` | type | `reproduction` | `type MoneySupplyApportionmentID string`; 96-bit hex. |
| Department money-reserve (per department) | `DepartmentMoneyReserve` | type | `reproduction` | `DepartmentMoneyReserveID`, `Department CapitalDepartment`, `Period`, `ReservePence Pence`, `Purpose ReservePurpose`. Each department needs reserves to bridge production-time vs sale-time mismatches. |
| Department enum (introduced here, used everywhere in Ch. 20–21) | `CapitalDepartment` | type | `reproduction` | `type CapitalDepartment string`; constants `DepartmentI` (means of production), `DepartmentII` (articles of consumption). The fundamental two-department split. |
| Reserve purpose | `ReservePurpose` | type | `reproduction` | `type ReservePurpose string`; constants `PurposeWagePayment`, `PurposeMPPurchase`, `PurposeCapitalisation`, `PurposeInterDepartmentSettlement`. |
| Circulating money-mass (M·V = P·Q at the social level) | `CirculatingMoneyMass` | type | `reproduction` | `Period`, `MoneyStockPence Pence`, `VelocityPerYearBasisPoints int64`, `EffectiveCirculatingValuePence Pence` (= MoneyStockPence × Velocity / 10000). Marx's circulation-of-money equation translated to the social aggregate. |
| Money-velocity (turnovers of money per year) | `MoneyVelocity` | type | `reproduction` | `Period`, `MeasuredBasisPoints int64`. Higher velocity ⇒ less money-stock needed to circulate the same value of commodities. |
| Wage-rotation fund | `WageRotationFund` | type | `reproduction` | `Period`, `Pence Pence`, `TurnoverPerYearBasisPoints int64`. The portion of the social money-stock continuously rotating between capitalists paying wages and labourers buying Department II goods. |
| Inter-department settlement | `InterDepartmentSettlement` | type | `reproduction` | `Period`, `FromDepartment CapitalDepartment`, `ToDepartment CapitalDepartment`, `Pence Pence`, `Purpose InterDepartmentPurpose`. Records the money flows between the two departments that must balance for steady reproduction. |
| Inter-department purpose | `InterDepartmentPurpose` | type | `reproduction` | `type InterDepartmentPurpose string`; constants `PurposeI_v_plus_s_to_II_c` (Department I's variable+surplus money to Department II for consumption goods, which Department II uses to buy MP from Department I), `PurposeII_c_to_I_for_MP`. |
| Money-supply store contract | `MoneySupplyStore` | type | `store` (simulation-engine) | Interface: `CreateApportionment` / `RecordDepartmentReserve` / `RecordCirculatingMoneyMass` / `RecordWageRotationFund` / `RecordInterDepartmentSettlement` |

## Fixtures

All magnitudes below are **illustrative**. Ch. 18 gives no apportionment, no velocity and no model economy. Money is in pence at 240 to the pound.

- **§ (the canonical money-supply apportionment)** `MoneySupplyApportionment{TotalCirculatingMoneyPence: 2400000, DepartmentIReservePence: 960000, DepartmentIIReservePence: 840000, WageRotationFundPence: 480000, IdleHoardPence: 120000}` (£10,000 total, distributed as 40 + 35 + 20 + 5).

- **§ (department reserves, MP-purchase purpose)** Department I capitalists need a reserve to buy raw materials and labour-power on a continuous basis. `DepartmentMoneyReserve{Department: DepartmentI, Purpose: PurposeMPPurchase, ReservePence: 960000}`.

- **§ (department reserves, wage-payment purpose)** Department II capitalists need a reserve to pay wages weekly even though their products sell quarterly. `DepartmentMoneyReserve{Department: DepartmentII, Purpose: PurposeWagePayment, ReservePence: 480000}`.

- **§ (circulating-money equation)** With `EffectiveCirculatingValuePence = MoneyStockPence × Velocity`: if `MoneyStockPence = 2400000` and `VelocityPerYearBasisPoints = 100000` (= 10 turnovers per year), then `EffectiveCirculatingValuePence = 24000000` (£100,000 of annual value circulated by only £10,000 of money). Test fixture demonstrates the leverage.

- **§ (wage-rotation fund)** Capitalists pay £200,000 of annual wages from a rotating fund of £20,000 (a 10× turnover, weekly pay-cycle). `WageRotationFund{Pence: 4800000, TurnoverPerYearBasisPoints: 100000}` (n=10). The labourer immediately spends the wages on Department II goods; the money returns to a Department II capitalist who uses it to buy MP from Department I; the Department I capitalist pays his workers; the cycle continues.

- **§ (inter-department settlement, canonical)** Annual settlement: Department I has `v + s = £30,000` in money to spend; Department II has `c = £30,000` worth of MP to buy. The £30,000 flows Department I → Department II (workers and capitalists buying consumption goods) and then Department II → Department I (Department II capitalists buying MP). `InterDepartmentSettlement{From: DepartmentI, To: DepartmentII, Pence: 7200000, Purpose: PurposeI_v_plus_s_to_II_c}`. (This is exactly the I(v+s) ↔ II(c) equation that Ch. 20 will codify.)

## Invariants

- **Money-supply apportionment sums correctly:** `MoneySupplyApportionment.TotalCirculatingMoneyPence == DepartmentIReservePence + DepartmentIIReservePence + WageRotationFundPence + IdleHoardPence`. [§: implicit accounting balance.]

- **Effective circulating value equals money-stock times velocity:** `CirculatingMoneyMass.EffectiveCirculatingValuePence == MoneyStockPence × VelocityPerYearBasisPoints / 10000`. The familiar `M × V = P × Q` translated to integer basis-points. [§: Marx's restatement of Vol. I monetary theory at the social level.]

- **Higher velocity reduces the required money-stock proportionally:** for a fixed `EffectiveCirculatingValuePence`, `MoneyStockPence = EffectiveCirculatingValuePence × 10000 / VelocityPerYearBasisPoints`. A doubling of velocity halves the required money-stock. [§: Marx emphasises this as a structural property of social money-circulation.]

- **Wage-rotation fund turnover equals the wage-cycle frequency:** for a weekly wage-cycle, `WageRotationFund.TurnoverPerYearBasisPoints` is approximately `520000` (52 weeks × 10000); for a monthly wage-cycle, it's `120000`. Faster wage-cycles allow smaller wage-rotation funds. [§: implicit from the structural reproduction requirement.]

- **Inter-department settlements must balance over a year for steady reproduction:** `Σ InterDepartmentSettlement{From: DepartmentI, To: DepartmentII}.Pence == Σ InterDepartmentSettlement{From: DepartmentII, To: DepartmentI}.Pence` over the period. Any imbalance is recorded as a `RealisationPuzzle` reference back to Ch. 17. [§: implicit; the formal I(v+s) = II(c) balance is Ch. 20.]

- **Department I reserve must cover at least one MP-purchase cycle:** `DepartmentMoneyReserve{Department: DepartmentI, Purpose: PurposeMPPurchase}.ReservePence ≥ Department I MP-purchase per cycle`. Below this floor, MP procurement stalls and a `StageBlock{Reason: BlockMissingMeansOfProduction}` (Ch. 4) is triggered. [§: structural requirement for continuity.]

- **Idle hoard is non-zero in steady reproduction (the contingency buffer):** `IdleHoardPence > 0` is the normal case; capitalists hold a money cushion against unexpected outflows. A zero idle-hoard implies brittleness — any shock triggers a `StageBlock`. [§: Marx's note that capital must "form a reserve capital to cushion price fluctuations and enable him to wait for favorable buying and selling conditions" (Ch. 4).]

- **Department enum is exhaustive for Vol. II reproduction analysis:** `CapitalDepartment` has exactly two values; tertiary services, mixed industries, etc. are mapped to whichever department they primarily serve. Vol. III may introduce subdivisions; Vol. II treats them as binary. [§: Marx's methodological framing.]

- **Apportionment is recomputed per period:** `MoneySupplyApportionment` is keyed by `Period`; recomputing for the next period must respect any `CirculationSpeedImprovement` (Ch. 14) that has occurred in the interim — faster velocity may reduce required reserves. [§: implicit dynamic.]

## Scope

### This chapter builds

- Services: `simulation-engine` (primary — extends `internal/reproduction` from Ch. 17 with the money-supply machinery; schema migration `NNNNN_v2_ch18_money_supply.sql` + seed `NNNNN_v2_ch18_seed.sql`).
- New domain types: `MoneySupplyApportionment`, `MoneySupplyApportionmentID`, `DepartmentMoneyReserve`, `CapitalDepartment` (the foundational two-department enum), `ReservePurpose`, `CirculatingMoneyMass`, `MoneyVelocity`, `WageRotationFund`, `InterDepartmentSettlement`, `InterDepartmentPurpose`.
- New HTTP endpoints (all under `/v1/reproduction/money-supply`):
  - `POST /v1/reproduction/apportionments` — create a `MoneySupplyApportionment` for a period.
  - `POST /v1/reproduction/department-reserves` — register a `DepartmentMoneyReserve`.
  - `POST /v1/reproduction/circulating-money-mass` — record `MoneyStockPence` and velocity for a period.
  - `POST /v1/reproduction/wage-rotation-funds` — register a `WageRotationFund`.
  - `POST /v1/reproduction/inter-department-settlements` — record an `InterDepartmentSettlement`.
  - `GET /v1/reproduction/apportionments/{id}/balance-check` — verify the I↔II settlement balance over the period.
- React: extend `web/src/types.ts`; add a Vol. II Ch. 18 panel at `web/src/chapters/vol2/Ch18RoleOfMoneyCapital.tsx` showing
  1. A pie chart of the canonical `MoneySupplyApportionment` (40-35-20-5 split into the four components).
  2. The `M × V = P × Q` calculator: tweak `MoneyStockPence` and `VelocityPerYearBasisPoints`, see `EffectiveCirculatingValuePence` recompute.
  3. The wage-rotation-fund toy: change the wage-cycle from weekly to monthly to quarterly and see the required fund grow.
  4. A two-department flow diagram showing the I(v+s) ↔ II(c) money flow that Ch. 20 will codify, with the £30,000 settlement going both ways.
- Seed migration `NNNNN_v2_ch18_seed.sql`: one `MoneySupplyApportionment` row; four `DepartmentMoneyReserve` rows (Dept I MP-purchase, Dept I wage, Dept II MP-purchase, Dept II wage); one `CirculatingMoneyMass` row; one `WageRotationFund` row; two `InterDepartmentSettlement` rows (the I→II and II→I directions). Seed IDs use the `5eed00000000000000` magic-prefix convention with a `v2-ch18` suffix.

### Explicitly deferred to later chapters

- **Historical theories on social-capital reproduction** — Vol. II Ch. 19. Quesnay's *Tableau Économique*, Smith, and Ricardo.
- **Simple reproduction with full I(v+s) = II(c) demonstration** — Vol. II Ch. 20. Ch. 18 introduces the categories; Ch. 20 derives the equation.
- **Extended reproduction (accumulation) with department-specific growth rates** — Vol. II Ch. 21.
- **Credit system that substitutes promises for money** — Vol. III Part Five. Ch. 18 assumes metallic money throughout (Marx's explicit methodological choice in Ch. 4).
- **Gold-production as a source of new money** — partially covered in Ch. 17; the detailed monetary theory of gold is Vol. III.
- **Foreign trade as a money-supply influence** — out of scope.
- **The relation between social money-supply and price levels** — Vol. III's monetary theory.
- **State / fiscal money** (taxes, government spending) — out of scope.
- **Wage-cycle variation across industries** (weekly vs monthly vs quarterly) — flagged but not detailed; the canonical fixture uses weekly.
- **Money-as-store-of-value beyond the immediate reproduction cycle** (hoarding by capitalists for very long-term reasons) — Vol. III.
