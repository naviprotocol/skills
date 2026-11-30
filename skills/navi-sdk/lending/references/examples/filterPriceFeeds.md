# filterPriceFeeds — Filter Oracle Feeds by Context

Filter price feeds to only update what's relevant, reducing transaction size and gas cost.

```typescript
import { getPriceFeeds, filterPriceFeeds, getLendingState, getPools, updateOraclePricesPTB } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'

const allFeeds = await getPriceFeeds()

// Filter by user's lending positions — only update feeds for assets the user holds
const lendingState = await getLendingState(userAddress)
const userFeeds = filterPriceFeeds(allFeeds, { lendingState })

// OR filter by specific pools
const pools = await getPools()
const targetPools = pools.slice(0, 3) // first 3 pools
const poolFeeds = filterPriceFeeds(allFeeds, { pools: targetPools })

// Use filtered feeds for oracle update
const tx = new Transaction()
await updateOraclePricesPTB(tx, userFeeds, { updatePythPriceFeeds: true })
// ... add your operations
```
