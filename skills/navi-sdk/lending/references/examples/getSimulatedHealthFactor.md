# getSimulatedHealthFactor

```typescript
import { getSimulatedHealthFactor, PoolOperator } from '@naviprotocol/lending'

const simulated = await getSimulatedHealthFactor(
  userAddress,
  USDC_TYPE,
  [
    { type: PoolOperator.Supply, amount: 1000000 },
    { type: PoolOperator.Borrow, amount: 500000 }
  ]
)
```

**PoolOperator enum:**
```typescript
enum PoolOperator {
  Supply = 1,
  Withdraw = 2,
  Borrow = 3,
  Repay = 4
}
```
