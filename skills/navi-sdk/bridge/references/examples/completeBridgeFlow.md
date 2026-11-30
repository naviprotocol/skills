# Complete Bridge Flow

```typescript
import {
  config, searchSupportTokens,
  getQuote, swap, getTransaction
} from '@naviprotocol/astros-bridge-sdk'
import { SuiGrpcClient } from '@mysten/sui/grpc'

// 1. Configure
config({ apiKey: 'your-key' })
const suiClient = new SuiGrpcClient({ network: 'mainnet', baseUrl: 'https://fullnode.mainnet.sui.io:443' })

// 2. Find tokens
const suiSUI = (await searchSupportTokens(1999, 'SUI')).find(t => t.address === suiTokenAddress)
const ethUSDC = (await searchSupportTokens(1, 'USDC')).find(t => t.address === ethUsdcAddress)
if (!suiSUI || !ethUSDC) throw new Error('Selected bridge tokens unavailable')

// 3. Get quote
const { routes } = await getQuote(suiSUI, ethUSDC, '2', {
  slippageBps: 100  // 1%
})
const bestRoute = routes[0]
if (!bestRoute) throw new Error('No bridge route')
console.log(`Best route: ${bestRoute.amount_out} USDC via ${bestRoute.provider}`)

// 4. Execute bridge
const bridgeTx = await swap(
  bestRoute,
  suiAddress,
  ethAddress,
  { sui: { provider: { core: suiClient.core, network: 'mainnet' }, signTransaction: suiSigner } }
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
