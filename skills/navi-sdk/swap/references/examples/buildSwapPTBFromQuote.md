# buildSwapPTBFromQuote

```typescript
const quote = await getQuote(fromCoin, toCoin, amount, apiKey, swapOptions)

// Inspect quote...
if (quote.high_price_impact) {
  console.warn('High price impact detected!')
}

const coinIn = await getCoinPTB(address, fromCoin, amount, tx, client)
const coinOut = await buildSwapPTBFromQuote(
  address, tx, 0, coinIn, quote, undefined, false, apiKey,
  { slippage: 0.01 }
)
```
