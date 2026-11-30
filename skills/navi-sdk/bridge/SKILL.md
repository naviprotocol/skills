---
name: bridge
description: "NAVI Protocol cross-chain bridge skill for transferring tokens between blockchains. Use whenever a developer needs to: bridge tokens between Sui and other chains, get bridge quotes, execute cross-chain swaps, check bridge transaction status, query supported chains/tokens, or work with @naviprotocol/astros-bridge-sdk. Also trigger for: cross-chain transfer, Sui to Ethereum, Sui to Solana, Mayan bridge, bridge transaction history, multi-chain wallet connection, or any cross-chain DeFi operation involving Sui."
---

# Bridge Skill — @naviprotocol/astros-bridge-sdk

Cross-chain bridge SDK for transferring tokens between Sui and other blockchain networks (Ethereum, Solana, Polygon, Avalanche, Arbitrum) via Mayan Finance.

For detailed type reference, see `references/types.md` in this skill directory.
For code examples, see `references/examples/` in this skill directory.

## Documentation

- Astros Bridge SDK: http://sdk.naviprotocol.io/bridge

## Installation

```bash
npm install @naviprotocol/astros-bridge-sdk @mysten/sui@^2
```

## Core Concepts

- The bridge uses **Mayan Finance** as the underlying provider
- Supports three blockchain families: **Sui**, **EVM** (Ethereum, Polygon, Arbitrum, Avalanche), **Solana**
- Each chain family requires its own wallet connection for signing
- Transactions go through a `processing` → `completed` / `fail` lifecycle

---

## Configuration

> Example: `references/examples/config.md`

---

## API Reference

### `getSupportChains(): Promise<Chain[]>`

Get all supported blockchain networks.

> Example: `references/examples/getSupportChains.md`

**Known chain IDs:**
- Sui: `1999`
- Solana: `0`
- Ethereum, Polygon, Avalanche, Arbitrum: standard EVM chain IDs

### `getSupportTokens(chainId, page?, pageSize?): Promise<Token[]>`

Get supported tokens for a specific chain with pagination.

> Example: `references/examples/getSupportTokens.md`

### `searchSupportTokens(chainId, keyword): Promise<Token[]>`

Search tokens by name or symbol on a chain.

> Example: `references/examples/searchSupportTokens.md`

### `getQuote(from, to, amount, options?): Promise<{ routes: BridgeSwapQuote[] }>`

Get cross-chain swap quotes. Pass full `Token` objects and a human-readable source-token amount (e.g. `"1.5"` for 1.5 SUI). Select tokens by chain and address. The SDK sends `BRIDGE_QUOTE_CAPABILITIES` including `fastMctp: "1"` for Circle CCTP v2 routes.

> Example: `references/examples/getQuote.md`

### `swap(quote, fromAddress, toAddress, walletConnection, referrerAddresses?): Promise<BridgeSwapTransaction>`

Submit through the source chain wallet. On Sui, supply a v2 Core/gRPC provider and a wallet callback that returns signed bytes and signature. For a referred Sui-source MCTP or Fast MCTP pre-swap, `preswapRouting: 'mayan'` uses Mayan routing and simulates before signing. On `BRIDGE_QUOTE_EXPIRED`, fetch and review a fresh quote.

> Example: `references/examples/swap.md`

### `getTransaction(hash): Promise<BridgeSwapTransaction>`

Get details of a bridge transaction by hash.

> Example: `references/examples/getTransaction.md`

### `getWalletTransactions(address, page?, limit?): Promise<{ transactions: BridgeSwapTransaction[] }>`

Get bridge transaction history for a wallet.

> Example: `references/examples/getWalletTransactions.md`

---

## Complete Bridge Flow Example

> Example: `references/examples/completeBridgeFlow.md`

---

## Best Practices

1. **Always verify token objects** — use `searchSupportTokens` to get full Token objects; don't construct them manually
2. **Set reasonable slippage** — 50-100 bps (0.5-1%) is typical for cross-chain bridges
3. **Handle all three states** — bridge transactions can be `processing`, `completed`, or `fail`
4. **Check for refunds** — failed transactions may trigger refunds; check `bridgeRefundTxHash`
5. **Timeout handling** — bridge operations can take minutes; implement proper polling with exponential backoff
6. **Multi-chain wallets** — only provide wallet connections for the chains involved in the bridge
7. **API timeout** — the bridge API has a 30-second timeout; handle network errors gracefully
