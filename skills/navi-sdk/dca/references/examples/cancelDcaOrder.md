# cancelDcaOrder

```typescript
import { cancelDcaOrder } from '@naviprotocol/astros-dca-sdk'

const tx = await cancelDcaOrder(
  { fromCoinType: '0x2::sui::SUI', toCoinType: NAVX_TYPE },
  order.receiptId,   // from getUserDcaOrders response
  userAddress
)
await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
```
