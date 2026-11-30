# Swap with Fee Collection

```typescript
const coinOut = await swapPTB(address, tx, fromCoin, toCoin, coinIn, amount, 0, apiKey, {
  slippage: 0.01,
  feeOption: {
    fee: 0.003,                    // 0.3% of the input amount
    receiverAddress: '0xFeeCollector...'
  }
})
```
