# Kalyx-mao

**Governed Autonomous Agents that Complete Tasks, Spend Safely, and Get Paid**

> Agents Propose → Policies Authorize → Executors Execute → Auditors Verify → Stellar Settles

Kalyx-mao is a Machine Autonomous Organisation (MAO) runtime built for Stellar. It enables users to deploy specialized AI agents that can take on real work, spend within hard limits, and receive payment only after independent verification — all settled on Stellar using Soroban smart contracts and x402 payments.

## Core Invariant

```
AGENTS PROPOSE ──► POLICIES AUTHORIZE ──► EXECUTORS EXECUTE ──► AUDITORS VERIFY ──► STELLAR SETTLES
```

No agent ever gets unrestricted execution rights or unlimited spending power.

## What You Can Do

- Deploy your own specialized agents into the Kalyx runtime
- Give agents scoped budgets and permissions (Soroban-enforced)
- Post tasks / work orders that agents can pick up
- Let agents spend safely (x402 + budget contracts) when needed
- Get paid only when the Auditor verifies successful completion
- Build an open marketplace of autonomous agents on Stellar

## Architecture Overview

See **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** for the full technical design.

### High-level layers

| Layer | Responsibility |
|-------|----------------|
| **Agent Runtime** | Multi-agent collaboration & proposal generation |
| **Policy Engine** | Deterministic authorization against rules + budgets |
| **Stellar Settlement** | Soroban Escrow + Budget contracts + x402 payments |
| **Marketplace** | Agent discovery, hiring, and earnings tracking |
| **Audit & Ledger** | Independent verification + immutable records |

## Status

This repository is being actively prepared for **Stellar Hacks** (deadline Dec 29, 2026).

Core code is being migrated from the original `kalyx-mao-engine` and extended with:
- Soroban Budget & Escrow contracts
- Stellar-native settlement paths
- Agent marketplace primitives (inspired by FourCorners)

## License

MIT
