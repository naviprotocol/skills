# Flash Loan with Fee Calculation

Shows the complete flash loan flow including balance-to-coin conversion and fee calculation.

```typescript
import { flashloanPTB, repayFlashLoanPTB, getFlashLoanAsset, updateOraclePriceBeforeUserOperationPTB, getPool } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'

const coinType = '0x2::sui::SUI'
const tx = new Transaction()
const pool = await getPool(coinType)

// Update oracle prices (required)
await updateOraclePriceBeforeUserOperationPTB(tx, userAddress, [pool])

// Get flash loan fee info
const feeInfo = await getFlashLoanAsset(coinType)

// 1. Borrow via flash loan — returns a Balance object
const [loanBalance, receipt] = await flashloanPTB(tx, coinType, 1e9)

// 2. Convert Balance to Coin for use
const [loanCoin] = tx.moveCall({
  target: '0x2::coin::from_balance',
  arguments: [loanBalance],
  typeArguments: [coinType]
})

// 3. Use the borrowed funds (merge into gas for this example)
tx.mergeCoins(tx.gas, [loanCoin])

// 4. Calculate repayment including fee
const repayAmount = Math.floor(1e9 + 1e9 * feeInfo!.flashloanFee)
const [repayCoin] = tx.splitCoins(tx.gas, [repayAmount])

// 5. Convert Coin back to Balance for repayment
const [repayBalance] = tx.moveCall({
  target: '0x2::coin::into_balance',
  arguments: [repayCoin],
  typeArguments: [coinType]
})

// 6. Repay flash loan — returns remaining balance
const [remainingBalance] = await repayFlashLoanPTB(tx, coinType, receipt, repayBalance)

// 7. Convert remaining balance to coin and transfer
const [remainingCoin] = tx.moveCall({
  target: '0x2::coin::from_balance',
  arguments: [remainingBalance],
  typeArguments: [coinType]
})
tx.transferObjects([remainingCoin], userAddress)

const result = await client.signAndExecuteTransaction({ transaction: tx, signer: keypair })
```
