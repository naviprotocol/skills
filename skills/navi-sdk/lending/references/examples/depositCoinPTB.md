# depositCoinPTB

```typescript
import { depositCoinPTB, getPool, getCoins, mergeCoinsPTB } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'

const tx = new Transaction()
const pool = await getPool('USDC')

const coins = await getCoins(userAddress, { coinType: pool.suiCoinType })
const mergedCoin = mergeCoinsPTB(tx, coins, { balance: 1000000 }) // 1 USDC

await depositCoinPTB(tx, 'USDC', mergedCoin, { amount: 1000000 })

const result = await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
```
