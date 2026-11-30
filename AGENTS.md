# NAVI Protocol Agent Skills

This repository contains AI agent skills for the NAVI Protocol ecosystem on Sui blockchain.

## Repository Structure

```
skills/
├── navi-sdk/              # NAVI TypeScript SDK packages
│   ├── SKILL.md           # Index skill — routes to sub-skills
│   ├── swap/              # DEX aggregation & token swaps
│   ├── lending/           # Lending, borrowing, flash loans, liquidation
│   ├── dca/               # Dollar Cost Averaging orders
│   ├── bridge/            # Cross-chain bridging
│   ├── multiply/          # Leveraged lending positions
│   ├── vault/             # NAVI and Volo vaults
│   └── wallet-client/     # Wallet integration and simulation
└── defi-agent-cli/        # DeFi CLI operations via `defi` command
    ├── SKILL.md           # CLI workflow and execution rules
    ├── agents/            # Skill UI metadata
    └── references/        # Command reference and workflow examples
```

## Conventions

- Each skill directory contains a `SKILL.md` with YAML frontmatter (`name` + `description`).
- Sub-skills include `references/types.md` for type definitions and `references/examples/` for code examples.
- The `navi-sdk` skill is an index that routes to the appropriate sub-skill based on the developer's task.

## Installation

```bash
npx skills add naviprotocol/skills
```
