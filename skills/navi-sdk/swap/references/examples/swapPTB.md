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
  '0x2::sui::SUI',
  '0xdba34...::usdc::USDC',
  coinIn,
  1000000000n,        // 1 SUI
  0,                   // deprecated — use swapOptions.slippage instead
  'api-key',
  { slippage: 0.01 }  // 1% slippage
)

// Transfer output to user
tx.transferObjects([coinOut], userAddress)
```
