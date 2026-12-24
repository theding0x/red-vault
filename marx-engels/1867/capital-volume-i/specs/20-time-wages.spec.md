---
chapter: 20
title: Time-Wages
status: proposed
primary_service: agent-service
text: "[[20-time-wages]]"
---

## Concepts → types

| Marx term | Go identifier | Kind | Package | Notes |
|---|---|---|---|---|
| daily value of labour-power | `DailyLabourPowerValue` | type | `agent` | `Pence int64` — monetary expression of necessary labour-time |
| price of the working-hour | `HourlyPriceOfLabour` | type | `agent` | `Numerator int64; Denominator int64` — rational fraction: daily value / normal-day hours; kept exact to avoid rounding |
| normal working day | `WorkingDayMinutes` | type | `agent` | `Minutes LabourMinutes` — the average or customary day that fixes the price of the hour |
| hours actually employed | `MinutesEmployed` | field | `agent` | `LabourMinutes` — time worked at the normal hour's price; may fall short of or exceed the normal day; 0 means no employment |
| exact money amount | `ExactPence` | type | `agent` | `Numerator int64; Denominator int64` — reduced fraction of pence |
| nominal wage | `NominalWage` | type | `agent` | `Pence int64` — actual money received for the period |
| overtime hours | `OvertimeHours` | type | `agent` | `Hours int64` — hours beyond the normal working day |
| overtime rate | `OvertimeRatePence` | type | `agent` | `Pence int64` — extra pay per overtime hour (often > normal hourly rate) |
| wage period | `WagePeriod` | type | `agent` | `string` — `"daily"` or `"weekly"` |
| working session | `WorkingSession` | type | `agent` | Holds `AgentID AgentID; DailyLabourPowerValue DailyLabourPowerValue; WorkingDayMinutes WorkingDayMinutes; MinutesEmployed LabourMinutes; OvertimeHours OvertimeHours; OvertimeRatePence OvertimeRatePence; WagePeriod WagePeriod` |
| compute hourly price | `ComputeHourlyPrice` | func | `agent` | `func(dailyValue DailyLabourPowerValue, normal WorkingDayMinutes) HourlyPriceOfLabour` — rational fraction; never rounds |
| compute ordinary pay | `ComputeOrdinaryPay` | func | `agent` | `func(s WorkingSession) ExactPence` — daily value × minutes employed / normal minutes; never rounds |
| compute session wage | `ComputeSessionWage` | func | `agent` | `func(s WorkingSession) NominalWage` — ordinary pay rounded half-up once, plus overtime |

## Fixtures

- **§ unit measure** `"daily value of labour-power 3s., working-day 12 hours → price of 1 hour = 3/12 = 3d."` → `ComputeHourlyPrice(DailyLabourPowerValue{36}, WorkingDayMinutes{720}) == HourlyPriceOfLabour{Numerator:36, Denominator:12}` which simplifies to 3 pence per hour
- **§ 10-hour day** `"if the working-day is 10 hours ... price of working-hour is 3⅗d."` → `ComputeHourlyPrice(DailyLabourPowerValue{36}, WorkingDayMinutes{600}) == HourlyPriceOfLabour{36, 10}` (18/5 pence, not rounded)
- **§ 15-hour day** `"rises to 15 hours"` → `ComputeHourlyPrice(DailyLabourPowerValue{36}, WorkingDayMinutes{900}) == HourlyPriceOfLabour{36, 15}` (12/5 pence)
- **§ price constant, wage rises** `"If the labourer ... works 12 hours, the price of labour remaining the same, his daily wage now rises to 3 shillings 7 1/5 d."` → normal day 600, employed 720, 36d → `ComputeOrdinaryPay == ExactPence{216, 5}`, `ComputeSessionWage == NominalWage{43}`
- **§ insufficient employment** `"only 6 or 8 hours, he receives, with this price of labour, only 2s. or 1s. 6d. a day"` → normal day 720, employed 480 → 24d; employed 360 → 18d
- **§ nominal wage stable, price falls** with 10-hour day at 3s. nominal → price is 3⅗d.; extend to 12 hours keeping 3s. nominal → price falls to 3d. — hourly price drops even though total pay is unchanged
- **§ overtime** extra pay at 4d./hour when normal is 3d. — capitalist still extracts unpaid labour at overtime rate: `4d. = value-product of 2/3 hour` vs. full hour worked; `ComputeSessionWage` reflects the nominal amount only

