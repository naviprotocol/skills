# Flash loan lifecycle

```typescript
import { flashloanPTB, repayFlashLoanPTB } from '@naviprotocol/lending'

// In the same PTB, the application must return a Balance<T> covering principal and fees.
const [balance, receipt] = await flashloanPTB(tx, coinType, amount)
const repayBalance = await useFundsAndReturnRepayment(tx, coinType, balance)
const [change] = await repayFlashLoanPTB(tx, coinType, receipt, repayBalance)
const changeCoin = tx.moveCall({
  target: '0x2::coin::from_balance', typeArguments: [coinType], arguments: [change]
})
tx.transferObjects([changeCoin], userAddress)
```
