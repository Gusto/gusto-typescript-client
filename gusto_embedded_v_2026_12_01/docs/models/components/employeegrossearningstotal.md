# EmployeeGrossEarningsTotal

The totals row for gross earnings, including imputed pay.

## Example Usage

```typescript
import { EmployeeGrossEarningsTotal } from "@gusto/embedded-api-v-2026-12-01/models/components/earningsstatement.js";

let value: EmployeeGrossEarningsTotal = {};
```

## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `name`                                                       | *string*                                                     | :heavy_minus_sign:                                           | The row name, `Totals`.                                      |
| `hours`                                                      | *components.EarningsStatementHours*                          | :heavy_minus_sign:                                           | The total hours for the payroll.                             |
| `amount`                                                     | *string*                                                     | :heavy_minus_sign:                                           | The total gross amount for this payroll as a display string. |
| `ytdAmount`                                                  | *string*                                                     | :heavy_minus_sign:                                           | The total year-to-date gross amount as a display string.     |