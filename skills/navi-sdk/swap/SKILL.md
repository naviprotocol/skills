---
name: swap
description: "NAVI Protocol DEX aggregation swap skill for Sui blockchain. Use whenever a developer needs to: get swap quotes, execute token swaps, configure DEX routing, handle slippage, or work with @naviprotocol/astros-aggregator-sdk. Also trigger for mentions of: Sui swap, DEX aggregator, Cetus, DeepBook, Turbos, Aftermath, Bluefin, swap quote, swap PTB, or token exchange on Sui."
---

# Swap Skill — @naviprotocol/astros-aggregator-sdk

DEX aggregation for optimal token swaps on Sui blockchain.

For detailed type reference, see `references/types.md` in this skill directory.
For code examples, see `references/examples/` in this skill directory.

---

## Documentation

- Astros Aggregator SDK: http://sdk.naviprotocol.io/swap

## Installation

```bash
npm install @naviprotocol/astros-aggregator-sdk @mysten/sui@^2
```

## Core Concepts

The aggregator routes swaps through DEXes and liquid-staking providers to find the best rates. It supports multi-hop routing and split trades. Use the same SDK version to quote and build. Version 2.0.10 sends routing capability version 20, including the Aftermath v5 integration. An unknown provider hop causes the builder to throw.

## API Reference

### `getQuote(fromCoin, toCoin, amount, apiKey?, swapOptions?)`

Fetches the best swap route from the aggregator API.

> Example: `references/examples/getQuote.md`

**Quote response fields:**
- `routes` — array of available swap routes
- `amount_in` / `amount_out` — input/output amounts
- `from_token` / `to_token` — token details with address, decimals, price
- `is_accurate` — whether the quote passed dry run validation
- `high_price_impact` — risk indicator for large trades

### `swapPTB(address, tx, fromCoin, toCoin, coin, amount, minAmountOut, apiKey?, swapOptions?)`

Complete swap orchestration — gets a quote and builds the swap PTB in one call. Returns the output coin object.

> Example: `references/examples/swapPTB.md`

### `buildSwapPTBFromQuote(address, tx, minAmountOut, coinIn, quote, referral?, ifPrint?, apiKey?, swapOptions?)`

Build a swap PTB from an existing quote. Useful when you want to inspect the quote before executing.

> Example: `references/examples/buildSwapPTBFromQuote.md`

### `dryRunSwapTransaction(tx, { client })`

Set the sender before simulation. Check `result.effects?.status?.status` for success. A quote-level `is_accurate` flag describes the quoted route and can be absent.

### `executeTransaction(tx, signer, options?)`

Build, sign, attempt the Shio auction, and submit the signed transaction through the client. Auction errors are logged and submission continues.

> Example: `references/examples/executeTransaction.md`

### `getCoinPTB(address, coinType, amount, tx, client)`

Prepare a coin object for use in swap transactions. Handles coin selection, merging, and splitting automatically.

### `getCoins(client, address, coinType?)`

Fetch all coin objects of a given type for a wallet address.

### `checkIfNAVIIntegrated(digest, client): Promise<boolean>`

Check whether a transaction contains NAVI aggregator integration.

> Example: `references/examples/checkIfNAVIIntegrated.md`

## Configuration

Use `swapOptions.baseUrl` for the quote endpoint. Use `configureNaviAggregatorSdk({ services: { naviOpenApi } })` for internal NAVI Open API calls.

### `AggregatorConfig`

Global configuration object containing contract addresses, API URLs, and DEX-specific settings.

### `updateConfig(newConfig)`

Update the aggregator configuration. Accepts a partial config object.

> Example: `references/examples/updateConfig.md`

## Swap Options Reference

```typescript
interface SwapOptions {
  baseUrl?: string        // custom API endpoint
  dexList?: Dex[]         // restrict to specific DEXes
  byAmountIn?: boolean    // true=input amount, false=output amount
  depth?: number          // max routing depth (default: 3)
  slippage?: number       // 0-1, e.g., 0.01 = 1%
  feeOption?: FeeOption   // { fee: number, receiverAddress: string }
  serviceFee?: FeeOption  // service fee configuration
  services?: { naviOpenApi?: { baseUrl?: string; headers?: Record<string, string> } }
  ifPrint?: boolean       // debug output
}
```

## Provider filters

Import the string-valued `Dex` enum from the SDK. For example, pass `dexList: [Dex.CETUS_DLMM, Dex.FLOWX_AMM]` to restrict the quote to those providers. The full enum is in `references/types.md`.

## Common Swap Patterns

**Simple SUI → USDC swap:**

> Example: `references/examples/simpleSwap.md`

**Swap with fee collection:**

> Example: `references/examples/swapWithFee.md`

**Swap with DEX filter (restrict to specific DEXes):**

> Example: `references/examples/swapWithDexFilter.md`

---

## Mandatory Rules

> **These rules MUST be followed. Violating them will cause swap failures.**

1. **Must set `slippage` or `minAmountOut`** — Every swap MUST have slippage protection. Either pass `slippage` (0-1, e.g., `0.01` = 1%) in `swapOptions`, or provide a non-zero `minAmountOut`. The builder throws when both are omitted. Slippage is applied during PTB construction. Pass large quote amounts as decimal integer strings to preserve precision.

---

## Best Practices

1. **Check `is_accurate`** on quotes — if false, the dry run failed and the trade may revert
2. **Watch for `high_price_impact`** — warn users before executing large trades
3. **Handle gas properly** — `getCoinPTB` automatically manages SUI gas coin separation
4. **Validate amounts** are in the correct unit (atomic units vs human-readable)
5. **Handle gas estimation** — use `dryRunSwapTransaction` before executing
