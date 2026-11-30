# getBorrowFee

```typescript
import { getBorrowFee } from '@naviprotocol/lending'

const globalFee = await getBorrowFee()
const specificFee = await getBorrowFee({ address: userAddress, asset: '0x2::sui::SUI' })
```
