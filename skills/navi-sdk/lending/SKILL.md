---
name: lending
description: "NAVI Protocol lending skill for Sui blockchain DeFi development. Use whenever a developer needs to: deposit/supply tokens, borrow tokens, repay loans, execute flash loans, check health factors, perform liquidations, claim rewards, manage E-Mode, query pool information, or work with @naviprotocol/lending. Also trigger for: Sui lending, NAVI pools, supply APY, borrow APY, loan-to-value, health factor, flash loan PTB, lending rewards, oracle price feeds, account capabilities, or any lending protocol integration on Sui."
---

# Lending Skill — @naviprotocol/lending

Complete lending and borrowing functionality for Sui blockchain: deposits, withdrawals, borrows, repays, flash loans, liquidations, rewards, E-Mode, and oracle integration.

For detailed type reference, see `references/types.md` in this skill directory.
For code examples, see `references/examples/` in this skill directory.

## Documentation

- Lending SDK: http://sdk.naviprotocol.io/lending

## Installation

```bash
npm install @naviprotocol/lending @mysten/sui@^2
```

## Core Concepts

- All write operations are **PTB functions** — they add steps to a `Transaction` without executing
- Pool identifiers accept: coin type string (`'0x2::sui::SUI'`), asset ID number, or `Pool` object
- Amounts are in **atomic units** — each token has its own decimals (e.g., SUI has 9 decimals so 1 SUI = 10^9, USDC has 6 decimals so 1 USDC = 10^6)
- For cached reads that accept `CacheOption`, use `cacheTime` in milliseconds or `disableCache: true`.

### Caching

Several modules use `withCache` and `withSingleton` decorators for performance. You can control caching per call:

```typescript
const pools = await getPools({ disableCache: true }) // skip cache
const markets = await loadMarketConfigs({ cacheTime: 60000 }) // 1 min cache
```

---

## Pool Operations

### `getPools(options?): Promise<Pool[]>`

Defaults to the main market. For all known markets, pass the registry returned by `loadMarketConfigs({ env })` as the `markets` option.

> Example: `references/examples/getPools.md`

### `getPool(identifier, options?): Promise<Pool>`

Get a specific pool by coin type, asset ID, or Pool object.

> Example: `references/examples/getPool.md`

### `getStats(options?): Promise<PoolStats>`

Get protocol-level statistics (TVL, total borrow, utilization).

### `getFees(options?)`

Get detailed fee breakdown for the protocol.

### `getBorrowFee(options?): Promise<number>`

Get the borrow fee rate. Supports two modes:
- With `address` + `asset` options: calculates specific borrow fee for a user/asset pair
- Without: returns the global borrow fee rate

> Example: `references/examples/getBorrowFee.md`

---

## Deposit / Withdraw / Borrow / Repay

All four operations follow the same pattern: build a PTB, then sign and execute.

### `depositCoinPTB(tx, identifier, coinObject, options?)`

> Example: `references/examples/depositCoinPTB.md`
> Example (deposit SUI from gas coin): `references/examples/depositSuiPTB.md`

### `withdrawCoinPTB(tx, identifier, amount, options?)`

Returns the withdrawn coin object.

> Example: `references/examples/withdrawCoinPTB.md`

### `borrowCoinPTB(tx, identifier, amount, options?)`

Returns the borrowed coin object.

> Example: `references/examples/borrowCoinPTB.md`

### `repayCoinPTB(tx, identifier, coinObject, options?)`

> Example: `references/examples/repayCoinPTB.md`

### Account Capability

Some operations require an `accountCap` for privileged access (e.g., E-Mode positions):

> Example: `references/examples/createAccountCapPTB.md`

`getAccountCapOwnerPTB(tx, accountCap, options?)` returns the owner address of an account cap within a PTB.

---

## Health Factor

The health factor indicates position safety: > 1 is safe, ≤ 1 means liquidation risk.

### `getHealthFactor(address, options?): Promise<number>`

