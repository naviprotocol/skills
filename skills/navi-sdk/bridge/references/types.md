# Bridge Types Reference

## Wallet Connection Types

Each chain family requires a specific wallet connection interface:

```typescript
type WalletConnection = {
  sui?: {
    provider: SuiClient
    signTransaction: (data: { transaction: Transaction }) => Promise<{
      bytes: string
      signature: string
    }>
  }
  evm?: {
    signer: Signer               // ethers Signer
    overrides: Overrides | null   // ethers transaction overrides
    permit: Erc20Permit | null    // @mayanfinance/swap-sdk Erc20Permit
    waitForTransaction: (data: { hash: string; confirmations: number }) => Promise<void>
  }
  solana?: {
    signTransaction: SolanaTransactionSigner  // @mayanfinance/swap-sdk
    connection: Connection                     // @solana/web3.js Connection
    extraRpcs?: string[]
    sendOptions?: SendOptions
    jitoOptions?: JitoBundleOptions
  }
}
```

**Important:** The Sui wallet requires `signTransaction` (not `signAndExecuteTransaction`) — the SDK handles execution internally. The EVM wallet uses ethers `Signer` (not viem).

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
