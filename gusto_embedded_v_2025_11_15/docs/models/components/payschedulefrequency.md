# PayScheduleFrequency

The frequency that employees on this pay schedule are paid with Gusto.

READ-ONLY in responses. Possible values:

- `Every week`: Employees are paid weekly.
- `Every other week`: Employees are paid bi-weekly (every two weeks).
- `Twice per month`: Employees are paid twice per month. The explicit pay-day fields always represent pay days; explicit period-end fields are populated only for flexible schedules. Legacy day_1/day_2 retain their historical values.
- `Monthly`: Employees are paid once per month; use day_1 for the pay day.
- `Quarterly`: Employees are paid every three months.
- `Annually`: Employees are paid once per year.


## Example Usage

```typescript
import { PayScheduleFrequency } from "@gusto/embedded-api-v-2025-11-15/models/components/payschedulefrequency.js";

let value: PayScheduleFrequency = "Twice per month";
```

## Values

```typescript
"Every week" | "Every other week" | "Twice per month" | "Monthly" | "Quarterly" | "Annually"
```