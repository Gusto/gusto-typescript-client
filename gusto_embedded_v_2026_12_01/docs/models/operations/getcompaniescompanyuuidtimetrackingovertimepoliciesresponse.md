# GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse

## Example Usage

```typescript
import { GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse } from "@gusto/embedded-api-v-2026-12-01/models/operations/getcompaniescompanyuuidtimetrackingovertimepolicies.js";

let value: GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse = {};
```

## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `httpMeta`                                                               | [components.HTTPMetadata](../../models/components/httpmetadata.md)       | :heavy_check_mark:                                                       | N/A                                                                      |
| `overtimePolicyList`                                                     | [components.OvertimePolicy](../../models/components/overtimepolicy.md)[] | :heavy_minus_sign:                                                       | OK                                                                       |