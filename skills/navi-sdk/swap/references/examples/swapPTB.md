# swapPTB

```typescript
import { swapPTB, getCoinPTB } from '@naviprotocol/astros-aggregator-sdk'
import { Transaction } from '@mysten/sui/transactions'

const tx = new Transaction()

// Prepare input coin
const coinIn = await getCoinPTB(userAddress, fromCoinType, amountIn, tx, client)

// Build swap — returns output coin TransactionResult
const coinOut = await swapPTB(
  userAddress,
  tx,
  fromCoinType,
  targetCoinType,
  coinIn,
  amountIn,
  undefined,          // slippage below sets the minimum
  'api-key',
  { slippage: 0.01 }  // 1% slippage
)

// Transfer output to user
tx.transferObjects([coinOut], userAddress)
```
