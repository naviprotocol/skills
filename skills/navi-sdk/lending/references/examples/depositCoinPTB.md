# depositCoinPTB

```typescript
import { depositCoinPTB, getPool, getAddressBalance, getCoins, mergeCoinsPTB } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'

const tx = new Transaction()
const pool = await getPool(USDC_TYPE)

const coins = await getCoins(userAddress, { coinType: pool.suiCoinType })
const { addressBalance } = await getAddressBalance(client, { owner: userAddress, coinType: pool.suiCoinType })
const mergedCoin = mergeCoinsPTB(tx, coins, { balance: 1000000, coinType: pool.suiCoinType, addressBalance })

await depositCoinPTB(tx, pool, mergedCoin, { amount: 1000000 })

const result = await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
```
