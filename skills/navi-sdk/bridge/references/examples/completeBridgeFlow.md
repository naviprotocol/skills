# Complete Bridge Flow

```typescript
import {
  config, getSupportChains, searchSupportTokens,
  getQuote, swap, getTransaction
} from '@naviprotocol/astros-bridge-sdk'
import { SuiClient, getFullnodeUrl } from '@mysten/sui/client'

// 1. Configure
config({ apiKey: 'your-key' })
const suiClient = new SuiClient({ url: getFullnodeUrl('mainnet') })

// 2. Find tokens
const suiSUI = (await searchSupportTokens(1999, 'SUI'))[0]
const ethUSDC = (await searchSupportTokens(1, 'USDC'))[0]

// 3. Get quote
const { routes } = await getQuote(suiSUI, ethUSDC, '2000000000', {
  slippageBps: 100  // 1%
})
const bestRoute = routes[0]
console.log(`Best route: ${bestRoute.amount_out} USDC via ${bestRoute.provider}`)

// 4. Execute bridge
const bridgeTx = await swap(
  bestRoute,
  suiAddress,
  ethAddress,
  { sui: { provider: suiClient, signTransaction: suiSigner } }
)

// 5. Poll for completion
const checkStatus = async () => {
  const tx = await getTransaction(bridgeTx.bridgeSourceTxHash)
  if (tx.bridgeStatus === 'completed') {
    console.log('Bridge complete!')
  } else if (tx.bridgeStatus === 'fail') {
    console.log('Bridge failed, check for refund')
  } else {
    setTimeout(checkStatus, 30000)  // check every 30s
  }
}
checkStatus()
```
