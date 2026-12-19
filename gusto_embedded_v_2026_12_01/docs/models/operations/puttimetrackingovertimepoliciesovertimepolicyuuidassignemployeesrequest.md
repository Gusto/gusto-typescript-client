# PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesRequest

## Example Usage

```typescript
import { PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesRequest } from "@gusto/embedded-api-v-2026-12-01/models/operations/puttimetrackingovertimepoliciesovertimepolicyuuidassignemployees.js";

let value:
  PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesRequest = {
    overtimePolicyUuid: "<id>",
    overtimePolicyAssignEmployeesBody: {
      version: "56d00c178bc7393b2a206ed6a86afcb4",
      employees: [
        {
          uuid: "d9f0fdf5-ed45-4836-8404-5f0302e92512",
        },
      ],
    },
  };
```

## Fields

| Field                                                                                                                                                                                                                        | Type                                                                                                                                                                                                                         | Required                                                                                                                                                                                                                     | Description                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xGustoAPIVersion`                                                                                                                                                                                                           | [operations.PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesHeaderXGustoAPIVersion](../../models/operations/puttimetrackingovertimepoliciesovertimepolicyuuidassignemployeesheaderxgustoapiversion.md)       | :heavy_minus_sign:                                                                                                                                                                                                           | Determines the date-based API version associated with your API call. If none is provided, your application's [minimum API version](https://docs.gusto.com/embedded-payroll/docs/api-versioning#minimum-api-version) is used. |
| `overtimePolicyUuid`                                                                                                                                                                                                         | *string*                                                                                                                                                                                                                     | :heavy_check_mark:                                                                                                                                                                                                           | UUID of the overtime policy                                                                                                                                                                                                  |
| `overtimePolicyAssignEmployeesBody`                                                                                                                                                                                          | [components.OvertimePolicyAssignEmployeesBody](../../models/components/overtimepolicyassignemployeesbody.md)                                                                                                                 | :heavy_check_mark:                                                                                                                                                                                                           | N/A                                                                                                                                                                                                                          |