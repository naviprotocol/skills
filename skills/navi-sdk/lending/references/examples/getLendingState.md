# getLendingState

```typescript
import { getLendingState } from '@naviprotocol/lending'

const state = await getLendingState(userAddress)
state.forEach(info => {
  console.log(`Asset ${info.assetId}: supplied ${info.supplyBalance}, borrowed ${info.borrowBalance}`)
})
```
