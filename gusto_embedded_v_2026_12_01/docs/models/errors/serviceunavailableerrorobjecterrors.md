# ServiceUnavailableErrorObjectErrors

## Example Usage

```typescript
import { ServiceUnavailableErrorObjectErrors } from "@gusto/embedded-api-v-2026-12-01/models/errors/serviceunavailableerrorobject.js";

let value: ServiceUnavailableErrorObjectErrors = {
  errorKey: "<value>",
  category: "<value>",
};
```

## Fields

| Field                                                                                                                                  | Type                                                                                                                                   | Required                                                                                                                               | Description                                                                                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `errorKey`                                                                                                                             | *string*                                                                                                                               | :heavy_check_mark:                                                                                                                     | Specifies where the error occurs. Typically this key identifies the attribute/parameter related to the error.                          |
| `category`                                                                                                                             | *string*                                                                                                                               | :heavy_check_mark:                                                                                                                     | Specifies the type of error. The category provides error groupings and can be used to build custom error handling in your integration. |
| `message`                                                                                                                              | *string*                                                                                                                               | :heavy_minus_sign:                                                                                                                     | Provides details about the error - generally this message can be surfaced to an end user.                                              |