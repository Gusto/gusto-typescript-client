# TreasuryTippedOccupationCode

## Example Usage

```typescript
import { TreasuryTippedOccupationCode } from "@gusto/embedded-api-v-2026-12-01/models/components/treasurytippedoccupationcode.js";

let value: TreasuryTippedOccupationCode = {
  code: "101",
  title: "Bartenders",
};
```

## Fields

| Field                                                                                                              | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        | Example                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `code`                                                                                                             | *string*                                                                                                           | :heavy_minus_sign:                                                                                                 | The 3-digit TTOC code.                                                                                             | 101                                                                                                                |
| `title`                                                                                                            | *string*                                                                                                           | :heavy_minus_sign:                                                                                                 | Short title for the occupation.                                                                                    | Bartenders                                                                                                         |
| `description`                                                                                                      | *string*                                                                                                           | :heavy_minus_sign:                                                                                                 | Full U.S. Treasury description of the occupation.                                                                  |                                                                                                                    |
| `category`                                                                                                         | [components.TreasuryTippedOccupationCodeCategory](../../models/components/treasurytippedoccupationcodecategory.md) | :heavy_minus_sign:                                                                                                 | Human-readable category name.                                                                                      |                                                                                                                    |