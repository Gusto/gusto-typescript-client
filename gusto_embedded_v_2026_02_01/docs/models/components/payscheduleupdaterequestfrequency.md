# PayScheduleUpdateRequestFrequency

The frequency that employees on this pay schedule are paid with Gusto. Only weekly, bi-weekly, twice per month, and monthly are supported on create and update.

- `Every week`: Weekly pay.
- `Every other week`: Biweekly pay.
- `Twice per month`: Two pay dates per month. Provide first_pay_period_pay_day and second_pay_period_pay_day for a regular schedule, and add first_pay_period_end_day and second_pay_period_end_day for a flexible schedule. Legacy day_1/day_2 are still accepted separately. Use 31 for the last day of the month.
- `Monthly`: One pay date per month; require day_1 (1-31).


## Example Usage

```typescript
import { PayScheduleUpdateRequestFrequency } from "@gusto/embedded-api-v-2026-02-01/models/components/payscheduleupdaterequest.js";

let value: PayScheduleUpdateRequestFrequency = "Twice per month";
```

## Values

```typescript
"Every week" | "Every other week" | "Twice per month" | "Monthly"
```