# EmployeeGrossEarnings

## Example Usage

```typescript
import { EmployeeGrossEarnings } from "@gusto/embedded-api-v-2026-12-01/models/components/earningsstatement.js";

let value: EmployeeGrossEarnings = {};
```

## Fields

| Field                                                       | Type                                                        | Required                                                    | Description                                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `name`                                                      | *string*                                                    | :heavy_minus_sign:                                          | The name of the earning, for example `Regular Hours`.       |
| `label`                                                     | *string*                                                    | :heavy_minus_sign:                                          | A label that describes the earning, for example `Salaried`. |
| `tooltip`                                                   | *string*                                                    | :heavy_minus_sign:                                          | Help text that explains the earning.                        |
| `rate`                                                      | *string*                                                    | :heavy_minus_sign:                                          | The pay rate as a display string, for example `$34.62`.     |
| `hours`                                                     | *components.Hours*                                          | :heavy_minus_sign:                                          | The hours for the earning.                                  |
| `amount`                                                    | *string*                                                    | :heavy_minus_sign:                                          | The amount for this payroll as a display string.            |
| `ytdAmount`                                                 | *string*                                                    | :heavy_minus_sign:                                          | The year-to-date amount as a display string.                |