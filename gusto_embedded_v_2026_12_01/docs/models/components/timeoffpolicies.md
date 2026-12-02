# TimeOffPolicies

## Example Usage

```typescript
import { TimeOffPolicies } from "@gusto/embedded-api-v-2026-12-01/models/components/earningsstatement.js";

let value: TimeOffPolicies = {};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `name`                                                     | *string*                                                   | :heavy_minus_sign:                                         | The name of the time off policy.                           |
| `details`                                                  | [components.Details](../../models/components/details.md)[] | :heavy_minus_sign:                                         | The balance lines for the policy.                          |