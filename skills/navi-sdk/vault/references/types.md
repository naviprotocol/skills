# Vault types

| Type | Fields and units |
| --- | --- |
| `Vault` | `id` is the object ID. `source` is `navi` or `volo`. `protocol` identifies the strategy provider and can also be `astros`. `assets.baseCoin` gives the coin type and decimals. APY fields are nullable fractions. |
| `WithdrawTarget` | `{ kind: 'amount', amount: '1.5' }`, `{ kind: 'shares', shares: 123n }` or `{ kind: 'all' }`. |
| `PendingRequest` | `requestId`, `receiptId`, `vaultId`, `type`, human-unit `amount`, raw `shares` and expected `executeTime`. |
| `VaultSdkError` | Inspect its `code` to distinguish vault status/amount constraints from query failures. |
