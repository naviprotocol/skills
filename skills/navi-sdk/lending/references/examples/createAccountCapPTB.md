# createAccountCapPTB

```typescript
import { createAccountCapPTB, depositCoinPTB } from '@naviprotocol/lending'

const tx = new Transaction()
const accountCap = await createAccountCapPTB(tx)
await depositCoinPTB(tx, '0x2::sui::SUI', coinObject, { accountCap })
tx.transferObjects([accountCap], userAddress)
```
