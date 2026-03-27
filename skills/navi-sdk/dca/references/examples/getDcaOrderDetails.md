# getDcaOrderDetails

```typescript
import { getDcaOrderDetails } from '@naviprotocol/astros-dca-sdk'

const details = await getDcaOrderDetails(orderId)
console.log(`Cycle: ${details.currentCycle}/${details.totalExecutions}`)
details.fills.forEach(fill => {
  console.log(`Cycle ${fill.cycleNumber}: ${fill.amountIn} → ${fill.amountOut}`)
})
```
