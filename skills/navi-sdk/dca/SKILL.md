---
name: dca
description: "NAVI Protocol DCA (Dollar Cost Averaging) skill for Sui blockchain. Use whenever a developer needs to: set up DCA orders, query DCA order status, cancel DCA orders, configure recurring buy schedules, or work with @naviprotocol/astros-dca-sdk. Also trigger for mentions of: DCA order, recurring buy, dollar cost averaging, scheduled swap, auto-invest on Sui."
---

# DCA Skill — @naviprotocol/astros-dca-sdk

Dollar Cost Averaging order management on Sui blockchain.

For detailed type reference, see `references/types.md` in this skill directory.
For code examples, see `references/examples/` in this skill directory.

---

## Installation

```bash
npm install @naviprotocol/astros-dca-sdk @mysten/sui@^2
```

## Core Concepts

DCA orders automatically execute recurring swaps at specified intervals. The protocol handles execution on-chain. All amounts must be in **atomic units** (e.g., 1 SUI = 1,000,000,000).

## Configuration

### `getDcaConfig(options?): DcaConfig`

Get DCA contract configuration (contract address, global config, registry).

> Example: `references/examples/getDcaConfig.md`

### `getDcaPackageId(options?): string`

Get the DCA contract package ID.

## API Reference

### `createDcaOrder(client, userAddress, params, dcaOptions?)`

With a SuiGrpcClient, pass `{ core: client.core }` to the coin helpers and `createDcaOrder` to satisfy their Core client type. Creates a new DCA order. Returns an unsigned `Transaction` to sign and execute.

> Example: `references/examples/createDcaOrder.md`

**TimeUnit enum:**
```typescript
enum TimeUnit {
  MINUTE = "minute",
  HOUR = "hour",
  DAY = "day",
  WEEK = "week",    // converted to 7 days internally
  MONTH = "month"   // converted to 30 days internally
}
```

### `cancelDcaOrder(params, receiptId, ownerAddress, dcaOptions?)`

Cancel an active DCA order. Requires the `receiptId` (ownership proof NFT) from the API response.

> Example: `references/examples/cancelDcaOrder.md`

### `getUserDcaOrders(userAddress, options?)`

Query orders for a specific user with pagination and status filtering.

> Example: `references/examples/getUserDcaOrders.md`

### `getDcaOrderDetails(orderId, baseUrl?)`

Get full order details including execution history.

> Example: `references/examples/getDcaOrderDetails.md`

### `listDcaOrders(options?)`

List all DCA orders, optionally filtered by status or creator.

> Example: `references/examples/listDcaOrders.md`

### `dryRunDcaTransaction(tx, { client })`

Set the transaction sender and pass the v2 Core client used to build the order. Inspect `effects?.status?.status` before signing. Coin selection can combine coin objects and funds held directly at the address when the client exposes Core balance reads.

## DCA Price Range

Price range provides slippage protection per execution cycle:

- `minBuyPrice`: The cheapest rate — user gets MORE of the target token
- `maxBuyPrice`: The most expensive rate — user gets LESS of the target token
- Orders only execute when: `minBuyPrice <= actualPrice <= maxBuyPrice`
- Both prices are input-token atoms per one whole output token. Use null for an unbounded side.

### `getCoinForDca(client, tx, address, coinType, amount): Promise<TransactionResult>`

Prepare a coin object for DCA order creation. Handles coin selection, merging, and splitting.

> Example: `references/examples/getCoinForDca.md`

### `DcaOrderStatus` enum

```typescript
enum DcaOrderStatus {
  ACTIVE = 'active',
  COMPLETED = 'completed',
  CANCELED = 'canceled'
}
```

## Utility Functions

### `toAtomicString(amount): string`

Convert a number/string/bigint to an atomic string representation.

### `validateDcaOrderParams(params): void`

Validate DCA order parameters. Throws on invalid input.

### `convertToRawParams(params, decimals?): DcaOrderParamsRaw`

Convert user-facing `DcaOrderParams` to internal raw parameters.

### `timeUnitToNumber(unit): number`

Convert a `TimeUnit` enum value to its numeric representation.

### `normalizeDuration(duration): { value: number; unit: number }`

Normalize a duration (handles `WEEK` → 7 days, `MONTH` → 30 days conversion).

### `startTimeToDuration(startTime): Duration`

Convert a start timestamp to a cliff duration relative to current time.

## Common DCA Patterns

**Weekly BTC accumulation with price limits:**

> Example: `references/examples/weeklyBtcAccumulation.md`

---

## Best Practices

1. **Use atomic units** for all DCA amounts — multiply by 10^decimals
2. **Store `receiptId`** from DCA order queries — it's required for cancellation
3. **Monitor order progress** — use `getDcaOrderDetails` to track execution history
4. **Set reasonable price ranges** — too narrow ranges may cause orders to skip executions
5. **Account for total deposit** — `depositedAmount` is the total budget split across all executions
