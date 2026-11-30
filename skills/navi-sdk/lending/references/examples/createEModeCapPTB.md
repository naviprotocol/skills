# createEModeCapPTB

```typescript
import { createEModeCapPTB } from '@naviprotocol/lending'

const tx = new Transaction()
const accountCap = await createEModeCapPTB(tx, emodeId)
tx.transferObjects([accountCap], userAddress)
```
