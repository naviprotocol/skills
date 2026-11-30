# updateOraclePriceBeforeUserOperationPTB

```typescript
import { updateOraclePriceBeforeUserOperationPTB, getPool } from '@naviprotocol/lending'

const tx = new Transaction()
const pool = await getPool(USDC_TYPE)
await updateOraclePriceBeforeUserOperationPTB(tx, userAddress, [pool])
// ... then add your borrow/withdraw operations
```
