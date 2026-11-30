# Bridge Types Reference

## Wallet Connection Types

Import `WalletConnection` and the source-specific `SuiWalletConnection`, `EVMWalletConnection` or `SolanaWalletConnection` from the bridge package.

| Source | Wallet adapter fields |
| --- | --- |
| Sui | `provider` with v2 Core methods and a supported network, plus `signTransaction({ transaction })` returning `{ bytes, signature }`. Optional `gasBudget` and `preswapRouting` (`'default'` or `'mayan'`). `buildClient` is an explicit adapter for third-party builders. Execution and waiting use the provider. |
| EVM | `signer` and `waitForTransaction({ hash, confirmations })`, optional `overrides` and `permit`. |
| Solana | `signTransaction` and `connection`, optional `extraRpcs`, `sendOptions` and `jitoOptions`. |

## Core Types

```typescript
interface Chain {
  id: number
  name: string
  iconUrl: string
  nativeCurrency: Token
  rpcUrl: { default: string }
  blockExplorers: { default: { url: string, name: string } }
}

interface Token {
  address: string
  chainId: number
  decimals: number
  logoURI: string
  name: string
  symbol: string
  chainName: string
  isSuggest: boolean
  isVerify: boolean
  category: string[]
}

interface BridgeSwapQuote {
  provider: string
  amount_in: string
  amount_out: string
  slippage_bps: number
  min_amount_out: string
  from_token: Token
  to_token: Token
  total_fee: string
  spend_duration: number
  info_for_bridge: any        // provider-specific data
  path: Array<{ token: Token, amount?: string }>
}

interface BridgeSwapOptions {
  slippageBps?: number        // slippage in basis points (1/10000)
  referrerBps?: number        // referrer fee in basis points
}

type BridgeSwapStatus = 'processing' | 'completed' | 'fail'

interface BridgeSwapTransaction {
  id: string
  status: BridgeSwapStatus
  lastUpdateAt: string
  sourceChainId: number
  destChainId: number
  walletSourceAddress: string
  walletDestAddress: string
  totalFeeAmount: string
  sourceToken: { address: string, symbol: string, decimals: number }
  destToken: { address: string, symbol: string, decimals: number }
  hasSwap: boolean
  bridgeProvider: string
  bridgeStatus: BridgeSwapStatus
  bridgeFromToken: { address: string, symbol: string, decimals: number }
  bridgeToToken: { address: string, symbol: string, decimals: number }
  bridgeFromAmount: string
  bridgeToAmount: string
  bridgeStartAt: string
  bridgeEndAt?: string
  bridgeFeeAmount: string
  bridgeSourceTxHash: string
  bridgeDestTxHash?: string
  bridgeRefundTxHash?: string
  explorerLink?: string
  mayan?: any
}

type BridgeRoutes = { routes: BridgeSwapQuote[] }
```
