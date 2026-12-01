# Footer

Flags that control the footer notes on the statement.

## Example Usage

```typescript
import { Footer } from "@gusto/embedded-api-v-2026-12-01/models/components/earningsstatement.js";

let value: Footer = {};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `imputedPayInfo`                                                        | *boolean*                                                               | :heavy_minus_sign:                                                      | Whether income tax was adjusted for imputed pay.                        |
| `showHelpCenterLink`                                                    | *boolean*                                                               | :heavy_minus_sign:                                                      | Whether the statement shows a link to the overtime help center article. |
| `hasCustomWithholding`                                                  | *boolean*                                                               | :heavy_minus_sign:                                                      | Whether the employee has a custom withholding.                          |
| `hasBenefitCorrection`                                                  | *boolean*                                                               | :heavy_minus_sign:                                                      | Whether a benefit correction applies to this statement.                 |