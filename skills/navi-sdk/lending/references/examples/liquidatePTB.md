# liquidatePTB

```typescript
import { liquidatePTB, getPool, updateOraclePriceBeforeUserOperationPTB } from '@naviprotocol/lending'
import { Transaction } from '@mysten/sui/transactions'

const tx = new Transaction()
const payPool = await getPool('USDC')
const collateralPool = await getPool('SUI')

// Update oracle prices before liquidation (required)
await updateOraclePriceBeforeUserOperationPTB(tx, liquidatorAddress, [payPool, collateralPool])

const [collateral, remainDebt] = await liquidatePTB(
  tx,
  'USDC',              // payAsset — debt to repay
  payCoinObject,       // coin object with repayment amount
  'SUI',               // collateralAsset — to receive
  borrowerAddress      // address to liquidate
)

tx.transferObjects([collateral], liquidatorAddress)
```
