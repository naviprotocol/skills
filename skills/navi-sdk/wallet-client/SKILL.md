---
name: wallet-client
description: Integrate @naviprotocol/wallet-client into TypeScript applications for wallet portfolios, signing, simulation and the lending, swap or staking modules.
---

# @naviprotocol/wallet-client

Create a `WalletClient` with a Sui v2 signer and optional `client: { network, grpc: { url } }`. For a watch-only address use `new WatchSigner(owner)`. The package declares additional peers for BCS, Pyth and Suilend in its manifest.

- Access `wallet.balance`, `wallet.lending`, `wallet.swap`, `wallet.volo` and `wallet.haedal` through the client instance. The implementation shares module instances, so use one active wallet client per module runtime.
- `wallet.balance.updatePortfolio()` refreshes the portfolio. With Core balance reads the portfolio includes address-held funds alongside coin objects.
- For a composed PTB, `wallet.signExecuteTransaction({ transaction, dryRun: true })` simulates. With a signing-capable signer, omitting `dryRun` submits the transaction.

[Type reference](references/types.md) · [Worked example](references/examples/readPortfolio.md)
