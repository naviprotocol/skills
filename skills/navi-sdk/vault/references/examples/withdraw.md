# Build an unsigned withdrawal

```typescript
import { Transaction } from '@mysten/sui/transactions'
import { getVault, withdrawPTB, type WithdrawTarget } from '@naviprotocol/vault'

export async function buildWithdrawal(owner: string, id: string, target: WithdrawTarget) {
  const vault = await getVault(id)
  const tx = new Transaction()
  tx.setSender(owner)
  await withdrawPTB(tx, vault, owner, target)
  // NAVI transfers the coin to owner. Volo creates requests that settle later.
  return tx
}
```
