# Simple SUI → USDC Swap

```typescript
import { getQuote, swapPTB, getCoinPTB } from '@naviprotocol/astros-aggregator-sdk'
import { Transaction } from '@mysten/sui/transactions'
import { SuiGrpcClient } from '@mysten/sui/grpc'

const client = new SuiGrpcClient({ network: 'mainnet', baseUrl: 'https://fullnode.mainnet.sui.io:443' })
const tx = new Transaction()

const coinIn = await getCoinPTB(address, '0x2::sui::SUI', 1000000000n, tx, client)
const coinOut = await swapPTB(
  address, tx,
  '0x2::sui::SUI', USDC_TYPE,
  coinIn, 1000000000n, 0, apiKey,
  { slippage: 0.01 }
)
tx.transferObjects([coinOut], address)

const result = await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
```
