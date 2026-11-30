# Lending Types Reference

## Option Types

```typescript
type EnvOption = { env: 'dev' | 'prod' | 'test' }
type SuiClientOption = { client: NaviSuiClient }
type CacheOption = { disableCache?: boolean; cacheTime?: number }
type AccountCapOption = { accountCap: string | TransactionResult }
type MarketOption = { market?: MarketIdentity }
type MarketsOption = { markets?: MarketIdentity[] }
type BorrowFeeOption = { asset: AssetIdentifier; address: string }
type AccountCap = string
type AssetIdentifier = string | Pool | number
type MarketIdentity = number | string | MarketConfig
```

## MarketConfig

```typescript
type MarketConfig = {
  id: number
  key: string
  name: string
}
```

## Pool

```typescript
type PoolOracle = import('@naviprotocol/lending').Pool['oracle']

// Selected fields for integration. Import Pool for the full contract.
type Pool = {
  uniqueId: string
  id: number
  coinType: string
  suiCoinType: string
  market: string

  // Rates & Indexes
  currentSupplyRate: string
  currentBorrowRate: string
  currentSupplyIndex: string
  currentBorrowIndex: string

  // Capacity
  borrowCapCeiling: string
  supplyCapCeiling: string
  leftBorrowAmount: string
  leftSupply: string
  validBorrowAmount: string
  availableBorrow: string
  balance: string

  // Balances
  totalSupplyAmount: string
  totalSupply: string
  totalBorrow: string
  borrowedAmount: string
  treasuryBalance: string
  minimumAmount: string

  // Computed display values
  poolSupplyAmount: string
  poolSupplyValue: string
  poolSupplyCapAmount: string
  poolSupplyCapValue: string
  poolBorrowAmount: string
  poolBorrowValue: string
  poolBorrowCapAmount: string
  poolBorrowCapValue: string

  // Configuration
  ltv: string
  ltvValue: number
  isIsolated: boolean
  isDeprecated: boolean
  deprecatedAt?: number
  status: 'active' | 'deprecating' | 'deprecated'
  tags: string[]

  // Token info
  token: PositionToken
  oracle: PoolOracle  // includes optional freshness evidence
  oracleId: number

  // Rate factors
  borrowRateFactors: {
    fields: {
      baseRate: string; multiplier: string; jumpRateMultiplier: string
      optimalUtilization: string; reserveFactor: string
    }
  }
  liquidationFactor: { bonus: string; ratio: string; threshold: string }

  // Incentives
  supplyIncentiveApyInfo: IncentiveApyInfo
  borrowIncentiveApyInfo: IncentiveApyInfo

  // Contract references
  contract: { reserveId: string; pool: string }

  // E-Mode
  emodes: EMode[]

  // Bridge flags
  isSuiBridge: boolean
  isLayerZero: boolean
  isWormhole: boolean
}

type IncentiveApyInfo = {
  vaultApr: string
  boostedApr: string
  rewardCoin: string[]
  apy: string
  voloApy: string
  stakingYieldApy: string
  treasuryApy: string
  underlyingApy: string
}

type PositionToken = {
  coinType: string
  decimals: number
  logoUri: string
  symbol: string
  price: number
}
```

## EModePool

```typescript
type EModePool = Pool & {
  emode: { emodeId: number } & EModeAsset
  isEMode: boolean
}
```

## PoolOperator

```typescript
enum PoolOperator {
  Supply = 1,
  Withdraw = 2,
  Borrow = 3,
  Repay = 4
}
```

## PoolStats

```typescript
type PoolStats = {
  tvl: number
  totalBorrowUsd: number
  averageUtilization: number
  maxApy: number
  userAmount: number
  interactionUserAmount: number
  borrowFee: number
  borrowFeeAddress: string
}
```

## UserLendingInfo

```typescript
type UserLendingInfo = {
  assetId: number
  supplyBalance: string
  borrowBalance: string
  pool: Pool
  market: string
  emodeId?: number
}
```

