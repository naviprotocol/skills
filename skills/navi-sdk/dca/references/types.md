# DCA Types Reference — @naviprotocol/astros-dca-sdk

## TimeUnit

```typescript
enum TimeUnit {
  MINUTE = "minute",
  HOUR = "hour",
  DAY = "day",
  WEEK = "week",
  MONTH = "month"
}
```

## Duration

```typescript
interface Duration {
  value: number
  unit: TimeUnit
}
```

## DcaOrderParams

```typescript
interface DcaOrderParams {
  fromCoinType: string
  toCoinType: string
  depositedAmount: string | number | bigint   // ATOMIC UNITS
  frequency: Duration
  totalExecutions: number
  startTime?: number                           // ms timestamp
  priceRange?: PriceRange
}
```

## PriceRange

```typescript
interface PriceRange {
  minBuyPrice: number | null    // cheapest rate (get more toCoin)
  maxBuyPrice: number | null    // most expensive rate (get less toCoin)
}
```

## DcaOrderSummary

```typescript
type DcaOrderSummaryDuration = { value: number; unit: 'minute' | 'hour' | 'day' | 'week' | 'month' }

// Selected fields. Import DcaOrderSummary from the SDK for the full API response.
interface DcaOrderSummary {
  id: string
  status: string
  orderNum: number
  user?: string
  receiptId: string | null
  fromCoinType: string
  fromCoinSymbol: string
  toCoinType: string
  toCoinSymbol: string
  depositedAmount: string
  originalAmountPerCycle: string
  gap: DcaOrderSummaryDuration
  cliff: DcaOrderSummaryDuration
  progress: {
    succeededInput: string
    depositedInput: string
    percentage: number          // 0.0 to 1.0
  }
  fills: DcaOrderExecution[]
  createdAt: string | Date
  updatedAt: string | Date
}
```

## DcaOrderDetails (extends DcaOrderSummary)

```typescript
interface DcaOrderDetails extends DcaOrderSummary {
  currentCycle: number
  totalSucceeded: number
  lastExecutionStatus: string | null
}
```

## DcaOrderExecution

```typescript
interface DcaOrderExecution {
  cycleNumber: number
  createdAt: string | Date
  status: string
  amountIn: string
  amountOut: string
  protocolFeeCharged: string
  priceOutPerIn: number | null
  priceInPerOut: number | null
  txDigest: string | null
}
```

## DcaOrderStatus

```typescript
enum DcaOrderStatus {
  ACTIVE = "active",
  COMPLETED = "completed",
  CANCELED = "canceled"
}
```

## DcaOptions

```typescript
type DcaOptions = {
  dcaContract?: string
  dcaGlobalConfig?: string
  dcaRegistry?: string
}
```

## DcaConfig

```typescript
type DcaConfig = {
  dcaContract: string
  dcaGlobalConfig: string
  dcaRegistry: string
}
```

## CancelDcaOrderParams

```typescript
type CancelDcaOrderParams = {
  fromCoinType: string
  toCoinType: string
}
```

## DcaOrderParamsRaw

```typescript
type DcaOrderParamsRaw = {
  fromCoinType: string
  toCoinType: string
  depositedAmount: string
  orderNum: number
  gapFrequency: number
  gapUnit: number
  cliffFrequency: number
  cliffUnit: number
  minAmountOut: string
  maxAmountOut: string
}
```

## CoinDecimals

```typescript
type CoinDecimals = {
  fromDecimals: number
  toDecimals: number
}
```

## DcaOrderStatusFilter

```typescript
type DcaOrderStatusFilter = 'active' | 'completed' | 'canceled'
```

## UserOrdersResponse

```typescript
type UserOrdersResponse = {
  data: DcaOrderSummary[]
  pagination: {
    page: number
    pageSize: number
    total: number
    totalPages: number
  }
}
```

## Constants

```typescript
const UNIT_MINUTE = 1
const UNIT_HOUR = 2
const UNIT_DAY = 3
```
