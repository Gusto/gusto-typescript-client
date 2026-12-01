# TaxFilings

## Overview

### Available Operations

* [getTaxFilings](#gettaxfilings) - Get all tax filings for a company
* [getTaxFiling](#gettaxfiling) - Get a tax filing for a company

## getTaxFilings

Fetches all tax filing obligations for a company.

scope: `tax_filings:read`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get-tax-filings" method="get" path="/v1/companies/{company_uuid}/tax_filings" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-12-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.taxFilings.getTaxFilings({
    companyUuid: "<id>",
    sortBy: "period_start:asc",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-12-01/core.js";
import { taxFilingsGetTaxFilings } from "@gusto/embedded-api-v-2026-12-01/funcs/taxFilingsGetTaxFilings.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await taxFilingsGetTaxFilings(gustoEmbedded, {
    companyUuid: "<id>",
    sortBy: "period_start:asc",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("taxFilingsGetTaxFilings failed:", res.error);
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
  useTaxFilingsGetTaxFilings,
  useTaxFilingsGetTaxFilingsSuspense,

  // Utility for prefetching data during server-side rendering and in React
  // Server Components that will be immediately available to client components
  // using the hooks.
  prefetchTaxFilingsGetTaxFilings,
  
  // Utilities to invalidate the query cache for this query in response to
  // mutations and other user actions.
  invalidateTaxFilingsGetTaxFilings,
  invalidateAllTaxFilingsGetTaxFilings,
} from "@gusto/embedded-api-v-2026-12-01/react-query/taxFilingsGetTaxFilings.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetTaxFilingsRequest](../../models/operations/gettaxfilingsrequest.md)                                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetTaxFilingsResponse](../../models/operations/gettaxfilingsresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |

## getTaxFiling

Fetches a single tax filing obligation for a company by UUID.

scope: `tax_filings:read`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get-tax-filing" method="get" path="/v1/companies/{company_uuid}/tax_filings/{uuid}" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-12-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.taxFilings.getTaxFiling({
    companyUuid: "<id>",
    uuid: "3ed1e5d8-2fdf-462e-a315-75ac18749bb8",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-12-01/core.js";
import { taxFilingsGetTaxFiling } from "@gusto/embedded-api-v-2026-12-01/funcs/taxFilingsGetTaxFiling.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await taxFilingsGetTaxFiling(gustoEmbedded, {
    companyUuid: "<id>",
    uuid: "3ed1e5d8-2fdf-462e-a315-75ac18749bb8",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("taxFilingsGetTaxFiling failed:", res.error);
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
  useTaxFilingsGetTaxFiling,
  useTaxFilingsGetTaxFilingSuspense,

  // Utility for prefetching data during server-side rendering and in React
  // Server Components that will be immediately available to client components
  // using the hooks.
  prefetchTaxFilingsGetTaxFiling,
  
  // Utilities to invalidate the query cache for this query in response to
  // mutations and other user actions.
  invalidateTaxFilingsGetTaxFiling,
  invalidateAllTaxFilingsGetTaxFiling,
} from "@gusto/embedded-api-v-2026-12-01/react-query/taxFilingsGetTaxFiling.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetTaxFilingRequest](../../models/operations/gettaxfilingrequest.md)                                                                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetTaxFilingResponse](../../models/operations/gettaxfilingresponse.md)\>**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.NotFoundErrorObject | 404                        | application/json           |
| errors.APIError            | 4XX, 5XX                   | \*/\*                      |