> Example: `references/examples/getHealthFactor.md`

### `getSimulatedHealthFactor(address, identifier, operations, options?): Promise<number>`

Simulate health factor after performing operations — without executing them.

> Example: `references/examples/getSimulatedHealthFactor.md`

### PTB Versions

For composing health factor checks within a transaction:

- `getHealthFactorPTB(tx, address, options?)` — returns health factor as `TransactionResult`
- `getSimulatedHealthFactorPTB(tx, address, identifier, estimatedSupply, estimatedBorrow, isIncrease, options?)` — returns simulated health factor as `TransactionResult`
- `verifyHealthFactorPTB(tx, address, hf, options?)` — adds a health factor verification check to the transaction (reverts if below threshold)

---

## Flash Loans

Flash loans let you borrow and repay within the same transaction — no collateral required.

### `getAllFlashLoanAssets(options?): Promise<FloashloanAsset[]>`

> Example: `references/examples/getAllFlashLoanAssets.md`

### `getFlashLoanAsset(identifier, options?): Promise<FloashloanAsset | null>`

Accepts coin type string, asset ID number, or Pool object.

> Example: `references/examples/getFlashLoanAsset.md`

### `flashloanPTB(tx, identifier, amount, options?): [balance, receipt]`

Initiate a flash loan. Returns a balance object and a receipt that must be used to repay.

### `repayFlashLoanPTB(tx, identifier, receipt, coinObject, options?): [balance]`

Repay the flash loan using the receipt from `flashloanPTB`.

### Complete Flash Loan Example

> Example (basic): `references/examples/flashLoan.md`
> Example (with fee calculation and balance conversion): `references/examples/flashLoanWithFeeCalculation.md`

---

## Liquidation

### `liquidatePTB(tx, payAsset, payCoinObject, collateralAsset, liquidateAddress, options?)`

Liquidate an under-collateralized position. Returns `[collateralBalance, remainDebtBalance]`.

> Example: `references/examples/liquidatePTB.md`

---

## Rewards

### `getUserAvailableLendingRewards(address, options?): Promise<LendingReward[]>`

Defaults to rewards in the main market. For cross-market rewards, pass the desired `markets` explicitly.

> Example: `references/examples/getUserAvailableLendingRewards.md`

### `summaryLendingRewards(rewards): LendingRewardSummary[]`

Aggregate rewards by asset and reward type for display.

> Example: `references/examples/summaryLendingRewards.md`

### `getUserTotalClaimedReward(address, options?): Promise<{ USDValue: number }>`

Get the total USD value of rewards a user has claimed historically.

### `getUserClaimedRewardHistory(address, options?): Promise<{ data: HistoryClaimedReward[], cursor?: string }>`

Get paginated history of claimed rewards.

> Example: `references/examples/getUserClaimedRewardHistory.md`

### `claimLendingRewardsPTB(tx, rewards, options?): Promise<LendingClaimedReward[]>`

Claim rewards in a PTB. Supports custom coin handling via `options.customCoinReceive`:

- `type: 'transfer'` — transfer claimed coins to a specified address
- `type: 'depositNAVI'` — deposit claimed coins back into the lending pool
- `type: 'skip'` — return coin objects for manual handling

> Example: `references/examples/claimLendingRewardsPTB.md`

---

## E-Mode (Efficiency Mode)

E-Mode allows higher LTV/LT for correlated asset pairs (e.g., stablecoins).

### `createEModeCapPTB(tx, emodeId, options?)`

Creates an account cap and enters E-Mode in one call. Returns the account cap.

> Example: `references/examples/createEModeCapPTB.md`
> Example (complete E-Mode deposit flow): `references/examples/emodeDepositFlow.md`

### `enterEModePTB(tx, emodeId, options?)`

Enter E-Mode for an existing account. Pass `accountCap` in options for E-Mode positions.

### `exitEModePTB(tx, options?)`

Exit E-Mode.

