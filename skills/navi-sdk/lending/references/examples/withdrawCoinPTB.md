# withdrawCoinPTB

```typescript
import { withdrawCoinPTB, getPool, updateOraclePriceBeforeUserOperationPTB } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'

const tx = new Transaction()
const pool = await getPool(USDC_TYPE)

// Update oracle prices before withdraw (required)
await updateOraclePriceBeforeUserOperationPTB(tx, userAddress, [pool])

const withdrawnCoin = await withdrawCoinPTB(tx, pool, 500000)
tx.transferObjects([withdrawnCoin], userAddress)
```
