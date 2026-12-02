# EarningsStatementCompany

The company that ran the payroll.

## Example Usage

```typescript
import { EarningsStatementCompany } from "@gusto/embedded-api-v-2026-12-01/models/components/earningsstatement.js";

let value: EarningsStatementCompany = {};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `name`                                                                                     | *string*                                                                                   | :heavy_minus_sign:                                                                         | The legal name of the company.                                                             |
| `tradeName`                                                                                | *string*                                                                                   | :heavy_minus_sign:                                                                         | The trade name of the company.                                                             |
| `address`                                                                                  | [components.EarningsStatementAddress](../../models/components/earningsstatementaddress.md) | :heavy_minus_sign:                                                                         | An address printed on an earnings statement.                                               |