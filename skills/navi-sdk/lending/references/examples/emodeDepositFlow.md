# E-Mode Complete Deposit Flow

Create an E-Mode account cap and deposit in one transaction.

```typescript
import { createEModeCapPTB, depositCoinPTB, getPool } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'

// 1. Find a pool with E-Mode support
const pool = await getPool('0x2::sui::SUI')
const mode = pool.emodes.find(m => m.isActive && m.assets.some(a => a.assetId === pool.id && a.isCollateral))
if (!mode) throw new Error('No active SUI collateral E-Mode in this market')
const emodeId = mode.emodeId

// 2. Create E-Mode cap and deposit
const tx = new Transaction()
const accountCap = await createEModeCapPTB(tx, emodeId)

// 3. Deposit with the E-Mode account cap
const [toDeposit] = tx.splitCoins(tx.gas, [1e9])
await depositCoinPTB(tx, '0x2::sui::SUI', toDeposit, { accountCap })

// 4. Transfer account cap to user for future use
tx.transferObjects([accountCap], userAddress)

const result = await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
```
