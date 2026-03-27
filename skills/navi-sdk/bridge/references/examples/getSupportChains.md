# getSupportChains

```typescript
import { getSupportChains } from '@naviprotocol/astros-bridge-sdk'

const chains = await getSupportChains()
chains.forEach(chain => {
  console.log(`${chain.name} (ID: ${chain.id})`)
  console.log(`  Native: ${chain.nativeCurrency.symbol}`)
  console.log(`  Explorer: ${chain.blockExplorers.default.url}`)
})
```
