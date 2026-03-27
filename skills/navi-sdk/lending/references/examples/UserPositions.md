# UserPositions

```typescript
import { UserPositions, getLendingPositions } from '@naviprotocol/lending'

const positions = await getLendingPositions(userAddress)
const userPositions = new UserPositions(positions)

// Simulate operations
const afterDeposit = userPositions.deposit(pool, 1000)
const afterBorrow = afterDeposit.borrow(pool, 500)

// Get overview
console.log(afterBorrow.overview)
// { hf, netVaule, totalSupplyValue, totalBorrowValue, ... }

// Filter by pool
const poolPositions = userPositions.filterPositionsByPool(pool)
```
