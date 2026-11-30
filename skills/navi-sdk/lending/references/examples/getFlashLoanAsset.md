# getFlashLoanAsset — Find by Different Identifiers

Look up a flash loan asset by coin type, asset ID, or Pool object.

```typescript
import { getFlashLoanAsset, getPools } from '@naviprotocol/lending'

// By coin type
const byType = await getFlashLoanAsset('0x2::sui::SUI')
console.log(`Fee: ${byType?.flashloanFee}, Max: ${byType?.max}`)

// By asset ID
const byId = await getFlashLoanAsset(7) // NAVX
console.log(`Coin type: ${byId?.coinType}`)

// By Pool object
const pools = await getPools()
const navxPool = pools.find(p => p.token.symbol === 'NAVX')
if (!navxPool) throw new Error('NAVX pool unavailable')
const byPool = await getFlashLoanAsset(navxPool)
```
