# Swap Types Reference — @naviprotocol/astros-aggregator-sdk

## Dex Enum

```typescript
enum Dex {
  CETUS = 'cetus',
  TURBOS = 'turbos',
  KRIYA_V2 = 'kriyaV2',
  KRIYA_V3 = 'kriyaV3',
  AFTERMATH = 'aftermath',
  DEEPBOOK = 'deepbook',
  BLUEFIN = 'bluefin',
  VSUI = 'vSui',
  HASUI = 'haSui',
  MAGMA = 'magma',
  MOMENTUM = 'momentum',
  FLOWX = 'flowx',
  MAGMA_ALMM = 'magmaAlmm',
  CETUS_DLMM = 'cetusDlmm',
  ALPHAFI = 'alphafi',
  HAWAL = 'haWal',
  AFSUI = 'afSui',
  FLOWX_AMM = 'flowxAmm'
}
```

## Quote

```typescript
interface Quote {
  routes: SwapRoute[]
  amount_in: string
  amount_out: string
  from: string                  // source coin address
  target: string                // target coin address
  dexList: Dex[]
  from_token?: TokenInfo
  to_token?: TokenInfo
  is_accurate?: boolean          // passed dry run validation
  trace_id?: string             // trace ID if dry run fails
  high_price_impact: boolean    // risk indicator
}

interface TokenInfo {
  address: string
  decimals: number
  price: number
}
```

## SwapOptions

```typescript
interface SwapOptions {
  baseUrl?: string              // custom aggregator API endpoint
  dexList?: Dex[]               // restrict to specific DEXes
  byAmountIn?: boolean          // true = input amount, false = output amount
  depth?: number                // max routing depth (default: 3)
  slippage?: number             // 0-1 ratio (e.g., 0.01 = 1%)
  feeOption?: FeeOption         // regular fee config
  serviceFee?: FeeOption        // service fee config
  services?: { naviOpenApi?: { baseUrl?: string; headers?: Record<string, string> } }
  ifPrint?: boolean             // debug output
}
```

## FeeOption

```typescript
interface FeeOption {
  fee: number                   // fraction of input deducted by the builder (0.003 = 30 bps)
  receiverAddress: string       // address to receive fee
}
```

## CacheOption

```typescript
interface CacheOption {
  disableCache?: boolean
  cacheTime?: number            // cache expiration in ms
}
```
