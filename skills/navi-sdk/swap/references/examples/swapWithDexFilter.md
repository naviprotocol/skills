# Swap with DEX Filter

Restrict swap routing to specific DEXes for targeted liquidity sources.

```typescript
import { getQuote, buildSwapPTBFromQuote, getCoinPTB, Dex } from '@naviprotocol/astros-aggregator-sdk'
import { Transaction } from '@mysten/sui/transactions'
import { SuiGrpcClient } from '@mysten/sui/grpc'

const client = new SuiGrpcClient({ network: 'mainnet', baseUrl: 'https://fullnode.mainnet.sui.io:443' })
const tx = new Transaction()

// Get quote restricted to specific DEXes
const quote = await getQuote(
  '0x2::sui::SUI',
  targetCoinType,
  '1000000000',
  apiKey,
  {
    dexList: [Dex.DEEPBOOK, Dex.CETUS], // only use DeepBook and Cetus
    byAmountIn: true,
    depth: 3,
    slippage: 0.01
  }
)

// Inspect quote before executing
console.log(`Routes: ${quote.routes.length}`)
console.log(`Output: ${quote.amount_out}`)
console.log(`Accurate: ${quote.is_accurate}`)

if (quote.is_accurate === false) {
  throw new Error('Quoted route failed simulation')
}

// Build and execute
const coinIn = await getCoinPTB(userAddress, '0x2::sui::SUI', 1000000000n, tx, client)
const coinOut = await buildSwapPTBFromQuote(
  userAddress, tx, 0, coinIn, quote, undefined, false, apiKey,
  { slippage: 0.01 }
)
tx.transferObjects([coinOut], userAddress)
```
