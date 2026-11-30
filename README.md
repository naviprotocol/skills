<div align="center">

# NAVI Protocol Skills for AI Agents

**Give your AI coding agent superpowers for Sui DeFi development.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-brightgreen)](https://github.com/vercel-labs/skills)

[Quick Start](#quick-start) · [Available Skills](#available-skills) · [Usage Examples](#usage-examples)

</div>

---

## Overview

This repository provides a collection of **AI agent skills** for building DeFi applications on Sui blockchain with the [NAVI Protocol](https://naviprotocol.io) SDK.

Skills are structured markdown files that teach AI agents how to use specific APIs — including type definitions, code examples, and best practices. Once installed, your agent automatically recognizes Sui DeFi tasks and applies the correct NAVI SDK patterns.

**Compatible with:** Claude Code · Cursor · OpenAI Codex · Windsurf · any agent supporting the [Agent Skills spec](https://github.com/vercel-labs/skills)

## Available Skills

### [navi-sdk](skills/navi-sdk)

NAVI Protocol TypeScript SDK — covers token swapping, lending/borrowing, DCA, cross-chain bridging, leveraged positions, vaults, and wallet integration on Sui.

This is an **index skill** that routes to the appropriate sub-skill based on your task:

| Sub-skill | Package | What it does |
|-----------|---------|-------------|
| [swap](skills/navi-sdk/swap) | `@naviprotocol/astros-aggregator-sdk` | Same-chain swap quotes and transaction builders |
| [lending](skills/navi-sdk/lending) | `@naviprotocol/lending` | Deposit, borrow, repay, flash loans, liquidation, rewards & E-Mode |
| [dca](skills/navi-sdk/dca) | `@naviprotocol/astros-dca-sdk` | Dollar Cost Averaging order creation and management |
| [bridge](skills/navi-sdk/bridge) | `@naviprotocol/astros-bridge-sdk` | Cross-chain bridging (Ethereum, Solana, Polygon, etc.) via Mayan |
| [multiply](skills/navi-sdk/multiply) | `@naviprotocol/multiply` | Quote and build a leveraged position using a registry-bound AccountCap |
| [vault](skills/navi-sdk/vault) | `@naviprotocol/vault` | Discover vaults, deposit, withdraw or track asynchronous settlement |
| [wallet-client](skills/navi-sdk/wallet-client) | `@naviprotocol/wallet-client` | Integrate a signer, balances and DeFi modules in a TypeScript wallet |

### [defi-agent-cli](skills/defi-agent-cli)

DeFi CLI skill for wallet configuration, market discovery, positions, swaps, and rewards operations with the `defi` command.

### Architecture

This repository has **two complementary skill paths**:

1. `navi-sdk` for SDK-based development tasks (code, PTB composition, package APIs).
2. `defi-agent-cli` for operational CLI tasks with the `defi` command (inspection, quoting, execution).

```
User Intent
├─ SDK/API development
│  └─ navi-sdk (index skill)
│     ├─ swap
│     ├─ lending
│     ├─ dca
│     ├─ bridge
│     ├─ multiply
│     ├─ vault
│     └─ wallet-client
└─ CLI operations
   └─ defi-agent-cli (command workflow)
      ├─ config / wallets
      ├─ lending / vault / lp
      ├─ swap / quote / exec
      └─ rewards
```

`navi-sdk` routes by DeFi capability using the SDK index and then loads detailed API docs/examples from each sub-skill.

`defi-agent-cli` executes intent through deterministic command flows (`config`, `wallets`, `lending`, `vault`, `lp`, `swap`, `rewards`) with read-first and optional confirm-for-submit patterns.

## Quick Start

### Option 1: CLI (Recommended)

```bash
npx skills add naviprotocol/skills
```

Install a specific sub-skill only:

```bash
npx skills add naviprotocol/skills --skill navi-sdk
```

List all available skills:

```bash
npx skills add naviprotocol/skills --list
```

Skills are installed to `.agents/skills/` and automatically symlinked into agent-specific directories.

### Option 2: Clone

```bash
git clone https://github.com/naviprotocol/skills.git
cp -r skills/skills/* .agents/skills/
```

### Option 3: Git Submodule

```bash
git submodule add https://github.com/naviprotocol/skills.git .agents/navi-skills
```

## Usage Examples

Once installed, just describe what you want in natural language:

| You say | Skill used |
|---------|-----------|
| "Swap 100 SUI to USDC with best price" | navi-sdk → **swap** |
| "Deposit 1000 USDC as collateral and borrow SUI" | navi-sdk → **lending** |
| "Execute a flash loan for arbitrage" | navi-sdk → **lending** |
| "Set up a weekly DCA order to buy BTC with USDC" | navi-sdk → **dca** |
| "Bridge 50 USDC from Ethereum to Sui" | navi-sdk → **bridge** |
| "List balances and execute swaps with the defi CLI" | **defi-agent-cli** |

## Contributing

Found a way to improve a skill or have a new one to add? PRs and issues are welcome.

## License

[MIT](LICENSE)
