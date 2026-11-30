# getQuote

```typescript
import { getQuote, getSupportTokens, searchSupportTokens } from '@naviprotocol/astros-bridge-sdk'

// Get tokens
const suiTokens = await searchSupportTokens(1999, 'SUI')
const ethTokens = await searchSupportTokens(1, 'USDC')
const suiNative = suiTokens.find(t => t.address === suiTokenAddress)
const ethUSDC = ethTokens.find(t => t.address === ethUsdcAddress)
if (!suiNative || !ethUSDC) throw new Error('Selected bridge tokens unavailable')

// Get quote
const { routes } = await getQuote(
  suiNative,      // from token (full Token object)
  ethUSDC,        // to token (full Token object)
  '1',   // 1 SUI
  {
    slippageBps: 50,    // 0.5% slippage (in basis points)
    referrerBps: 100    // 1% referrer fee (optional)
  }
)

routes.forEach(route => {
  console.log(`Provider: ${route.provider}`)
  console.log(`In: ${route.amount_in} ${route.from_token.symbol}`)
  console.log(`Out: ${route.amount_out} ${route.to_token.symbol}`)
  console.log(`Fee: ${route.total_fee}`)
  console.log(`Duration: ~${route.spend_duration}s`)
})
```
