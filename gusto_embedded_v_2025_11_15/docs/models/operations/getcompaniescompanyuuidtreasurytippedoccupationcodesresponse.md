# GetCompaniesCompanyUuidTreasuryTippedOccupationCodesResponse

## Example Usage

```typescript
import { GetCompaniesCompanyUuidTreasuryTippedOccupationCodesResponse } from "@gusto/embedded-api-v-2025-11-15/models/operations/getcompaniescompanyuuidtreasurytippedoccupationcodes.js";

let value: GetCompaniesCompanyUuidTreasuryTippedOccupationCodesResponse = {};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `httpMeta`                                                                                           | [components.HTTPMetadata](../../models/components/httpmetadata.md)                                   | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `treasuryTippedOccupationCodeList`                                                                   | [components.TreasuryTippedOccupationCode](../../models/components/treasurytippedoccupationcode.md)[] | :heavy_minus_sign:                                                                                   | Success — filtered by category                                                                       |