### `getUserEModeCaps(address, options?): Promise<EModeCap[]>`

Get the user's E-Mode capabilities.

### `emodeIdentityId(identifier): string`

Get a unique string ID for an E-Mode identity (combines market key and emode ID).

---

## Account & Positions

### `getLendingState(address, options?): Promise<UserLendingInfo[]>`

Without a `markets` filter, both position readers enumerate the environment’s loaded market list.

> Example: `references/examples/getLendingState.md`

### `getLendingPositions(address, options?): Promise<LendingPosition[]>`

Get all positions including supply, borrow, and E-Mode positions. Returns structured position objects with type, amount, pool, and USD value.

### `UserPositions` Class

Client-side position management for simulating operations in human token units and calculating overview metrics.

> Example: `references/examples/UserPositions.md`

**Methods:** `deposit(pool, amount)`, `withdraw(pool, amount)`, `borrow(pool, amount)`, `repay(pool, amount)`, `filterPositionsByPool(pool)`
**Properties:** `positions`, `overview`

### `getCoins(address, options?): Promise<CoinStruct[]>`

Fetch coin objects for a user. Options include `coinType` filter.

### `mergeCoinsPTB(tx, coins, options?)`

Merge multiple coin objects into one, optionally split to desired balance.

> Example: `references/examples/mergeCoinsPTB.md`
> Example (merge SUI with gas coin): `references/examples/mergeSuiCoinsWithGas.md`

For address-held funds, read `getAddressBalance(client, { owner, coinType })` and pass its `addressBalance` with `coinType` and the desired `balance` to `mergeCoinsPTB`. `getCoins` lists coin objects.

### `getTransactions(address, options?): Promise<{ data: Transaction[], cursor?: string }>`

Get transaction history with cursor-based pagination.

> Example: `references/examples/getTransactionsPaginated.md`

---

## Oracle

### `getPriceFeeds(options?): Promise<OraclePriceFeed[]>`

Get all available oracle price feed configurations.

### `filterPriceFeeds(feeds, filters): OraclePriceFeed[]`

Filter price feeds by relevance — accepts `lendingState`, `pools`, or `lendingPositions` as filter criteria.

> Example: `references/examples/filterPriceFeeds.md`

### `getPythStalePriceFeedId(priceIds): Promise<string[]>`

Identify stale Pyth Network price feeds (> 30 seconds old) that need updating.

### `getPythStalePriceFeedIdV2(pythInfos, options?): Promise<string[]>`

V2 version — checks on-chain price info objects directly. Supports custom expiration per feed.

### `updatePythPriceFeeds(tx, priceFeedIds, options?)`

Fetch latest price data from Pyth Network and add update operations to the transaction.

### `updateOraclePricesPTB(tx, priceFeeds, options?): Promise<Transaction>`

Update oracle prices in a PTB. Set `options.updatePythPriceFeeds: true` to auto-update stale Pyth feeds first.

### `updateOraclePriceBeforeUserOperationPTB(tx, address, pools, options?): Promise<Transaction>`

Convenience function that automatically fetches relevant price feeds for the user's positions and the specified pools, then updates them. Best used before borrow/withdraw operations.

> Example: `references/examples/updateOraclePriceBeforeUserOperationPTB.md`

---

## Markets

Use `loadMarketConfigs({ env })` for environment-scoped discovery. On API failure it returns the local registry or built-in fallback. `getMarketConfigs({ env })` reads the current in-memory list synchronously. An application that owns the registry can use `registerMarketConfigs`.

Pass the same market key to scoped pool/transaction calls. The same coin type can appear in several markets. `getPool` accepts a full coin type, market-local asset ID, pool UID or resolved pool. Display symbols such as `"SUI"` are unsuitable as lookup keys.


### `getMarket(market, options?): Promise<Market>`

Get a `Market` instance with its pools and E-Mode configurations.

> Example: `references/examples/getMarket.md`

### `getMarkets(markets, options?): Promise<Market[]>`

