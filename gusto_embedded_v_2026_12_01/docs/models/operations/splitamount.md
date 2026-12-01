# SplitAmount

If split_by is Amount, value is a string of dollars with at most two decimal places (e.g., '5.00' for $5.00). Numbers, signs, and commas are not accepted. Exactly one account must have null to capture the remainder. Amount must be less than or equal to 21474836.47. If split_by is Percentage, value is a whole-number percentage (e.g., 60 for 60%).


## Supported Types

### `string`

```typescript
const value: string = "<value>";
```

### `number`

```typescript
const value: number = 128403;
```

