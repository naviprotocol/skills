# Read a portfolio for a watch-only wallet

```typescript
import { WalletClient, WatchSigner } from '@naviprotocol/wallet-client'

export async function readPortfolio(owner: string, grpcUrl: string) {
  const wallet = new WalletClient({
    signer: new WatchSigner(owner),
    client: { network: 'mainnet', grpc: { url: grpcUrl } },
    configs: { balance: { disableCoinPolling: true } }
  })
  await wallet.balance.updatePortfolio()
  return wallet.balance.portfolio
}
```
