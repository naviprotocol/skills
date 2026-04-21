# CLI Command Reference

This document describes the current `defi` command set, option semantics, and common workflows.

## Global Conventions

- Most list/query commands support:
  - `--json`: Output result as JSON envelope.
  - `--chain <chainId>`: Override chain ID (for example: `sui:mainnet`).
  - `--protocol <protocolId>`: Filter by protocol ID.
  - `--wallet <idOrAddress...>`: Wallet name/address/id, repeatable or comma-separated.
  - `--group <groupName...>`: Wallet group name, repeatable or comma-separated.
  - `--page <n>` / `--page-size <n>`: Pagination controls.
  - `--sort-by <field>` / `--sort-order <order>`: Sorting controls.
  - `--overview`: Summary mode instead of row list.
- If `--wallet` is omitted, commands fallback to `config.activeWallet` when available.
- Transaction-style commands support:
  - `--confirm`: Submit transaction after prepare succeeds.
  - `--session-ttl <ms>`: Session TTL in milliseconds.
  - `--verbose`: Print detailed logs to stderr.

## Top-Level Commands

```text
defi config
defi wallets
defi lending
defi vault
defi lp
defi lst
defi token
defi balance
defi swap
defi rewards
```

Advanced internal commands are also available:

```text
defi position
defi tx
```

## Command Details

### `config`

Manage runtime configuration.

```bash
defi config list
defi config get activeChainId
defi config get logLevel
defi config set activeWallet 0xabc
defi config set logLevel warn
defi config reset tokenPriceUpdateIntervalMs
```

Subcommands:

- `set <key> <value>`
- `get <key>`
- `list`
- `reset <key>`

Important keys:

- `logLevel`: one of `debug|info|warn|error`, default `error` (only exception logs by default).

### `wallets`

Manage tracked wallets and wallet groups.

```bash
defi wallets add --address 0xabc --name main
defi wallets switch main
defi wallets list --group core
defi wallets remove main 0xabc
defi wallets group create core
defi wallets group core add main
defi wallets group core remove main
defi wallets group list
```

Subcommands:

- `add`: Add wallet to local tracking.
- `switch <walletRef>`: Set `config.activeWallet` by wallet name or address.
- `list`: List tracked wallets.
- `remove <walletRefs...>`: Remove by name, ID, or address.
- `group [groupOrAction] [operationOrName] [walletRefs...]`: Group management entrypoint.

### `lending`

Explore lending markets and prepare lending actions.

```bash
defi lending markets
defi lending pools --sort-by supplyAPY --sort-order desc
defi lending pools <pool-id>
defi lending positions --wallet main --overview
defi lending deposit --id <pool-id> --amount 10 --wallet main --confirm
defi lending repay --id <pool-id> --amount 5 --wallet main
```

Subcommands:

- `markets [id]`: Market summaries or one market by ID.
- `pools [id]`: Pool rows or one pool by ID.
- `positions`: Lending positions.
- `deposit`, `withdraw`, `borrow`, `repay`: Prepare and optionally submit intents.

### `vault`

Explore vault markets and prepare stake/unstake actions.

```bash
defi vault list
defi vault positions --wallet main
defi vault stake --id <vault-id> --amount 2 --wallet main --confirm
defi vault unstake --id <vault-id> --amount 1 --wallet main
```

Subcommands:

- `list`
- `positions`
- `stake`
- `unstake`

### `lp`

Sync and inspect LP data.

```bash
defi lp sync
defi lp list --overview
defi lp position --wallet main
```

Subcommands:

- `sync`
- `list`
- `position`

### `lst`

Explore liquid staking markets and prepare stake/unstake actions.

```bash
defi lst list
defi lst positions --wallet main
defi lst stake --id <market-id> --amount 3 --wallet main --confirm
defi lst unstake --id <market-id> --amount 1 --wallet main
```

Subcommands:

- `list`
- `positions`
- `stake`
- `unstake`

### `token`

Inspect token prices from local cache and search token metadata.

```bash
defi token list
defi token list --search SUI
defi token search SUI
defi token search SUI --verify
defi token search 0x2::sui::SUI
```

Notes:

- `token list` rows include `coinType` and `decimal`.
- `token search --verify` only returns `isVerify=true` tokens.

### `balance`

List wallet token balances with USD valuation.

```bash
defi balance --wallet main
defi balance --wallet main --overview
defi balance --wallet main --search usdc --contract 0xmock::usdc::USDC
```

### `swap`

Create quotes, inspect quote history, and execute quotes.

```bash
defi swap --from SUI --to USDC --amount 1
defi swap --from SUI --to USDC --amount 1 --confirm
defi swap quote
defi swap quote <quote-id>
defi swap exec <quote-id>
defi swap exec <quote-id> --refresh
```

Subcommands:

- Root `swap`: quote creation (and optional immediate execution with `--confirm`)
- `quote [quoteId]`: List quotes or show one quote detail
- `exec <quoteId>`: Execute a stored quote

Symbol resolution behavior:

- If `--from`/`--to` is a symbol, CLI resolves via local `token list` cache first.
- If symbol is not found locally, CLI falls back to verified token search and picks exact symbol matches only.

### `rewards`

Inspect and claim rewards.

```bash
defi rewards list --wallet main
defi rewards list --wallet main --type lending,vault --overview
defi rewards claim --wallet main --confirm
```

Subcommands:

- `list`
- `claim`

## Advanced Commands

### `position` (advanced)

Internal/advanced position orchestration.

```bash
defi position sync --wallet main
defi position overview --wallet main
```

### `tx` (advanced)

Low-level transaction intent command.

```bash
defi tx prepare \
  --protocol navi \
  --action deposit \
  --params '{"amount":"1","market":"NAVI SUI Market","pool":"SUI"}' \
  --wallet main

defi tx retry-session <intent-id>
```