## LendingPosition

```typescript
type LendingPositionType =
  | 'navi-lending-supply'
  | 'navi-lending-borrow'
  | 'navi-lending-emode-supply'
  | 'navi-lending-emode-borrow'

type LendingPosition = {
  id: string
  wallet: string
  protocol: 'navi'
  market: string
  type: LendingPositionType
  'navi-lending-supply'?: { amount: string; valueUSD: string; token: PositionToken; pool: Pool }
  'navi-lending-borrow'?: { amount: string; valueUSD: string; token: PositionToken; pool: Pool }
  'navi-lending-emode-supply'?: { amount: string; valueUSD: string; token: PositionToken; pool: EModePool; emodeCap: EModeCap }
  'navi-lending-emode-borrow'?: { amount: string; valueUSD: string; token: PositionToken; pool: EModePool; emodeCap: EModeCap }
}
```

## E-Mode Types

```typescript
type EModeIdentity = { emodeId: number; marketId: number }

type EModeAsset = {
  assetId: number
  ltv: number
  lt: number
  bonus: number
  isCollateral: boolean
  isDebt: boolean
}

type EMode = EModeIdentity & {
  isActive: boolean
  uniqueId: string
  assets: EModeAsset[]
}

type EModeCap = {
  emodeId: number
  marketId: number
  accountCap: string
}
```

## Reward Types

```typescript
type LendingReward = {
  userClaimableReward: number
  userClaimedReward?: string
  option: number
  ruleIds: string[]
  assetCoinType: string
  rewardCoinType: string
  assetId: number
  market: string
  owner: string
  address: string
  emodeId?: number
}

type LendingRewardSummary = {
  assetId: number
  rewardType: number
  market: string
  rewards: { coinType: string; available: string }[]
}

type HistoryClaimedReward = {
  amount: string
  coinType: string
  pool: string
  sender: string
  timestamp: string
  tokenPrice: number
}

type LendingClaimedReward = {
  coin: TransactionResult
  identifier: Pool
  owner: string
  isEMode: boolean
}
```

## Flash Loan Types

```typescript
type FloashloanAsset = {
  max: string
  min: string
  assetId: number
  poolId: string
  supplierFee: number
  flashloanFee: number
  coinType: string
}
```

## Oracle Types

```typescript
type OraclePriceFeed = {
  oracleId: number
  feedId: string
  ratioOracleId?: number
  pythPriceFeedId: string
  pythPriceInfoObject: string
  coinType: string
  priceDecimal: number
  supraPairId: number
}

type PythPriceInfo = {
  priceFeedId: string
  priceInfoObject: string
  price: string
  conf: string
  publishTime: number
  expiration?: number
}
```

## Config Types

```typescript
type LendingConfig = {
  package: string
  storage: string
  incentiveV2: string
  incentiveV3: string
  priceOracle: string
  uiGetter: string
  reserveParentId: string
  flashloanConfig: string
  flashloanSupportedAssets: string
  version: number
  limter?: string
  oracle: {
    packageId: string
    priceOracle: string
    updateFunction?: string
    hermesEndpoint?: string
    oracleAdminCap: string
    oracleConfig: string
    pythStateId: string
    wormholeStateId: string
    supraOracleHolder: string
    switchboardAggregator: string
    sender: string
    gasObject: string
    feeds: OraclePriceFeed[]
  }
  emode: {
    contract: {
      registryPackage: string
      registryObject: string
    }
  }
}
```

## Fee Types

```typescript
type FeeDetail = {
  coinId: string
  coinSymbol: string
  coinType: string
  feeObjectId: string
  currentAmount: number
  price: number
  currentValue: number
}
```

## CoinObject

```typescript
type CoinObject =
  | TransactionResult
  | { $kind: 'GasCoin'; GasCoin: true }
  | { $kind: 'Input'; Input: number; type?: 'object' }
  | string
```
