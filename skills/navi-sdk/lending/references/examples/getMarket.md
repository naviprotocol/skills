# getMarket

```typescript
import { getMarket } from '@naviprotocol/lending'

const market = await getMarket('main')
const overview = market.overview // { marketTotalSupplyValue, marketTotalBorrowValue }
const pools = market.pools
const emodes = market.emodes
```
