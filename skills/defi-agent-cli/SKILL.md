---
name: defi-agent-cli
description: Operate the installed `defi-agent-cli` npm package for DeFi wallet configuration, market discovery, position inspection, swap/reward operations, and transaction preparation/submission. Use when requests involve `defi` CLI commands, wallet/group management, lending/vault/lp/lst queries, balance/price checks, swap quoting/execution, reward claiming, or translating DeFi intent into concrete CLI command sequences.
---

# DeFi Agent CLI

Use this skill to execute or compose commands for the installed `defi-agent-cli` npm package.
Prefer deterministic command sequences and machine-readable output when the result is consumed programmatically.

## Bootstrapping

1. Ensure Node.js version is `>=20`.
2. Install CLI from npm:

```bash
npm install -g defi-agent-cli
```

3. Verify installation:

```bash
defi --help
```

4. Upgrade to the latest published version when needed:

```bash
npm install -g defi-agent-cli@latest
```

## Execution Rules

1. Prefer read-only inspection commands first (`list`, `markets`, `pools`, `positions`, `overview`, `quote`) before submitting transactions.
2. Use `--json` whenever results need to be parsed or forwarded.
3. Pass wallet scope explicitly with `--wallet` or `--group` when user intent is not single-wallet.
4. Use `--chain` and `--protocol` explicitly when the task spans multiple networks/protocols.
5. For transaction-style actions, split into:
   - Dry run: run without `--confirm`.
   - Submission: rerun with `--confirm` only after user approval or explicit request.
6. Use `--verbose` for troubleshooting transaction failures.
7. Use pagination/sorting flags on large lists (`--page`, `--page-size`, `--sort-by`, `--sort-order`).

## Task Routing

1. Configuration: use `config` subcommands (`list`, `get`, `set`, `reset`), including `logLevel` to control runtime log verbosity.
2. Wallet lifecycle: use `wallets add/switch/list/remove` and `wallets group ...`.
3. Lending workflow: use `lending markets|pools|positions` then `deposit|withdraw|borrow|repay`.
4. Vault/LST workflow: use `list|positions` then `stake|unstake`.
5. LP workflow: use `lp sync`, then `lp list` and `lp position`.
6. Token discovery: use `token list` for cached prices and `token search --verify <symbolOrCoinType>` for verified token lookup.
7. Portfolio snapshot: combine `token list`, `balance`, and position commands.
8. Swaps: create quote with root `swap`, inspect via `swap quote`, execute via `swap exec`; symbol input auto-resolves from `token list`, and falls back to verified token search when needed.
9. Rewards: inspect with `rewards list`, claim with `rewards claim`.
10. Advanced intents: use `tx prepare` and `tx retry-session` for low-level operation retries.

## Command Form

Use this canonical invocation style:

```bash
defi <command> <subcommand> [flags]
```

Examples:

```bash
defi wallets list --group core --json
defi lending pools --sort-by supplyAPY --sort-order desc
defi swap --from SUI --to USDC --amount 1
defi rewards claim --wallet main
```

## Failure Handling

1. Inspect `--help` for command shape mismatch:

```bash
defi --help
defi lending --help
```

2. Rebuild when command output suggests stale build artifacts:

```bash
npm install -g defi-agent-cli@latest
```

3. Retry session-bound flows with `tx retry-session <intent-id>` when a prepare session expires.

## References

1. Read [references/workflows.md](references/workflows.md) for task-to-command mapping.
2. Read [references/cli-commands.md](references/cli-commands.md) for full option details and examples.

## Output Contract

1. Return exact command lines before execution when the request asks for command generation only.
2. Return key fields (pool id, token, amount, route, gas/fee, intent/session id, tx digest) after execution.
3. Call out whether a command only prepared an action or actually submitted on-chain.
