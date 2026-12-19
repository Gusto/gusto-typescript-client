# BreakPolicyEmployeesBody

Request body for assigning employees to, or removing employees from, a break policy.

## Example Usage

```typescript
import { BreakPolicyEmployeesBody } from "@gusto/embedded-api-v-2025-11-15/models/components/breakpolicyemployeesbody.js";

let value: BreakPolicyEmployeesBody = {
  version: "56d00c178bc7393b2a206ed6a86afcb4",
  employees: [
    {
      uuid: "f331360a-b258-46f1-8fd0-b05d0df1a597",
    },
  ],
};
```

## Fields

| Field                                                                                                                                                             | Type                                                                                                                                                              | Required                                                                                                                                                          | Description                                                                                                                                                       | Example                                                                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `version`                                                                                                                                                         | *string*                                                                                                                                                          | :heavy_check_mark:                                                                                                                                                | The current version of the object. See the [versioning guide](https://docs.gusto.com/embedded-payroll/docs/idempotency) for information on how to use this field. | 56d00c178bc7393b2a206ed6a86afcb4                                                                                                                                  |
| `employees`                                                                                                                                                       | [components.BreakPolicyEmployeesBodyEmployees](../../models/components/breakpolicyemployeesbodyemployees.md)[]                                                    | :heavy_check_mark:                                                                                                                                                | Employees to assign or remove.                                                                                                                                    |                                                                                                                                                                   |