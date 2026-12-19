# BreakType

The type of break the rule requires. Currently `meal` or `rest`; more values may be added, so handle unrecognized values.

## Example Usage

```typescript
import { BreakType } from "@gusto/embedded-api-v-2026-12-01/models/components/breakpolicyrule.js";

let value: BreakType = "meal";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"meal" | "rest" | Unrecognized<string>
```