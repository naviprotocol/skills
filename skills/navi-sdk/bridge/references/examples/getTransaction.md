# getTransaction

```typescript
import { getTransaction } from '@naviprotocol/astros-bridge-sdk'

const tx = await getTransaction(txHash)
console.log(`Status: ${tx.bridgeStatus}`)  // 'processing' | 'completed' | 'fail'
console.log(`From: ${tx.bridgeFromToken.symbol} on chain ${tx.sourceChainId}`)
console.log(`To: ${tx.bridgeToToken.symbol} on chain ${tx.destChainId}`)
```
