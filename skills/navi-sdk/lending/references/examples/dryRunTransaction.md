# dryRunTransaction — Validate Before Executing

Use the v2 Core client to simulate a transaction and check for errors before actually executing it.

```typescript
import { depositCoinPTB } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'
import { SuiGrpcClient } from '@mysten/sui/grpc'

const client = new SuiGrpcClient({ network: 'mainnet', baseUrl: 'https://fullnode.mainnet.sui.io:443' })
const tx = new Transaction()

const [toDeposit] = tx.splitCoins(tx.gas, [1e9])
await depositCoinPTB(tx, '0x2::sui::SUI', toDeposit)

// Dry run to validate
tx.setSender(userAddress)
const result = await client.core.simulateTransaction({ transaction: tx })
if (result.$kind === 'FailedTransaction') {
  throw new Error(result.FailedTransaction.status.error?.message ?? 'Simulation failed')
}
```
