# getPools

```typescript
import { getPools, loadMarketConfigs } from '@naviprotocol/lending'

const markets = await loadMarketConfigs({ env: 'prod' })
const pools = await getPools({ env: 'prod', markets })
pools.forEach(pool => {
  console.log(`${pool.market}/${pool.token.symbol}: supply rate ${pool.currentSupplyRate}, borrow rate ${pool.currentBorrowRate}`)
})
```
