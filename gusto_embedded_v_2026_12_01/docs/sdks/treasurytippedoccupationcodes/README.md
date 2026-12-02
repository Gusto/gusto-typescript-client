# TreasuryTippedOccupationCodes

## Overview

### Available Operations

* [getCompaniesCompanyUuidTreasuryTippedOccupationCodes](#getcompaniescompanyuuidtreasurytippedoccupationcodes) - Get Treasury Tipped Occupation Codes

## getCompaniesCompanyUuidTreasuryTippedOccupationCodes

Returns the full list of 71 U.S. Treasury Tipped Occupation Codes (TTOCs),
optionally filtered by category. Reference data; the response is identical
across companies and cached for one day (Cache-Control: max-age=86400).

scope: `jobs:read`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get-companies-company_uuid-treasury_tipped_occupation_codes" method="get" path="/v1/companies/{company_uuid}/treasury_tipped_occupation_codes" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-12-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.treasuryTippedOccupationCodes.getCompaniesCompanyUuidTreasuryTippedOccupationCodes({
    companyUuid: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-12-01/core.js";
import {
  treasuryTippedOccupationCodesGetCompaniesCompanyUuidTreasuryTippedOccupationCodes,
} from "@gusto/embedded-api-v-2026-12-01/funcs/treasuryTippedOccupationCodesGetCompaniesCompanyUuidTreasuryTippedOccupationCodes.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await treasuryTippedOccupationCodesGetCompaniesCompanyUuidTreasuryTippedOccupationCodes(gustoEmbedded, {
    companyUuid: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("treasuryTippedOccupationCodesGetCompaniesCompanyUuidTreasuryTippedOccupationCodes failed:", res.error);
  }
}

run();
```

### React hooks and utilities

This method can be used in React components through the following hooks and
associated utilities.

> Check out [this guide][hook-guide] for information about each of the utilities
> below and how to get started using React hooks.

[hook-guide]: ../../../REACT_QUERY.md

```tsx
import {
  // Query hooks for fetching data.
  useTreasuryTippedOccupationCodesGetCompaniesCompanyUuidTreasuryTippedOccupationCodes,
  useTreasuryTippedOccupationCodesGetCompaniesCompanyUuidTreasuryTippedOccupationCodesSuspense,

  // Utility for prefetching data during server-side rendering and in React
  // Server Components that will be immediately available to client components
  // using the hooks.
  prefetchTreasuryTippedOccupationCodesGetCompaniesCompanyUuidTreasuryTippedOccupationCodes,
  
  // Utilities to invalidate the query cache for this query in response to
  // mutations and other user actions.
  invalidateTreasuryTippedOccupationCodesGetCompaniesCompanyUuidTreasuryTippedOccupationCodes,
  invalidateAllTreasuryTippedOccupationCodesGetCompaniesCompanyUuidTreasuryTippedOccupationCodes,
} from "@gusto/embedded-api-v-2026-12-01/react-query/treasuryTippedOccupationCodesGetCompaniesCompanyUuidTreasuryTippedOccupationCodes.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetCompaniesCompanyUuidTreasuryTippedOccupationCodesRequest](../../models/operations/getcompaniescompanyuuidtreasurytippedoccupationcodesrequest.md)               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetCompaniesCompanyUuidTreasuryTippedOccupationCodesResponse](../../models/operations/getcompaniescompanyuuidtreasurytippedoccupationcodesresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |