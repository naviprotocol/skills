# Flash Loan Complete Example

```typescript
import { flashloanPTB, repayFlashLoanPTB, getPool, updateOraclePriceBeforeUserOperationPTB } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'

const tx = new Transaction()
const pool = await getPool('SUI')

// Update oracle prices before flash loan (required)
await updateOraclePriceBeforeUserOperationPTB(tx, userAddress, [pool])

// 1. Borrow 1000 SUI via flash loan
const [balance, receipt] = await flashloanPTB(tx, 'SUI', 1000000000000)

// 2. Use the borrowed funds (e.g., arbitrage, liquidation, etc.)
// ... your logic here using `balance` ...

// 3. Repay flash loan (must include fee)
await repayFlashLoanPTB(tx, 'SUI', receipt, repayBalance)

const result = await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
```
