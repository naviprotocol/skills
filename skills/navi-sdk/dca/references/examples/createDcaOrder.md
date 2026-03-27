# createDcaOrder

```typescript
import { createDcaOrder, TimeUnit } from '@naviprotocol/astros-dca-sdk'

const tx = await createDcaOrder(client, userAddress, {
  fromCoinType: '0x2::sui::SUI',
  toCoinType: NAVX_TYPE,
  depositedAmount: '1500000000',        // 1.5 SUI in atomic units
  frequency: { value: 1, unit: TimeUnit.HOUR },
  totalExecutions: 10,
  startTime: Date.now() + 3600000,      // optional: start 1 hour from now
  priceRange: {                          // optional: price limits
    minBuyPrice: 18000000,               // best rate (get more toCoin)
    maxBuyPrice: 25000000                // worst rate (get less toCoin)
  }
})

const result = await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
```
