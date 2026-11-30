---
name: vault
description: Build integrations for NAVI and Volo vault discovery, positions, deposits, withdrawals, rewards and pending settlement with the NAVI Vault SDK.
---

# @naviprotocol/vault

Install `@naviprotocol/vault@^0.1.0` with `@mysten/sui@^2.16.0`.

- Use `getVaults()`, `getVault(id)` and `getPositions(owner)` for discovery. The unified builders dispatch on `vault.source`. NAVI builders use the deployment configuration carried by the resolved vault. Preserve `vault.navi.originalPackage` for receipt type matching and `vault.navi.lendingEnv` for lending reads when supplied.
- `depositPTB(tx, vault, owner, "1.5")` accepts human units of the base coin. To compose a raw PTB amount argument, supply the matching coin via `options.coin`. Raw bigint builders are available in the `navi` and `volo` namespaces.
- `withdrawPTB(tx, vault, owner, target)` accepts a human amount, raw shares or all shares. NAVI settles immediately and auto-transfers the resulting coin. Set `disableAutoTransfer: true` to consume it in the same PTB.
- Volo deposits and withdrawals create requests for later settlement. Read `getPendingRequests(owner, { vault: vault.id })` and use the matching deposit/withdraw cancellation builder with the returned request. For NAVI receipt rewards use `getVaultRewards(vault, owner)` and `claimRewardsPTB`.

[Type reference](references/types.md) · [Worked example](references/examples/withdraw.md)
