# GetTaxFilingsResponse

## Example Usage

```typescript
import { GetTaxFilingsResponse } from "@gusto/embedded-api-v-2026-06-15/models/operations/gettaxfilings.js";

let value: GetTaxFilingsResponse = {};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `httpMeta`                                                         | [components.HTTPMetadata](../../models/components/httpmetadata.md) | :heavy_check_mark:                                                 | N/A                                                                |
| `taxFilingList`                                                    | [components.TaxFiling](../../models/components/taxfiling.md)[]     | :heavy_minus_sign:                                                 | Example response                                                   |