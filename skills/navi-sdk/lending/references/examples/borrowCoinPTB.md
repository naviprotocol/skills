# borrowCoinPTB

```typescript
import { borrowCoinPTB, getPool, updateOraclePriceBeforeUserOperationPTB } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'

const tx = new Transaction()
const pool = await getPool('USDC')

// Update oracle prices before borrow (required)
await updateOraclePriceBeforeUserOperationPTB(tx, userAddress, [pool])

const borrowedCoin = await borrowCoinPTB(tx, 'USDC', 1000000)
tx.transferObjects([borrowedCoin], userAddress)
```
