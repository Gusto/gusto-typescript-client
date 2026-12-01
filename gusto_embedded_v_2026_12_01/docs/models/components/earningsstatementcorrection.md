# EarningsStatementCorrection

A correction applied to a benefit deduction or employer contribution. Empty when there is no correction.

## Example Usage

```typescript
import { EarningsStatementCorrection } from "@gusto/embedded-api-v-2026-12-01/models/components/earningsstatementcorrection.js";

let value: EarningsStatementCorrection = {};
```

## Fields

| Field                             | Type                              | Required                          | Description                       |
| --------------------------------- | --------------------------------- | --------------------------------- | --------------------------------- |
| `type`                            | *string*                          | :heavy_minus_sign:                | The kind of correction.           |
| `baseAmount`                      | *number*                          | :heavy_minus_sign:                | The amount before the correction. |
| `correctionAmount`                | *number*                          | :heavy_minus_sign:                | The correction amount.            |