# claimLendingRewardsPTB

```typescript
import { getUserAvailableLendingRewards, claimLendingRewardsPTB } from '@naviprotocol/lending'

const rewards = await getUserAvailableLendingRewards(userAddress)
const tx = new Transaction()
await claimLendingRewardsPTB(tx, rewards)
await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
```