## Invariants

- `ComputeHourlyPrice(v, d)` equals `v.Pence` divided by the normal day in hours, as an exact fraction; no rounding at this layer
- With the daily value fixed, a longer normal day gives a strictly lower hourly price
- `ComputeOrdinaryPay(s) == s.DailyLabourPowerValue.Pence * s.MinutesEmployed / s.WorkingDayMinutes` as an exact fraction: the hour's price times the hours employed
- `ComputeSessionWage(s).Pence == roundHalfUp(ComputeOrdinaryPay(s)) + s.OvertimeHours.Hours * s.OvertimeRatePence.Pence`; rounding happens once, on the total ordinary pay
- `s.MinutesEmployed == s.WorkingDayMinutes` implies ordinary pay equals the daily value, whatever the length of the normal day
- `s.OvertimeHours > 0` requires `s.MinutesEmployed == s.WorkingDayMinutes`: overtime begins where the normal day ends
- Overtime hours add to nominal earnings but do not change the hourly price of normal hours

## Scope

### This chapter builds
- Services: `agent-service`
- New domain types:
  - `DailyLabourPowerValue` — `Pence int64`; daily money value of the agent's labour-power
  - `HourlyPriceOfLabour` — `Numerator, Denominator int64`; exact rational fraction; add `AsFloat() float64` helper
  - `WorkingDayMinutes` — `Minutes LabourMinutes`; the normal working day that fixes the hour's price
  - `OvertimeHours` — `Hours int64`; extension beyond the normal day
  - `OvertimeRatePence` — `Pence int64`; per-hour pay for overtime
  - `WagePeriod` — `string`; `"daily"` or `"weekly"`
  - `WorkingSession` — composite record grouping all time-wage inputs; persisted
- New functions:
  - `ComputeHourlyPrice(v DailyLabourPowerValue, m WorkingDayMinutes) HourlyPriceOfLabour` — pure; exact fraction
  - `ComputeOrdinaryPay(s WorkingSession) ExactPence` — pure; exact pay for the hours employed
  - `ComputeSessionWage(s WorkingSession) NominalWage` — total nominal earnings including overtime
- New HTTP endpoints:
  - `POST /v1/time-wages/hourly-price` — stateless; returns `HourlyPriceOfLabour` as `{numerator, denominator, as_float}`
  - `POST /v1/time-wages/sessions` — create a working session record
  - `GET /v1/time-wages/sessions/{id}` — retrieve session with computed nominal wage
  - Session and nominal-wage requests take `minutes_employed` (omitted means the normal day); responses carry `ordinary_pay_exact`
- Migration: `00006_ch20_time_wage_sessions.sql` — `time_wage_sessions` table; `00047_v1_ch20_minutes_employed.sql` adds `minutes_employed`
- React: add a "Ch. 20 — Time-Wages" panel; inputs for daily value, normal hours, hours employed, overtime hours, overtime rate; display hourly price (as fraction and decimal) and total nominal wage; highlight that a longer day lowers the price per hour even when total pay holds steady

### Explicitly deferred to later chapters
- Employment of fewer than six days in a week — sessions are measured in minutes only
- Piece-wages — the other fundamental wage form; deferred to Ch. 21
- Legal limitation of the working day as a mechanism to fix the normal working day — discussed in Ch. 10 (working day) and touched here but no new model required
- Minimum-wage / subsistence floor enforcement — mentioned but requires a labour-market model not yet in scope
