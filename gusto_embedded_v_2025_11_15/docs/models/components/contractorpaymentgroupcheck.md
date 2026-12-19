# ContractorPaymentGroupCheck

## Example Usage

```typescript
import { ContractorPaymentGroupCheck } from "@gusto/embedded-api-v-2025-11-15/models/components/contractorpaymentgroupcheck.js";

let value: ContractorPaymentGroupCheck = {};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `contractorPaymentGroupUuid`                                                                         | *string*                                                                                             | :heavy_minus_sign:                                                                                   | A unique identifier of the contractor payment group.                                                 |
| `printingFormat`                                                                                     | *string*                                                                                             | :heavy_minus_sign:                                                                                   | The format the checks will be printed.                                                               |
| `startingCheckNumber`                                                                                | *number*                                                                                             | :heavy_minus_sign:                                                                                   | The starting check number for the checks being printed.                                              |
| `requestUuid`                                                                                        | *string*                                                                                             | :heavy_minus_sign:                                                                                   | A unique identifier of the Generated Document request                                                |
| `status`                                                                                             | *string*                                                                                             | :heavy_minus_sign:                                                                                   | Current status of the Generated Document                                                             |
| `contractorCheckNumberMapping`                                                                       | [components.ContractorCheckNumberMapping](../../models/components/contractorchecknumbermapping.md)[] | :heavy_minus_sign:                                                                                   | An array mapping each contractor payment to its check number                                         |