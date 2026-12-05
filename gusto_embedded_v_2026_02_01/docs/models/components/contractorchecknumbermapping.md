# ContractorCheckNumberMapping

## Example Usage

```typescript
import { ContractorCheckNumberMapping } from "@gusto/embedded-api-v-2026-02-01/models/components/contractorpaymentgroupcheck.js";

let value: ContractorCheckNumberMapping = {};
```

## Fields

| Field                                                                                                                    | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `contractorUuid`                                                                                                         | *string*                                                                                                                 | :heavy_minus_sign:                                                                                                       | The UUID for a contractor                                                                                                |
| `contractorPaymentUuid`                                                                                                  | *string*                                                                                                                 | :heavy_minus_sign:                                                                                                       | The UUID for the contractor payment                                                                                      |
| `checkNumber`                                                                                                            | *number*                                                                                                                 | :heavy_minus_sign:                                                                                                       | The check number for the relevant contractor payment. For `top`, this is the check's position in the generated document. |