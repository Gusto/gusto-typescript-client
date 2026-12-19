# PutTimeTrackingBreakPoliciesBreakPolicyUuidRequest

## Example Usage

```typescript
import { PutTimeTrackingBreakPoliciesBreakPolicyUuidRequest } from "@gusto/embedded-api-v-2026-02-01/models/operations/puttimetrackingbreakpoliciesbreakpolicyuuid.js";

let value: PutTimeTrackingBreakPoliciesBreakPolicyUuidRequest = {
  breakPolicyUuid: "<id>",
  breakPolicyUpdateBody: {
    version: "56d00c178bc7393b2a206ed6a86afcb4",
    name: "<value>",
    rules: [
      {
        isPaid: false,
        breakDurationInMinutes: 775535,
        forHoursWorkedInMinutes: 678336,
      },
    ],
  },
};
```

## Fields

| Field                                                                                                                                                                                                                        | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xGustoAPIVersion`                                                                                                                                                                                                           | [operations.PutTimeTrackingBreakPoliciesBreakPolicyUuidHeaderXGustoAPIVersion](../../models/operations/puttimetrackingbreakpoliciesbreakpolicyuuidheaderxgustoapiversion.md)                                                 | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `breakPolicyUuid`                                                                                                                                                                                                            | *string*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the break policy                                                                                                                                                                                                     |
| `breakPolicyUpdateBody`                                                                                                                                                                                                      | [components.BreakPolicyUpdateBody](../../models/components/breakpolicyupdatebody.md)                                                                                                                                         | :heavy_check_mark:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |