# DeFi CLI Workflows

Use this reference as a fast map from user intent to concrete commands.

## Install CLI

```bash
npm install -g defi-agent-cli
defi --help
```

## Quick Checks

```bash
defi config list
defi config set logLevel error
defi wallets list --json
defi balance --wallet main --overview --json
defi rewards list --wallet main --overview --json
```

## Wallet Management

```bash
defi wallets add --address 0xabc --name main
defi wallets switch main
defi wallets group create core
defi wallets group core add main
defi wallets list --group core
```

## Lending

Inspect:

```bash
defi lending markets --json
defi lending pools --sort-by supplyAPY --sort-order desc --json
defi lending positions --wallet main --overview --json
```

Prepare:

```bash
defi lending deposit --id <pool-id> --amount 10 --wallet main
defi lending repay --id <pool-id> --amount 5 --wallet main
```

Submit:

```bash
defi lending deposit --id <pool-id> --amount 10 --wallet main --confirm
```

## Vault and LST

```bash
defi vault list --json
defi vault positions --wallet main --json
defi vault stake --id <vault-id> --amount 2 --wallet main

defi lst list --json
defi lst positions --wallet main --json
defi lst stake --id <market-id> --amount 3 --wallet main
```

## LP

```bash
defi lp sync
defi lp list --overview --json
defi lp position --wallet main --json
```

## Token

```bash
defi token list --json
defi token list --search SUI --json
defi token search USDC --verify --json
defi token search 0x2::sui::SUI --json
```

## Swap

Create quote:

```bash
defi swap --from SUI --to USDC --amount 1 --json
```

Note:

- Symbol input resolves from local token cache first.
- If local cache misses, swap falls back to verified token search and uses exact symbol matches.

Inspect quote:

```bash
defi swap quote
defi swap quote <quote-id> --json
```

Execute quote:

```bash
defi swap exec <quote-id>
defi swap exec <quote-id> --refresh
```

## Rewards

```bash
defi rewards list --wallet main --type lending,vault --overview --json
defi rewards claim --wallet main
defi rewards claim --wallet main --confirm
```

## Advanced

```bash
defi position sync --wallet main
defi position overview --wallet main --json

defi tx prepare \
  --protocol navi \
  --action deposit \
  --params '{"amount":"1","market":"NAVI SUI Market","pool":"SUI"}' \
  --wallet main
defi tx retry-session <intent-id>
```
