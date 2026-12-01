# MinimumWage

Representation of a Minimum Wage

## Example Usage

```typescript
import { MinimumWage } from "@gusto/embedded-api-v-2026-12-01/models/components/minimumwage.js";
import { RFCDate } from "@gusto/embedded-api-v-2026-12-01/types/rfcdate.js";

let value: MinimumWage = {
  uuid: "59e47de5-1ac6-48c6-96d8-3e1ff2de405b",
  wage: "<value>",
  wageType: "<value>",
  effectiveDate: new RFCDate("2024-01-19"),
  authority: "<value>",
};
```

## Fields

| Field                                                                                                           | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `uuid`                                                                                                          | *string*                                                                                                        | :heavy_check_mark:                                                                                              | unique identifier of a minimum wage                                                                             |
| `wage`                                                                                                          | *string*                                                                                                        | :heavy_check_mark:                                                                                              | The wage rate for a minimum wage record. Represented as a decimal string with two decimal places, e.g. "15.00". |
| `wageType`                                                                                                      | *string*                                                                                                        | :heavy_check_mark:                                                                                              | The type of wage the minimum wage applies to, e.g. "Regular", "Regular-Industry-Specific".                      |
| `effectiveDate`                                                                                                 | [RFCDate](../../types/rfcdate.md)                                                                               | :heavy_check_mark:                                                                                              | The date the minimum wage rule is effective on.                                                                 |
| `authority`                                                                                                     | *string*                                                                                                        | :heavy_check_mark:                                                                                              | The governing authority that created the minimum wage, e.g. "City", "State", or "Federal".                      |
| `notes`                                                                                                         | *string*                                                                                                        | :heavy_minus_sign:                                                                                              | Description of parties the minimum wage applies to.                                                             |