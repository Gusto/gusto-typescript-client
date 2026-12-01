# EarningsStatementAddress

An address printed on an earnings statement.

## Example Usage

```typescript
import { EarningsStatementAddress } from "@gusto/embedded-api-v-2026-12-01/models/components/earningsstatementaddress.js";

let value: EarningsStatementAddress = {};
```

## Fields

| Field                                  | Type                                   | Required                               | Description                            |
| -------------------------------------- | -------------------------------------- | -------------------------------------- | -------------------------------------- |
| `street1`                              | *string*                               | :heavy_minus_sign:                     | The first line of the street address.  |
| `street2`                              | *string*                               | :heavy_minus_sign:                     | The second line of the street address. |
| `city`                                 | *string*                               | :heavy_minus_sign:                     | The city.                              |
| `state`                                | *string*                               | :heavy_minus_sign:                     | The two-letter state code.             |
| `zip`                                  | *string*                               | :heavy_minus_sign:                     | The ZIP code.                          |
| `country`                              | *string*                               | :heavy_minus_sign:                     | The country.                           |