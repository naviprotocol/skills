---
name: navi-sdk
description: "NAVI Protocol TypeScript SDK guide for Sui blockchain DeFi development. Use this skill whenever a developer asks about NAVI Protocol, Sui DeFi, token swapping, cross-chain bridging, lending/borrowing, flash loans, or DCA orders on Sui. Trigger on mentions of: @naviprotocol packages, Sui swap, Sui lending, Sui bridge, NAVI SDK, astros-aggregator, astros-bridge, astros-dca, or any DeFi coding task targeting the Sui ecosystem with NAVI."
---

# NAVI Protocol TypeScript SDK

NAVI Protocol SDK is a comprehensive DeFi SDK collection for the Sui blockchain, organized as a pnpm monorepo. It covers token swapping, cross-chain bridging, lending/borrowing, flash loans, and DCA.

## Quick Navigation

This is the **index skill**. Based on the developer's task, read the appropriate sub-skill for detailed guidance:

| Task | Skill | Path |
|------|-------|------|
| Token swapping (DEX aggregation) | swap | `swap/SKILL.md` |
| DCA (Dollar Cost Averaging) orders | dca | `dca/SKILL.md` |
| Lending, borrowing, repaying | lending | `lending/SKILL.md` |
| Flash loans | lending | `lending/SKILL.md` |
| Liquidation | lending | `lending/SKILL.md` |
| Rewards & incentives | lending | `lending/SKILL.md` |
| E-Mode (Efficiency Mode) | lending | `lending/SKILL.md` |
| Cross-chain bridging | bridge | `bridge/SKILL.md` |

After identifying the task category, **read the corresponding sub-skill** for full API reference, code examples, and best practices.

## Packages Overview

```
@naviprotocol/astros-aggregator-sdk  — DEX aggregation & swaps
@naviprotocol/astros-dca-sdk         — Dollar Cost Averaging orders
@naviprotocol/astros-bridge-sdk      — Cross-chain bridging
@naviprotocol/lending                — Lending, borrowing, flash loans
```

## Common Patterns Across All Packages

### Programmable Transaction Blocks (PTB)

All write operations use PTB-suffixed functions that build transaction steps without executing them. This lets you compose multiple operations into a single atomic transaction:

```typescript
import { Transaction } from '@mysten/sui/transactions'

const tx = new Transaction()
// Add operations to tx via *PTB() functions
// Then sign and execute
```

### SuiClient Setup

```typescript
import { SuiClient, getFullnodeUrl } from '@mysten/sui/client'

const client = new SuiClient({ url: getFullnodeUrl('mainnet') })
```

### Keypair Signing

```typescript
import { Ed25519Keypair } from '@mysten/sui/keypairs/ed25519'

const keypair = Ed25519Keypair.deriveKeypair(mnemonic)
const result = await client.signAndExecuteTransaction({
  transaction: tx,
  signer: keypair,
})
```
