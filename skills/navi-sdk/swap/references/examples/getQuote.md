# getQuote

```typescript
import { Dex, getQuote } from '@naviprotocol/astros-aggregator-sdk'

const quote = await getQuote(
  '0x2::sui::SUI',                    // fromCoinAddress
  USDC_TYPE,           // toCoinAddress
  1000000000,                          // amount (1 SUI = 10^9)
  'your-api-key',                      // optional
  {
    dexList: [Dex.CETUS, Dex.DEEPBOOK], // restrict to specific DEXes
    depth: 3,                            // max routing depth
    byAmountIn: true,                    // true = amount is input, false = output
  }
)
```
