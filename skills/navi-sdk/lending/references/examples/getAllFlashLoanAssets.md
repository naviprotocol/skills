# getAllFlashLoanAssets

```typescript
import { getAllFlashLoanAssets } from '@naviprotocol/lending'

const assets = await getAllFlashLoanAssets()
assets.forEach(a => {
  console.log(`${a.coinType}: fee rate ${a.flashloanFee}, max ${a.max}`)
})
```
