# getAllFlashLoanAssets

```typescript
import { getAllFlashLoanAssets } from '@naviprotocol/lending'

const assets = await getAllFlashLoanAssets()
assets.forEach(a => {
  console.log(`${a.symbol}: fee ${a.fee}%, max ${a.maxAmount}`)
})
```
