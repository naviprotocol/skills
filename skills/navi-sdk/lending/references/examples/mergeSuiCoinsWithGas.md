# mergeCoinsPTB — Merge SUI Coins with Gas Coin

When working with SUI coins, use `useGasCoin: true` to include the gas coin in the merge.

```typescript
import { getCoins, mergeCoinsPTB, depositCoinPTB } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'

const coinType = '0x2::sui::SUI'
const userCoins = await getCoins(userAddress, { coinType })

const tx = new Transaction()
const mergedCoin = mergeCoinsPTB(tx, userCoins, {
  useGasCoin: true,   // include gas coin in merge for SUI
  balance: 1e9         // split 1 SUI from merged result
})

await depositCoinPTB(tx, coinType, mergedCoin, { amount: 1e9 })

const result = await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
```
