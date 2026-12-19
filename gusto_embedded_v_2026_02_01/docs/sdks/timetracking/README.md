# TimeTracking

## Overview

### Available Operations

* [getCompaniesCompanyUuidTimeTrackingBreakPolicies](#getcompaniescompanyuuidtimetrackingbreakpolicies) - Get all break policies for a company
* [postCompaniesCompanyUuidTimeTrackingBreakPolicies](#postcompaniescompanyuuidtimetrackingbreakpolicies) - Create a break policy
* [getTimeTrackingBreakPoliciesBreakPolicyUuid](#gettimetrackingbreakpoliciesbreakpolicyuuid) - Get a break policy
* [putTimeTrackingBreakPoliciesBreakPolicyUuid](#puttimetrackingbreakpoliciesbreakpolicyuuid) - Update a break policy
* [deleteTimeTrackingBreakPoliciesBreakPolicyUuid](#deletetimetrackingbreakpoliciesbreakpolicyuuid) - Delete a break policy
* [putTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployees](#puttimetrackingbreakpoliciesbreakpolicyuuidassignemployees) - Assign employees to a break policy
* [putTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployees](#puttimetrackingbreakpoliciesbreakpolicyuuidremoveemployees) - Remove employees from a break policy
* [getCompaniesCompanyUuidTimeTrackingOvertimePolicies](#getcompaniescompanyuuidtimetrackingovertimepolicies) - Get all overtime policies for a company
* [postCompaniesCompanyUuidTimeTrackingOvertimePolicies](#postcompaniescompanyuuidtimetrackingovertimepolicies) - Create an overtime policy
* [getTimeTrackingOvertimePoliciesOvertimePolicyUuid](#gettimetrackingovertimepoliciesovertimepolicyuuid) - Get an overtime policy
* [putTimeTrackingOvertimePoliciesOvertimePolicyUuid](#puttimetrackingovertimepoliciesovertimepolicyuuid) - Update an overtime policy
* [deleteTimeTrackingOvertimePoliciesOvertimePolicyUuid](#deletetimetrackingovertimepoliciesovertimepolicyuuid) - Delete an overtime policy
* [putTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployees](#puttimetrackingovertimepoliciesovertimepolicyuuidassignemployees) - Assign employees to an overtime policy

## getCompaniesCompanyUuidTimeTrackingBreakPolicies

Fetch all of a company's break policies.

scope: `break_policies:read`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get-companies-company_uuid-time_tracking-break_policies" method="get" path="/v1/companies/{company_uuid}/time_tracking/break_policies" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-02-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.timeTracking.getCompaniesCompanyUuidTimeTrackingBreakPolicies({
    companyUuid: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-02-01/core.js";
import { timeTrackingGetCompaniesCompanyUuidTimeTrackingBreakPolicies } from "@gusto/embedded-api-v-2026-02-01/funcs/timeTrackingGetCompaniesCompanyUuidTimeTrackingBreakPolicies.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await timeTrackingGetCompaniesCompanyUuidTimeTrackingBreakPolicies(gustoEmbedded, {
    companyUuid: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("timeTrackingGetCompaniesCompanyUuidTimeTrackingBreakPolicies failed:", res.error);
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
  useTimeTrackingGetCompaniesCompanyUuidTimeTrackingBreakPolicies,
  useTimeTrackingGetCompaniesCompanyUuidTimeTrackingBreakPoliciesSuspense,

  // Utility for prefetching data during server-side rendering and in React
  // Server Components that will be immediately available to client components
  // using the hooks.
  prefetchTimeTrackingGetCompaniesCompanyUuidTimeTrackingBreakPolicies,
  
  // Utilities to invalidate the query cache for this query in response to
  // mutations and other user actions.
  invalidateTimeTrackingGetCompaniesCompanyUuidTimeTrackingBreakPolicies,
  invalidateAllTimeTrackingGetCompaniesCompanyUuidTimeTrackingBreakPolicies,
} from "@gusto/embedded-api-v-2026-02-01/react-query/timeTrackingGetCompaniesCompanyUuidTimeTrackingBreakPolicies.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetCompaniesCompanyUuidTimeTrackingBreakPoliciesRequest](../../models/operations/getcompaniescompanyuuidtimetrackingbreakpoliciesrequest.md)                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetCompaniesCompanyUuidTimeTrackingBreakPoliciesResponse](../../models/operations/getcompaniescompanyuuidtimetrackingbreakpoliciesresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |

## postCompaniesCompanyUuidTimeTrackingBreakPolicies

Create a break policy for a company.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post-companies-company_uuid-time_tracking-break_policies" method="post" path="/v1/companies/{company_uuid}/time_tracking/break_policies" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-02-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.timeTracking.postCompaniesCompanyUuidTimeTrackingBreakPolicies({
    companyUuid: "<id>",
    breakPolicyCreateBody: {
      name: "<value>",
      rules: [
        {
          breakType: "rest",
          isPaid: false,
          breakDurationInMinutes: 792617,
          forHoursWorkedInMinutes: 611042,
        },
      ],
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-02-01/core.js";
import { timeTrackingPostCompaniesCompanyUuidTimeTrackingBreakPolicies } from "@gusto/embedded-api-v-2026-02-01/funcs/timeTrackingPostCompaniesCompanyUuidTimeTrackingBreakPolicies.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await timeTrackingPostCompaniesCompanyUuidTimeTrackingBreakPolicies(gustoEmbedded, {
    companyUuid: "<id>",
    breakPolicyCreateBody: {
      name: "<value>",
      rules: [
        {
          breakType: "rest",
          isPaid: false,
          breakDurationInMinutes: 792617,
          forHoursWorkedInMinutes: 611042,
        },
      ],
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("timeTrackingPostCompaniesCompanyUuidTimeTrackingBreakPolicies failed:", res.error);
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
  // Mutation hook for triggering the API call.
  useTimeTrackingPostCompaniesCompanyUuidTimeTrackingBreakPoliciesMutation
} from "@gusto/embedded-api-v-2026-02-01/react-query/timeTrackingPostCompaniesCompanyUuidTimeTrackingBreakPolicies.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PostCompaniesCompanyUuidTimeTrackingBreakPoliciesRequest](../../models/operations/postcompaniescompanyuuidtimetrackingbreakpoliciesrequest.md)                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.PostCompaniesCompanyUuidTimeTrackingBreakPoliciesResponse](../../models/operations/postcompaniescompanyuuidtimetrackingbreakpoliciesresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.ConflictErrorObject      | 409                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |

## getTimeTrackingBreakPoliciesBreakPolicyUuid

Fetch a break policy.

scope: `break_policies:read`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get-time_tracking-break_policies-break_policy_uuid" method="get" path="/v1/time_tracking/break_policies/{break_policy_uuid}" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-02-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.timeTracking.getTimeTrackingBreakPoliciesBreakPolicyUuid({
    breakPolicyUuid: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-02-01/core.js";
import { timeTrackingGetTimeTrackingBreakPoliciesBreakPolicyUuid } from "@gusto/embedded-api-v-2026-02-01/funcs/timeTrackingGetTimeTrackingBreakPoliciesBreakPolicyUuid.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await timeTrackingGetTimeTrackingBreakPoliciesBreakPolicyUuid(gustoEmbedded, {
    breakPolicyUuid: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("timeTrackingGetTimeTrackingBreakPoliciesBreakPolicyUuid failed:", res.error);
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
  useTimeTrackingGetTimeTrackingBreakPoliciesBreakPolicyUuid,
  useTimeTrackingGetTimeTrackingBreakPoliciesBreakPolicyUuidSuspense,

  // Utility for prefetching data during server-side rendering and in React
  // Server Components that will be immediately available to client components
  // using the hooks.
  prefetchTimeTrackingGetTimeTrackingBreakPoliciesBreakPolicyUuid,
  
  // Utilities to invalidate the query cache for this query in response to
  // mutations and other user actions.
  invalidateTimeTrackingGetTimeTrackingBreakPoliciesBreakPolicyUuid,
  invalidateAllTimeTrackingGetTimeTrackingBreakPoliciesBreakPolicyUuid,
} from "@gusto/embedded-api-v-2026-02-01/react-query/timeTrackingGetTimeTrackingBreakPoliciesBreakPolicyUuid.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetTimeTrackingBreakPoliciesBreakPolicyUuidRequest](../../models/operations/gettimetrackingbreakpoliciesbreakpolicyuuidrequest.md)                                 | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetTimeTrackingBreakPoliciesBreakPolicyUuidResponse](../../models/operations/gettimetrackingbreakpoliciesbreakpolicyuuidresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |

## putTimeTrackingBreakPoliciesBreakPolicyUuid

Replace a break policy's name, `pay_premium` setting, and rules. Send every rule the policy should keep: existing rules left out of `rules` are deleted. The jurisdiction can't be changed. Changes take effect today.

Deleting a rule fails if an employee on the policy has recorded a break under it today.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="put-time_tracking-break_policies-break_policy_uuid" method="put" path="/v1/time_tracking/break_policies/{break_policy_uuid}" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-02-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.timeTracking.putTimeTrackingBreakPoliciesBreakPolicyUuid({
    breakPolicyUuid: "<id>",
    breakPolicyUpdateBody: {
      version: "56d00c178bc7393b2a206ed6a86afcb4",
      name: "<value>",
      rules: [
        {
          isPaid: false,
          breakDurationInMinutes: 53672,
          forHoursWorkedInMinutes: 293847,
        },
      ],
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-02-01/core.js";
import { timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuid } from "@gusto/embedded-api-v-2026-02-01/funcs/timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuid.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuid(gustoEmbedded, {
    breakPolicyUuid: "<id>",
    breakPolicyUpdateBody: {
      version: "56d00c178bc7393b2a206ed6a86afcb4",
      name: "<value>",
      rules: [
        {
          isPaid: false,
          breakDurationInMinutes: 53672,
          forHoursWorkedInMinutes: 293847,
        },
      ],
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuid failed:", res.error);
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
  // Mutation hook for triggering the API call.
  useTimeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuidMutation
} from "@gusto/embedded-api-v-2026-02-01/react-query/timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuid.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PutTimeTrackingBreakPoliciesBreakPolicyUuidRequest](../../models/operations/puttimetrackingbreakpoliciesbreakpolicyuuidrequest.md)                                 | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.PutTimeTrackingBreakPoliciesBreakPolicyUuidResponse](../../models/operations/puttimetrackingbreakpoliciesbreakpolicyuuidresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.ConflictErrorObject      | 409                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |

## deleteTimeTrackingBreakPoliciesBreakPolicyUuid

Delete a break policy. Employees assigned to it are removed from it.

Fails if an employee on the policy has recorded a break under one of its rules today.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="delete-time_tracking-break_policies-break_policy_uuid" method="delete" path="/v1/time_tracking/break_policies/{break_policy_uuid}" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-02-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.timeTracking.deleteTimeTrackingBreakPoliciesBreakPolicyUuid({
    breakPolicyUuid: "<id>",
    version: "<value>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-02-01/core.js";
import { timeTrackingDeleteTimeTrackingBreakPoliciesBreakPolicyUuid } from "@gusto/embedded-api-v-2026-02-01/funcs/timeTrackingDeleteTimeTrackingBreakPoliciesBreakPolicyUuid.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await timeTrackingDeleteTimeTrackingBreakPoliciesBreakPolicyUuid(gustoEmbedded, {
    breakPolicyUuid: "<id>",
    version: "<value>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("timeTrackingDeleteTimeTrackingBreakPoliciesBreakPolicyUuid failed:", res.error);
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
  // Mutation hook for triggering the API call.
  useTimeTrackingDeleteTimeTrackingBreakPoliciesBreakPolicyUuidMutation
} from "@gusto/embedded-api-v-2026-02-01/react-query/timeTrackingDeleteTimeTrackingBreakPoliciesBreakPolicyUuid.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.DeleteTimeTrackingBreakPoliciesBreakPolicyUuidRequest](../../models/operations/deletetimetrackingbreakpoliciesbreakpolicyuuidrequest.md)                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.DeleteTimeTrackingBreakPoliciesBreakPolicyUuidResponse](../../models/operations/deletetimetrackingbreakpoliciesbreakpolicyuuidresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.ConflictErrorObject      | 409                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |

## putTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployees

Assign employees to a break policy. An employee already on a different break policy is moved to this one. Employees already on this policy who are not in the request stay assigned.

Fails if an employee has already recorded a break today.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="put-time_tracking-break_policies-break_policy_uuid-assign_employees" method="put" path="/v1/time_tracking/break_policies/{break_policy_uuid}/assign_employees" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-02-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.timeTracking.putTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployees({
    breakPolicyUuid: "<id>",
    breakPolicyEmployeesBody: {
      version: "56d00c178bc7393b2a206ed6a86afcb4",
      employees: [],
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-02-01/core.js";
import { timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployees } from "@gusto/embedded-api-v-2026-02-01/funcs/timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployees.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployees(gustoEmbedded, {
    breakPolicyUuid: "<id>",
    breakPolicyEmployeesBody: {
      version: "56d00c178bc7393b2a206ed6a86afcb4",
      employees: [],
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployees failed:", res.error);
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
  // Mutation hook for triggering the API call.
  useTimeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesMutation
} from "@gusto/embedded-api-v-2026-02-01/react-query/timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployees.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesRequest](../../models/operations/puttimetrackingbreakpoliciesbreakpolicyuuidassignemployeesrequest.md)   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.PutTimeTrackingBreakPoliciesBreakPolicyUuidAssignEmployeesResponse](../../models/operations/puttimetrackingbreakpoliciesbreakpolicyuuidassignemployeesresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.ConflictErrorObject      | 409                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |

## putTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployees

Remove employees from a break policy. Employees who aren't on the policy are ignored.

Fails if an employee has recorded a break under the policy today.

scope: `break_policies:write`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="put-time_tracking-break_policies-break_policy_uuid-remove_employees" method="put" path="/v1/time_tracking/break_policies/{break_policy_uuid}/remove_employees" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-02-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.timeTracking.putTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployees({
    breakPolicyUuid: "<id>",
    breakPolicyEmployeesBody: {
      version: "56d00c178bc7393b2a206ed6a86afcb4",
      employees: [],
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-02-01/core.js";
import { timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployees } from "@gusto/embedded-api-v-2026-02-01/funcs/timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployees.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployees(gustoEmbedded, {
    breakPolicyUuid: "<id>",
    breakPolicyEmployeesBody: {
      version: "56d00c178bc7393b2a206ed6a86afcb4",
      employees: [],
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployees failed:", res.error);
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
  // Mutation hook for triggering the API call.
  useTimeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesMutation
} from "@gusto/embedded-api-v-2026-02-01/react-query/timeTrackingPutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployees.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesRequest](../../models/operations/puttimetrackingbreakpoliciesbreakpolicyuuidremoveemployeesrequest.md)   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.PutTimeTrackingBreakPoliciesBreakPolicyUuidRemoveEmployeesResponse](../../models/operations/puttimetrackingbreakpoliciesbreakpolicyuuidremoveemployeesresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.ConflictErrorObject      | 409                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |

## getCompaniesCompanyUuidTimeTrackingOvertimePolicies

Fetch all of a company's overtime policies.

scope: `overtime_policies:read`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get-companies-company_uuid-time_tracking-overtime_policies" method="get" path="/v1/companies/{company_uuid}/time_tracking/overtime_policies" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-02-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.timeTracking.getCompaniesCompanyUuidTimeTrackingOvertimePolicies({
    companyUuid: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-02-01/core.js";
import { timeTrackingGetCompaniesCompanyUuidTimeTrackingOvertimePolicies } from "@gusto/embedded-api-v-2026-02-01/funcs/timeTrackingGetCompaniesCompanyUuidTimeTrackingOvertimePolicies.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await timeTrackingGetCompaniesCompanyUuidTimeTrackingOvertimePolicies(gustoEmbedded, {
    companyUuid: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("timeTrackingGetCompaniesCompanyUuidTimeTrackingOvertimePolicies failed:", res.error);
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
  useTimeTrackingGetCompaniesCompanyUuidTimeTrackingOvertimePolicies,
  useTimeTrackingGetCompaniesCompanyUuidTimeTrackingOvertimePoliciesSuspense,

  // Utility for prefetching data during server-side rendering and in React
  // Server Components that will be immediately available to client components
  // using the hooks.
  prefetchTimeTrackingGetCompaniesCompanyUuidTimeTrackingOvertimePolicies,
  
  // Utilities to invalidate the query cache for this query in response to
  // mutations and other user actions.
  invalidateTimeTrackingGetCompaniesCompanyUuidTimeTrackingOvertimePolicies,
  invalidateAllTimeTrackingGetCompaniesCompanyUuidTimeTrackingOvertimePolicies,
} from "@gusto/embedded-api-v-2026-02-01/react-query/timeTrackingGetCompaniesCompanyUuidTimeTrackingOvertimePolicies.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesRequest](../../models/operations/getcompaniescompanyuuidtimetrackingovertimepoliciesrequest.md)                 | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse](../../models/operations/getcompaniescompanyuuidtimetrackingovertimepoliciesresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |

## postCompaniesCompanyUuidTimeTrackingOvertimePolicies

Create an overtime policy for a company.

### Prerequisites
The company must have a pay schedule.

scope: `overtime_policies:write`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post-companies-company_uuid-time_tracking-overtime_policies" method="post" path="/v1/companies/{company_uuid}/time_tracking/overtime_policies" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-02-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.timeTracking.postCompaniesCompanyUuidTimeTrackingOvertimePolicies({
    companyUuid: "<id>",
    overtimePolicyCreateBody: {
      name: "<value>",
      weeklyOvertimeHoursThreshold: 137278,
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-02-01/core.js";
import { timeTrackingPostCompaniesCompanyUuidTimeTrackingOvertimePolicies } from "@gusto/embedded-api-v-2026-02-01/funcs/timeTrackingPostCompaniesCompanyUuidTimeTrackingOvertimePolicies.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await timeTrackingPostCompaniesCompanyUuidTimeTrackingOvertimePolicies(gustoEmbedded, {
    companyUuid: "<id>",
    overtimePolicyCreateBody: {
      name: "<value>",
      weeklyOvertimeHoursThreshold: 137278,
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("timeTrackingPostCompaniesCompanyUuidTimeTrackingOvertimePolicies failed:", res.error);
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
  // Mutation hook for triggering the API call.
  useTimeTrackingPostCompaniesCompanyUuidTimeTrackingOvertimePoliciesMutation
} from "@gusto/embedded-api-v-2026-02-01/react-query/timeTrackingPostCompaniesCompanyUuidTimeTrackingOvertimePolicies.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PostCompaniesCompanyUuidTimeTrackingOvertimePoliciesRequest](../../models/operations/postcompaniescompanyuuidtimetrackingovertimepoliciesrequest.md)               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.PostCompaniesCompanyUuidTimeTrackingOvertimePoliciesResponse](../../models/operations/postcompaniescompanyuuidtimetrackingovertimepoliciesresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.ConflictErrorObject      | 409                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |

## getTimeTrackingOvertimePoliciesOvertimePolicyUuid

Fetch an overtime policy.

scope: `overtime_policies:read`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get-time_tracking-overtime_policies-overtime_policy_uuid" method="get" path="/v1/time_tracking/overtime_policies/{overtime_policy_uuid}" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-02-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.timeTracking.getTimeTrackingOvertimePoliciesOvertimePolicyUuid({
    overtimePolicyUuid: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-02-01/core.js";
import { timeTrackingGetTimeTrackingOvertimePoliciesOvertimePolicyUuid } from "@gusto/embedded-api-v-2026-02-01/funcs/timeTrackingGetTimeTrackingOvertimePoliciesOvertimePolicyUuid.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await timeTrackingGetTimeTrackingOvertimePoliciesOvertimePolicyUuid(gustoEmbedded, {
    overtimePolicyUuid: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("timeTrackingGetTimeTrackingOvertimePoliciesOvertimePolicyUuid failed:", res.error);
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
  useTimeTrackingGetTimeTrackingOvertimePoliciesOvertimePolicyUuid,
  useTimeTrackingGetTimeTrackingOvertimePoliciesOvertimePolicyUuidSuspense,

  // Utility for prefetching data during server-side rendering and in React
  // Server Components that will be immediately available to client components
  // using the hooks.
  prefetchTimeTrackingGetTimeTrackingOvertimePoliciesOvertimePolicyUuid,
  
  // Utilities to invalidate the query cache for this query in response to
  // mutations and other user actions.
  invalidateTimeTrackingGetTimeTrackingOvertimePoliciesOvertimePolicyUuid,
  invalidateAllTimeTrackingGetTimeTrackingOvertimePoliciesOvertimePolicyUuid,
} from "@gusto/embedded-api-v-2026-02-01/react-query/timeTrackingGetTimeTrackingOvertimePoliciesOvertimePolicyUuid.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetTimeTrackingOvertimePoliciesOvertimePolicyUuidRequest](../../models/operations/gettimetrackingovertimepoliciesovertimepolicyuuidrequest.md)                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse](../../models/operations/gettimetrackingovertimepoliciesovertimepolicyuuidresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |

## putTimeTrackingOvertimePoliciesOvertimePolicyUuid

Update an overtime policy. Only the fields you send are changed.

scope: `overtime_policies:write`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="put-time_tracking-overtime_policies-overtime_policy_uuid" method="put" path="/v1/time_tracking/overtime_policies/{overtime_policy_uuid}" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-02-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.timeTracking.putTimeTrackingOvertimePoliciesOvertimePolicyUuid({
    overtimePolicyUuid: "<id>",
    overtimePolicyUpdateBody: {
      version: "56d00c178bc7393b2a206ed6a86afcb4",
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-02-01/core.js";
import { timeTrackingPutTimeTrackingOvertimePoliciesOvertimePolicyUuid } from "@gusto/embedded-api-v-2026-02-01/funcs/timeTrackingPutTimeTrackingOvertimePoliciesOvertimePolicyUuid.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await timeTrackingPutTimeTrackingOvertimePoliciesOvertimePolicyUuid(gustoEmbedded, {
    overtimePolicyUuid: "<id>",
    overtimePolicyUpdateBody: {
      version: "56d00c178bc7393b2a206ed6a86afcb4",
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("timeTrackingPutTimeTrackingOvertimePoliciesOvertimePolicyUuid failed:", res.error);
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
  // Mutation hook for triggering the API call.
  useTimeTrackingPutTimeTrackingOvertimePoliciesOvertimePolicyUuidMutation
} from "@gusto/embedded-api-v-2026-02-01/react-query/timeTrackingPutTimeTrackingOvertimePoliciesOvertimePolicyUuid.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PutTimeTrackingOvertimePoliciesOvertimePolicyUuidRequest](../../models/operations/puttimetrackingovertimepoliciesovertimepolicyuuidrequest.md)                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.PutTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse](../../models/operations/puttimetrackingovertimepoliciesovertimepolicyuuidresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.ConflictErrorObject      | 409                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |

## deleteTimeTrackingOvertimePoliciesOvertimePolicyUuid

Delete an overtime policy.

### Prerequisites
No employees can be assigned to the policy.

scope: `overtime_policies:write`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="delete-time_tracking-overtime_policies-overtime_policy_uuid" method="delete" path="/v1/time_tracking/overtime_policies/{overtime_policy_uuid}" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-02-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.timeTracking.deleteTimeTrackingOvertimePoliciesOvertimePolicyUuid({
    overtimePolicyUuid: "<id>",
    version: "<value>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-02-01/core.js";
import { timeTrackingDeleteTimeTrackingOvertimePoliciesOvertimePolicyUuid } from "@gusto/embedded-api-v-2026-02-01/funcs/timeTrackingDeleteTimeTrackingOvertimePoliciesOvertimePolicyUuid.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await timeTrackingDeleteTimeTrackingOvertimePoliciesOvertimePolicyUuid(gustoEmbedded, {
    overtimePolicyUuid: "<id>",
    version: "<value>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("timeTrackingDeleteTimeTrackingOvertimePoliciesOvertimePolicyUuid failed:", res.error);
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
  // Mutation hook for triggering the API call.
  useTimeTrackingDeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidMutation
} from "@gusto/embedded-api-v-2026-02-01/react-query/timeTrackingDeleteTimeTrackingOvertimePoliciesOvertimePolicyUuid.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.DeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidRequest](../../models/operations/deletetimetrackingovertimepoliciesovertimepolicyuuidrequest.md)               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.DeleteTimeTrackingOvertimePoliciesOvertimePolicyUuidResponse](../../models/operations/deletetimetrackingovertimepoliciesovertimepolicyuuidresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.ConflictErrorObject      | 409                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |

## putTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployees

Assign employees to an overtime policy. Employees already on the policy who are not in the request stay assigned. To take an employee off a policy, assign them to a different policy.

scope: `overtime_policies:write`

### Example Usage

<!-- UsageSnippet language="typescript" operationID="put-time_tracking-overtime_policies-overtime_policy_uuid-assign_employees" method="put" path="/v1/time_tracking/overtime_policies/{overtime_policy_uuid}/assign_employees" -->
```typescript
import { GustoEmbedded } from "@gusto/embedded-api-v-2026-02-01";

const gustoEmbedded = new GustoEmbedded({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const result = await gustoEmbedded.timeTracking.putTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployees({
    overtimePolicyUuid: "<id>",
    overtimePolicyAssignEmployeesBody: {
      version: "56d00c178bc7393b2a206ed6a86afcb4",
      employees: [],
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GustoEmbeddedCore } from "@gusto/embedded-api-v-2026-02-01/core.js";
import { timeTrackingPutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployees } from "@gusto/embedded-api-v-2026-02-01/funcs/timeTrackingPutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployees.js";

// Use `GustoEmbeddedCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const gustoEmbedded = new GustoEmbeddedCore({
  companyAccessAuth: process.env["GUSTOEMBEDDED_COMPANY_ACCESS_AUTH"] ?? "",
});

async function run() {
  const res = await timeTrackingPutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployees(gustoEmbedded, {
    overtimePolicyUuid: "<id>",
    overtimePolicyAssignEmployeesBody: {
      version: "56d00c178bc7393b2a206ed6a86afcb4",
      employees: [],
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("timeTrackingPutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployees failed:", res.error);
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
  // Mutation hook for triggering the API call.
  useTimeTrackingPutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesMutation
} from "@gusto/embedded-api-v-2026-02-01/react-query/timeTrackingPutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployees.js";
```

### Parameters

| Parameter                                                                                                                                                                                | Type                                                                                                                                                                                     | Required                                                                                                                                                                                 | Description                                                                                                                                                                              |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                                                                                                | [operations.PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesRequest](../../models/operations/puttimetrackingovertimepoliciesovertimepolicyuuidassignemployeesrequest.md) | :heavy_check_mark:                                                                                                                                                                       | The request object to use for the request.                                                                                                                                               |
| `options`                                                                                                                                                                                | RequestOptions                                                                                                                                                                           | :heavy_minus_sign:                                                                                                                                                                       | Used to set various options for making HTTP requests.                                                                                                                                    |
| `options.fetchOptions`                                                                                                                                                                   | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                                  | :heavy_minus_sign:                                                                                                                                                                       | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed.           |
| `options.retries`                                                                                                                                                                        | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                            | :heavy_minus_sign:                                                                                                                                                                       | Enables retrying HTTP requests under certain failure conditions.                                                                                                                         |

### Response

**Promise\<[operations.PutTimeTrackingOvertimePoliciesOvertimePolicyUuidAssignEmployeesResponse](../../models/operations/puttimetrackingovertimepoliciesovertimepolicyuuidassignemployeesresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.NotFoundErrorObject      | 404                             | application/json                |
| errors.ConflictErrorObject      | 409                             | application/json                |
| errors.UnprocessableEntityError | 422                             | application/json                |
| errors.APIError                 | 4XX, 5XX                        | \*/\*                           |