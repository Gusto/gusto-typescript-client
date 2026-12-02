# SplitAmount

If `split_by` is 'Amount', this is a decimal amount of currency (e.g., '5.00' for $5.00) and exactly one account must have a `split_amount` of `null` to capture the remainder. Amounts more precise than cents are rejected. If `split_by` is 'Percentage', this is the percentage value as an integer (e.g., 60 for 60%).


## Supported Types

### `string`

```typescript
const value: string = "<value>";
```

### `number`

```typescript
const value: number = 128403;
```

