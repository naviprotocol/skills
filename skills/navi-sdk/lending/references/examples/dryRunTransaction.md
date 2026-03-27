# dryRunTransaction — Validate Before Executing

Use `dryRunTransactionBlock` to simulate a transaction and check for errors before actually executing it.

```typescript
import { depositCoinPTB, getPool, updateOraclePriceBeforeUserOperationPTB } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'
import { SuiClient, getFullnodeUrl } from '@mysten/sui/client'

const client = new SuiClient({ url: getFullnodeUrl('mainnet') })
const tx = new Transaction()
const pool = await getPool('0x2::sui::SUI')

await updateOraclePriceBeforeUserOperationPTB(tx, userAddress, [pool])
const [toDeposit] = tx.splitCoins(tx.gas, [1e9])
await depositCoinPTB(tx, '0x2::sui::SUI', toDeposit)

// Dry run to validate
tx.setSender(userAddress)
const dryRunTxBytes = await tx.build({ client })
const res = await client.dryRunTransactionBlock({ transactionBlock: dryRunTxBytes })

if (res.executionErrorSource === null) {
  // Transaction is valid — safe to execute
  const result = await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
} else {
  console.error('Transaction would fail:', res.executionErrorSource)
}
```
