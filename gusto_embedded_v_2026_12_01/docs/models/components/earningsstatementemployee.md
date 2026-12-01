# EarningsStatementEmployee

The employee that the statement is for.

## Example Usage

```typescript
import { EarningsStatementEmployee } from "@gusto/embedded-api-v-2026-12-01/models/components/earningsstatement.js";

let value: EarningsStatementEmployee = {};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `name`                                                                                          | *string*                                                                                        | :heavy_minus_sign:                                                                              | The full name of the employee.                                                                  |
| `maskedSsn`                                                                                     | *string*                                                                                        | :heavy_minus_sign:                                                                              | The Social Security number with all but the last four digits masked, for example `XXX-XX-6789`. |
| `personalNote`                                                                                  | *string*                                                                                        | :heavy_minus_sign:                                                                              | A note to the employee that is printed on the statement.                                        |
| `address`                                                                                       | [components.EarningsStatementAddress](../../models/components/earningsstatementaddress.md)      | :heavy_minus_sign:                                                                              | An address printed on an earnings statement.                                                    |