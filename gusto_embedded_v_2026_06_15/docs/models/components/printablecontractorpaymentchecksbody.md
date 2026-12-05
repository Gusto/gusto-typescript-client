# PrintableContractorPaymentChecksBody

Request body for generating printable contractor payment checks.

## Example Usage

```typescript
import { PrintableContractorPaymentChecksBody } from "@gusto/embedded-api-v-2026-06-15/models/components/printablecontractorpaymentchecksbody.js";

let value: PrintableContractorPaymentChecksBody = {
  printingFormat: "top",
};
```

## Fields

| Field                                                                                                                                                                                                 | Type                                                                                                                                                                                                  | Required                                                                                                                                                                                              | Description                                                                                                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `printingFormat`                                                                                                                                                                                      | [components.PrintableContractorPaymentChecksBodyPrintingFormat](../../models/components/printablecontractorpaymentchecksbodyprintingformat.md)                                                        | :heavy_check_mark:                                                                                                                                                                                    | The type of check stock being printed. Check the "Types of check stock" section in this [link](https://support.gusto.com/article/999877761000000/Pay-your-team-by-check) for more info on check types |
| `startingCheckNumber`                                                                                                                                                                                 | *number*                                                                                                                                                                                              | :heavy_minus_sign:                                                                                                                                                                                    | The starting check number we will start generating checks from. Use to override the sequence that will be used to generate check numbers. Only allowed when printing_format is bottom.                |