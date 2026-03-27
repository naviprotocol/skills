# withdrawCoinPTB

```typescript
import { withdrawCoinPTB, getPool, updateOraclePriceBeforeUserOperationPTB } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'

const tx = new Transaction()
const pool = await getPool('USDC')

// Update oracle prices before withdraw (required)
await updateOraclePriceBeforeUserOperationPTB(tx, userAddress, [pool])

const withdrawnCoin = await withdrawCoinPTB(tx, 'USDC', 500000)
tx.transferObjects([withdrawnCoin], userAddress)
```
