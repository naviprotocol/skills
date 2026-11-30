# Build an unsigned Multiply open

```typescript
import { Transaction } from '@mysten/sui/transactions'
import { createMultiplyClient, strategies } from '@naviprotocol/multiply'

export async function buildOpen(owner: string) {
  const multiply = createMultiplyClient()
  const strategy = strategies.vsuiSui
  const amount = '1000000000' // one SUI, the strategy's default principal
  const quote = await multiply.quote(owner, strategy,
    { type: 'open', amount, targetLeverage: '1.5' },
    { minHealthFactor: '2', maxSlippageBps: 50 })
  const tx = new Transaction()
  tx.setSender(owner)
  const [input] = tx.splitCoins(tx.gas, [amount])
  const result = await multiply.buildPTB(tx, quote, {
    coins: [{ coinType: strategy.principalCoinType, coin: input }]
  })
  if (result.createdAccountCap) tx.transferObjects([result.createdAccountCap], owner)
  if (result.coins.length) tx.transferObjects(result.coins.map(c => c.coin), owner)
  return tx
}
```
