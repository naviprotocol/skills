# swap

```typescript
import { swap } from '@naviprotocol/astros-bridge-sdk'

const selectedRoute = routes[0]
if (!selectedRoute) throw new Error('No bridge route')

const transaction = await swap(
  selectedRoute,
  '0xSuiSenderAddress',
  '0xEVMRecipientAddress',
  {
    sui: {
      provider: suiClient,
      signTransaction: suiSigner  // connected wallet callback returning signed bytes and signature
    }
    // evm: { signer, overrides: null, permit: null, waitForTransaction }
    // solana: { signTransaction, connection }
  },
  {
    sui: '0xSuiReferrer',
    evm: '0xEVMReferrer',
    solana: 'SolanaReferrerPubkey'
  }
)

console.log(`TX Hash: ${transaction.bridgeSourceTxHash}`)
console.log(`Status: ${transaction.bridgeStatus}`)
```
