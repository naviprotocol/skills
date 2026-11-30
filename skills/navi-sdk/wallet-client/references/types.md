# Wallet client types

| Export | Use |
| --- | --- |
| `WalletClientOptions` | Requires `signer`. Optional `client` configures transports and `configs` supplies per-module overrides. Without a client, the SDK uses public mainnet gRPC. |
| `WatchSigner` / `WebSigner` | Use a watch signer for reads and simulations. Implement the abstract web signer callbacks to sign through an application wallet. |
| `NaviDryRunTransactionResult` / `NaviExecuteTransactionResult` | Use `kind` (`dryRun` or `execute`) to distinguish the operation. Inspect `effects?.status`, events and balance changes. `digest` is optional. |