Get multiple markets at once.

### `Market` Class

**Properties:** `config`, `pools`, `emodes`, `emodePools`, `emodeBorrowablePools`, `emodeSupplyablePools`, `overview`
**Methods:** `getEMode(emodeId)`, `getEModeRelatePools(pool, options?)`, `getEModePools(emodeId)`

### `getMarketConfig(marketIdentity, { env }?): MarketConfig`

Resolve a market identity to its ID, key and name. Pass that market to `getConfig` for contract addresses.

---

## Configuration

Inject a v2 Core client via `{ client }` where supported. `createNaviSuiClientBundle` accepts gRPC settings and optional GraphQL and explicit legacy JSON-RPC settings. Configure NAVI service routing globally through `configureNaviSdk({ services })` or pass service overrides to calls that accept them.


### `getConfig(options?): Promise<LendingConfig>`

Get protocol configuration including contract addresses, oracle settings, flash loan config, and E-Mode registry.

### Constants

- `DEFAULT_CACHE_TIME` — Default cache duration (5 minutes in ms)
- `DEFAULT_MARKET_IDENTITY` — Default market identity (`"main"`)
- `MARKETS` — Built-in fallback market configurations

---

## Utilities

### `normalizeCoinType(coinType): string`

Normalize a coin type string for consistent comparison.

### `withCache(fn)` / `withSingleton(fn)`

Decorators for caching and singleton behavior. `withCache` adds `disableCache` and `cacheTime` options. `withSingleton` deduplicates concurrent calls with the same arguments.

### `parseTxValue(value, formatter)`

Convert a value to a `TransactionResult` for use in PTB arguments.

### `parsePoolUID(uid): { marketKey, poolId } | null`

Parse a pool unique ID string into its market key and pool ID components.

---

## Oracle refresh during PTB composition

For operations that check collateral value, refresh feeds for the affected borrower or AccountCap owner and relevant pools. Pass `{ throws: true }` to `updateOraclePriceBeforeUserOperationPTB` when the build must fail on refresh errors. For composite assets, `filterPriceFeeds` can return both the asset and ratio feeds under the same asset oracle ID. Preserve both for updates. `isRatioPriceFeed(feed)` identifies the ratio entry.

## Best Practices

1. **Always check health factor** before borrow or withdraw to prevent liquidation
2. **Simulate first** — use `getSimulatedHealthFactor` before executing risky operations
3. **Flash loan fee** — always account for the flash loan fee when preparing repayment
4. **Coin merging** — use `mergeCoinsPTB` to consolidate fragmented coins before operations
5. **Cache awareness** — disable cache when you need real-time data for critical operations
6. **E-Mode benefits** — use E-Mode for correlated assets to get higher LTV ratios
7. **Gas coin handling** — when depositing SUI, the SDK handles gas coin separation automatically
8. **Multi-operation transactions** — combine multiple PTB operations into a single transaction for atomicity and gas savings
9. **Validate amounts** are in the correct unit (atomic units vs human-readable)
10. **Simulate the complete PTB** with `client.core.simulateTransaction` before executing (see `references/examples/dryRunTransaction.md`)
11. **Check pool capacity** — verify pool supply/borrow ceilings before operations
## Common Error Scenarios

| Error | Cause | Solution |
|-------|-------|----------|
| Health factor too low | Borrow exceeds safe threshold | Reduce borrow amount or add collateral |
| Insufficient balance | Not enough coins for operation | Check balance with `getCoins`, merge if needed |
| Pool capacity exceeded | Pool supply/borrow ceiling reached | Check pool capacity fields |
| Flash loan repay failed | Repayment amount < borrowed + fee | Include flash loan fee in repayment |
| Stale oracle price | Price feed hasn't been updated | Use `updateOraclePriceBeforeUserOperationPTB` |
| Pool deprecated | Pool has been deprecated | Check `pool.isDeprecated` / `pool.deprecatedAt` |
