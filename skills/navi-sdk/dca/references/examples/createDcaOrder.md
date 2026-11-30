# createDcaOrder

```typescript
import { createDcaOrder, dryRunDcaTransaction, TimeUnit } from '@naviprotocol/astros-dca-sdk'

const tx = await createDcaOrder({ core: client.core }, userAddress, {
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

tx.setSender(userAddress)
const simulation = await dryRunDcaTransaction(tx, { client })
if (simulation.effects?.status?.status !== 'success') throw new Error('DCA simulation failed')
const result = await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
```
