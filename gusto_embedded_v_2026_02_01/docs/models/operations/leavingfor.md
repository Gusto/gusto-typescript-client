# LeavingFor

The competitor the company is switching to. Required if `reason` is `'switching_provider'`.

> 🚧 Switching to Gusto requires Customer Support
> If `'gusto_com'` is selected, this change must be completed by Gusto Customer Support and cannot be performed via the API. This endpoint will return a 422 error in that case.


## Example Usage

```typescript
import { LeavingFor } from "@gusto/embedded-api-v-2026-02-01/models/operations/postcompaniescompanyuuidsuspensions.js";

let value: LeavingFor = "sequoia_one";
```

## Values

```typescript
"accountant" | "adp" | "adp_total_source" | "bamboo_hr" | "bank_or_financial_institution" | "check" | "deel" | "gusto_com" | "homebase" | "insperity" | "intuit_or_quickbooks" | "justworks" | "manual" | "mercury" | "namely" | "onpay" | "other" | "other_peo" | "oyster" | "patriot" | "paychex" | "paycom" | "paylocity" | "remote" | "rippling" | "rippling_peo" | "sequoia_one" | "square" | "surepayroll" | "toast" | "trinet" | "velocity_global" | "zenefits"
```