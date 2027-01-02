# TreasuryTippedOccupationCodes

## Example Usage

```typescript
import { TreasuryTippedOccupationCodes } from "@gusto/embedded-api-v-2025-11-15/models/components/job.js";

let value: TreasuryTippedOccupationCodes = {};
```

## Fields

| Field                                                                                                                            | Type                                                                                                                             | Required                                                                                                                         | Description                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `code`                                                                                                                           | *string*                                                                                                                         | :heavy_minus_sign:                                                                                                               | One of the valid TTOC code strings (e.g., "101"). Null on a future entry means the code is scheduled to be cleared on that date. |
| `effectiveDate`                                                                                                                  | [RFCDate](../../types/rfcdate.md)                                                                                                | :heavy_minus_sign:                                                                                                               | The date this code takes effect, in ISO 8601 format (YYYY-MM-DD).                                                                |