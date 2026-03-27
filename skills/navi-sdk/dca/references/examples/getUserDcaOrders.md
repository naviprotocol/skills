# getUserDcaOrders

```typescript
import { getUserDcaOrders } from '@naviprotocol/astros-dca-sdk'

const { data, pagination } = await getUserDcaOrders(userAddress, {
  page: 0,
  pageSize: 10,
  status: 'active'      // 'active' | 'completed' | 'canceled'
})

data.forEach(order => {
  console.log(`${order.fromCoinSymbol} → ${order.toCoinSymbol}`)
  console.log(`Progress: ${order.progress.percentage * 100}%`)
})
```
