# CompanyTaxes

## Example Usage

```typescript
import { CompanyTaxes } from "@gusto/embedded-api-v-2026-12-01/models/components/earningsstatement.js";

let value: CompanyTaxes = {};
```

## Fields

| Field                                                                                                         | Type                                                                                                          | Required                                                                                                      | Description                                                                                                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `name`                                                                                                        | *string*                                                                                                      | :heavy_minus_sign:                                                                                            | The name of the tax.                                                                                          |
| `currentAmount`                                                                                               | *string*                                                                                                      | :heavy_minus_sign:                                                                                            | The amount paid in this payroll as a display string. This is `null` when there is no amount for this payroll. |
| `ytdAmount`                                                                                                   | *string*                                                                                                      | :heavy_minus_sign:                                                                                            | The amount paid year to date as a display string.                                                             |
| `tooltip`                                                                                                     | *string*                                                                                                      | :heavy_minus_sign:                                                                                            | Help text that explains the tax.                                                                              |