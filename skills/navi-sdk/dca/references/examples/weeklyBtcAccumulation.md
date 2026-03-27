# Weekly BTC Accumulation with Price Limits

```typescript
const tx = await createDcaOrder(client, address, {
  fromCoinType: USDC_TYPE,
  toCoinType: WBTC_TYPE,
  depositedAmount: '100000000',          // 100 USDC (6 decimals)
  frequency: { value: 1, unit: TimeUnit.WEEK },
  totalExecutions: 52,                    // 1 year
  priceRange: {
    minBuyPrice: null,                    // no lower limit
    maxBuyPrice: 70000000000              // max price per BTC
  }
})
```
