# getWalletTransactions

```typescript
import { getWalletTransactions } from '@naviprotocol/astros-bridge-sdk'

const { transactions } = await getWalletTransactions(userAddress, 1, 20)
transactions.forEach(tx => {
  console.log(`${tx.bridgeFromToken.symbol} → ${tx.bridgeToToken.symbol}: ${tx.bridgeStatus}`)
})
```
