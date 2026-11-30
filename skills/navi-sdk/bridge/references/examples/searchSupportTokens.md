# searchSupportTokens

```typescript
import { searchSupportTokens } from '@naviprotocol/astros-bridge-sdk'

const usdcTokens = await searchSupportTokens(1999, 'USDC')
const suiUSDC = usdcTokens.find(token => token.address === usdcTokenAddress)
```
