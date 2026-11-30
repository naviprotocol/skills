---
name: navi-sdk
description: Use the NAVI TypeScript SDKs to integrate swaps, lending, DCA, bridging, Multiply, vaults, or a modular Sui wallet into an application.
---

# NAVI Protocol TypeScript SDK

Select the package by the operation the application needs. Versions below are from the package manifests at [monorepo commit 67ea13d](https://github.com/naviprotocol/naviprotocol-monorepo/tree/67ea13d1486a698305fd7b4d294cb026c38e43c8/packages).

| Task | Package | Source version |
| --- | --- | --- |
| [Quote or compose a same-chain token swap](swap/SKILL.md) | `@naviprotocol/astros-aggregator-sdk` | 2.0.10 |
| [Discover lending markets and pools, manage debt, rewards or E-Mode](lending/SKILL.md) | `@naviprotocol/lending` | 2.2.1 |
| [Create, query or cancel recurring swap orders](dca/SKILL.md) | `@naviprotocol/astros-dca-sdk` | 2.0.2 |
| [Quote, submit or track a cross-chain transfer](bridge/SKILL.md) | `@naviprotocol/astros-bridge-sdk` | 2.2.0 |
| [Quote and build a leveraged position using a registry-bound AccountCap](multiply/SKILL.md) | `@naviprotocol/multiply` | 0.3.1 |
| [Discover vaults, deposit, withdraw or track asynchronous settlement](vault/SKILL.md) | `@naviprotocol/vault` | 0.1.0 |
| [Integrate a signer, balances and DeFi modules in a TypeScript wallet](wallet-client/SKILL.md) | `@naviprotocol/wallet-client` | 2.0.13 |

## Sui client and transactions

The packages target Sui v2. For an integration that uses all seven, the common Sui peer range is `>=2.20.2 <3`. Use the existing application's configured gRPC endpoint for chain reads and simulation.

```typescript
import { SuiGrpcClient } from '@mysten/sui/grpc'

const client = new SuiGrpcClient({ network: 'mainnet', baseUrl: 'https://fullnode.mainnet.sui.io:443' })
```

Lending, swap, Multiply and vault builders append commands to a caller-owned transaction. DCA create/cancel return a new unsigned transaction. Bridge `swap` signs through the source wallet adapter and submits. Wallet Client distinguishes simulation and submission with its `dryRun` option. Check the selected package's amount units before building a transaction.
