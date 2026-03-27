# getPools

```typescript
import { getPools } from '@naviprotocol/lending'

const pools = await getPools()
pools.forEach(pool => {
  console.log(`${pool.symbol}: Supply APY ${pool.currentSupplyRate}, Borrow APY ${pool.currentBorrowRate}`)
})
```
