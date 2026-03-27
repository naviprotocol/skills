# Swap with Fee Collection

```typescript
const coinOut = await swapPTB(address, tx, fromCoin, toCoin, coinIn, amount, 0, apiKey, {
  slippage: 0.01,
  feeOption: {
    fee: 30,                    // 0.3% (in basis points / 10000)
    receiverAddress: '0xFeeCollector...'
  }
})
```
