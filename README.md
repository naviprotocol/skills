# NAVI Protocol Skills for AI Agents

A collection of AI agent skills for building DeFi applications on Sui blockchain with the NAVI Protocol SDK. Works with Claude Code, OpenAI Codex, Cursor, Windsurf, and any agent that supports the [Agent Skills spec](https://github.com/vercel-labs/skills).

## What are Skills?

Skills are markdown files that give AI agents specialized knowledge and workflows for specific tasks. When you add these to your project, your agent can recognize when you're working on a NAVI Protocol / Sui DeFi task and apply the right APIs, patterns, and best practices.

## Available Skills

| Skill | Description |
|-------|-------------|
| [navi-sdk](skills/navi-sdk) | NAVI Protocol TypeScript SDK index — routes to the appropriate sub-skill based on your task |
| [swap](skills/navi-sdk/swap) | DEX aggregation for optimal token swaps on Sui (`@naviprotocol/astros-aggregator-sdk`) |
| [lending](skills/navi-sdk/lending) | Lending, borrowing, flash loans, liquidation, rewards & E-Mode (`@naviprotocol/lending`) |
| [dca](skills/navi-sdk/dca) | Dollar Cost Averaging orders on Sui (`@naviprotocol/astros-dca-sdk`) |
| [bridge](skills/navi-sdk/bridge) | Cross-chain bridging via Mayan (`@naviprotocol/astros-bridge-sdk`) |

## How Skills Work Together

The `navi-sdk` skill is the **index** — every other DeFi skill is a sub-skill under it. When the agent reads `navi-sdk`, it identifies your task and routes to the appropriate sub-skill for full API reference and code examples.

```
                    ┌─────────────────────────┐
                    │        navi-sdk          │
                    │  (index — read first)    │
                    └────────────┬────────────┘
                                 │
          ┌──────────┬───────────┼───────────┬──────────┐
          ▼          ▼           ▼           ▼          ▼
     ┌─────────┐ ┌────────┐ ┌────────┐ ┌────────┐
     │  swap   │ │lending │ │  dca   │ │ bridge │
     │         │ │        │ │        │ │        │
     ├─────────┤ ├────────┤ ├────────┤ ├────────┤
     │Quotes   │ │Deposit │ │Create  │ │Quotes  │
     │Swap PTB │ │Borrow  │ │Cancel  │ │Swap    │
     │DEX route│ │Repay   │ │Query   │ │Status  │
     │Fee      │ │Flash   │ │Config  │ │Chains  │
     │Config   │ │Liquidat│ │        │ │Tokens  │
     │         │ │Rewards │ │        │ │        │
     │         │ │E-Mode  │ │        │ │        │
     └─────────┘ └────────┘ └────────┘ └────────┘
```

## Installation

### Option 1: CLI Install (Recommended)

Use [npx skills](https://github.com/vercel-labs/skills) to install skills directly:

```bash
# Install all skills
npx skills add naviprotocol/skills

# Install specific skills
npx skills add naviprotocol/skills --skill navi-sdk

# List available skills
npx skills add naviprotocol/skills --list
```

This automatically installs to your `.agents/skills/` directory and symlinks into agent-specific directories.

### Option 2: Clone and Copy

```bash
git clone https://github.com/naviprotocol/skills.git
cp -r skills/skills/* .agents/skills/
```

### Option 3: Git Submodule

```bash
git submodule add https://github.com/naviprotocol/skills.git .agents/navi-skills
```

## Usage

Once installed, just ask your agent to help with Sui DeFi tasks:

```
"Swap 100 SUI to USDC on Sui using NAVI"
→ Uses navi-sdk → swap skill

"Set up a weekly DCA order to buy BTC with USDC"
→ Uses navi-sdk → dca skill

"Deposit 1000 USDC as collateral and borrow SUI"
→ Uses navi-sdk → lending skill
```

## Skill Categories

### DeFi SDK (`navi-sdk`)

- `swap` — DEX aggregation across 13 DEXes (Cetus, Turbos, DeepBook, Bluefin, etc.)
- `lending` — Deposit, borrow, repay, flash loans, liquidation, rewards, E-Mode
- `dca` — Dollar Cost Averaging order creation and management
- `bridge` — Cross-chain bridging via Mayan protocol

## Contributing

Found a way to improve a skill or have a new one to add? PRs and issues welcome!

## License

MIT — Use these however you want.
