# liquidatePTB

```typescript
import { liquidatePTB, getPool, updateOraclePriceBeforeUserOperationPTB } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'

const tx = new Transaction()
const payPool = await getPool(USDC_TYPE)
const collateralPool = await getPool('0x2::sui::SUI')

// Update oracle prices before liquidation (required)
await updateOraclePriceBeforeUserOperationPTB(tx, borrowerAddress, [payPool, collateralPool], { throws: true })

const [collateral, remainDebt] = await liquidatePTB(
  tx,
  USDC_TYPE,              // payAsset — debt to repay
  payCoinObject,       // coin object with repayment amount
  '0x2::sui::SUI',               // collateralAsset — to receive
  borrowerAddress      // address to liquidate
)

const payout = tx.moveCall({
  target: '0x2::coin::from_balance', typeArguments: [collateralPool.suiCoinType], arguments: [collateral]
})
const change = tx.moveCall({
  target: '0x2::coin::from_balance', typeArguments: [payPool.suiCoinType], arguments: [remainDebt]
})
tx.transferObjects([payout, change], liquidatorAddress)
```
