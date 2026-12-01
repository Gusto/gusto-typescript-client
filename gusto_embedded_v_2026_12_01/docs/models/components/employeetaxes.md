# EmployeeTaxes

## Example Usage

```typescript
import { EmployeeTaxes } from "@gusto/embedded-api-v-2026-12-01/models/components/earningsstatement.js";

let value: EmployeeTaxes = {};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `name`                                                                                                            | *string*                                                                                                          | :heavy_minus_sign:                                                                                                | The name of the tax.                                                                                              |
| `asterisk`                                                                                                        | *string*                                                                                                          | :heavy_minus_sign:                                                                                                | A footnote marker for the tax. This is an empty string when there is no footnote.                                 |
| `currentAmount`                                                                                                   | *string*                                                                                                          | :heavy_minus_sign:                                                                                                | The amount withheld in this payroll as a display string. This is `null` when there is no amount for this payroll. |
| `ytdAmount`                                                                                                       | *string*                                                                                                          | :heavy_minus_sign:                                                                                                | The amount withheld year to date as a display string.                                                             |
| `tooltip`                                                                                                         | *string*                                                                                                          | :heavy_minus_sign:                                                                                                | Help text that explains the tax.                                                                                  |