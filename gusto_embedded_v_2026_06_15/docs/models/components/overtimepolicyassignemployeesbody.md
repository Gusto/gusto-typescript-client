# OvertimePolicyAssignEmployeesBody

Request body for assigning employees to an overtime policy.

## Example Usage

```typescript
import { OvertimePolicyAssignEmployeesBody } from "@gusto/embedded-api-v-2026-06-15/models/components/overtimepolicyassignemployeesbody.js";

let value: OvertimePolicyAssignEmployeesBody = {
  version: "56d00c178bc7393b2a206ed6a86afcb4",
  employees: [],
};
```

## Fields

| Field                                                                                                                                                              | Type                                                                                                                                                               | Required                                                                                                                                                           | Description                                                                                                                                                        | Example                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `version`                                                                                                                                                          | *string*                                                                                                                                                           | :heavy_check_mark:                                                                                                                                                 | The current version of the object. See the [versioning guide](https://docs.gusto.com/embedded-payroll/docs/idempotency) for information on how to use this field.  | 56d00c178bc7393b2a206ed6a86afcb4                                                                                                                                   |
| `employees`                                                                                                                                                        | [components.OvertimePolicyAssignEmployeesBodyEmployees](../../models/components/overtimepolicyassignemployeesbodyemployees.md)[]                                   | :heavy_check_mark:                                                                                                                                                 | Employees to assign. Each employee is moved off the overtime policy they are currently assigned to. Only hourly and salaried non-exempt employees can be assigned. |                                                                                                                                                                    |