# swap

```typescript
import { swap } from '@naviprotocol/astros-bridge-sdk'

const selectedRoute = routes[0]

const transaction = await swap(
  selectedRoute,
  '0xSuiSenderAddress',
  '0xEVMRecipientAddress',
  {
    sui: {
      provider: suiClient,
      signTransaction: async ({ transaction }) => {
        // Sign using your wallet adapter
        return { bytes: '...', signature: '...' }
      }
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
