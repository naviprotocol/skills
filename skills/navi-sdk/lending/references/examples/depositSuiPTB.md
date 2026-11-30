# depositSuiPTB — Deposit SUI Using Gas Coin

When depositing SUI, use `tx.splitCoins(tx.gas, ...)` to split from the gas coin directly, avoiding separate coin fetching.

```typescript
import { depositCoinPTB } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'

const tx = new Transaction()

// Split SUI from gas coin — no need for getCoins/mergeCoinsPTB
const [toDeposit] = tx.splitCoins(tx.gas, [1e9 * 0.2]) // 0.2 SUI

await depositCoinPTB(tx, '0x2::sui::SUI', toDeposit)

const result = await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
```
