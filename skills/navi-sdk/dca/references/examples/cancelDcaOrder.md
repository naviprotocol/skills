# cancelDcaOrder

```typescript
import { cancelDcaOrder } from '@naviprotocol/astros-dca-sdk'

if (!order.receiptId) throw new Error('Missing DCA receipt')
const tx = await cancelDcaOrder(
  { fromCoinType: order.fromCoinType, toCoinType: order.toCoinType },
  order.receiptId,   // from getUserDcaOrders response
  userAddress
)
await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
```
