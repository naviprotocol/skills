# createAccountCapPTB

```typescript
import { createAccountCapPTB, getAccountCapOwnerPTB } from '@naviprotocol/lending'

const tx = new Transaction()
const accountCap = await createAccountCapPTB(tx)
await depositCoinPTB(tx, 'SUI', coinObject, { accountCap })
```
