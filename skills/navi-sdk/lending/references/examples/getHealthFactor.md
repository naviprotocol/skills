# getHealthFactor

```typescript
import { getHealthFactor } from '@naviprotocol/lending'

const hf = await getHealthFactor(userAddress)
if (hf < 1.2) console.warn('Position at risk!')
```
