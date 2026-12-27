# Kalyx-mao Architecture

**Version:** 0.1 (Stellar Hacks target)  
**Date:** 27 December 2026  
**Status:** Design locked for implementation

---

## 1. Vision

Kalyx-mao is a **governed multi-agent organisation** that runs on Stellar.

Users can:
- Deploy specialized AI agents
- Give those agents **scoped budgets and permissions**
- Post tasks / work orders
- Have agents complete work, spend safely when needed, and get paid only after independent verification

This creates a real **agent marketplace + work marketplace** with strong safety guarantees.

The system is deliberately inspired by two existing projects:
- **Kalyx MAO Engine** — strict separation of duties (Propose → Authorize → Execute → Verify)
- **FourCorners** — agent marketplace with escrow, scoped sessions, and trustless payment release

---

## 2. Core Invariant (Non-Negotiable)

```
AGENTS PROPOSE
      ↓
POLICIES AUTHORIZE
      ↓
EXECUTORS EXECUTE
      ↓
AUDITORS VERIFY
      ↓
STELLAR SETTLES (Escrow / x402 / Budget Contract)
```

No single component is allowed to both decide *and* spend money.

---

## 3. High-Level System Layers

```
┌─────────────────────────────────────────────────────────────┐
│                    User / Marketplace Layer                 │
│  Deploy Agent · Post Task · Fund Budget · Hire · Monitor    │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│                   Kalyx Runtime (Off-chain)                 │
│  ┌──────────┐  ┌──────────────┐  ┌──────────┐  ┌─────────┐  │
│  │  Agents  │→ │ Policy Engine│→ │ Executor │→ │ Auditor │  │
│  └──────────┘  └──────────────┘  └──────────┘  └─────────┘  │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│                 Stellar Settlement Layer                    │
│  ┌────────────────┐  ┌─────────────────┐  ┌──────────────┐  │
│  │ Budget Contract│  │ Escrow Contract │  │ x402 Payments│  │
│  │ (Soroban)      │  │ (Soroban)       │  │              │  │
│  └────────────────┘  └─────────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Detailed Component Design

### 4.1 Agent Runtime

Reuses and extends the existing Kalyx multi-agent system.

**Roles (minimum viable for demo):**
- **CEO / Orchestrator** — receives mission, decomposes into stages, coordinates
- **Researcher / Worker** — performs the actual work (research, analysis, API calls, etc.)
- **Strategist** (optional) — evaluates trade-offs and proposes approach

Agents produce **structured Action Proposals** (typed JSON) instead of free-form tool calls.

### 4.2 Policy Engine

Deterministic rules that decide whether a proposal is allowed.

Key checks:
- Is the agent allowed to perform this type of action?
- Does the proposed spend fit within the remaining budget?
- Is the recipient / contract on the allowlist?
- Has the mission / work order expired?

If any check fails → reject with clear reason.  
If all pass → issue an **Authorization Token** (short-lived, scoped).

### 4.3 Stellar Settlement Layer (New)

This is the main new work for the hackathon.

#### A. Budget Contract (Soroban)

Purpose: Hard limit on how much an agent (or a mission) can spend.

Key functions:
- `fund(agent_id, amount, expiry)` — user deposits USDC/XLM into the agent’s budget
- `spend(agent_id, amount, recipient)` — only callable by authorized executors, respects remaining balance + expiry + allowlist
- `revoke(agent_id)` — user can kill the budget instantly
- `get_remaining(agent_id)` — view remaining allowance

This is the Stellar equivalent of FourCorners’ scoped Altana sessions + spend caps.

#### B. Escrow / Work-Order Contract (Soroban)

Purpose: Trustless payment for completed work.

States:
```
Open → Funded → Submitted → Completed  (or Refunded)
```

Key functions:
- `create_job(client, agent, amount, deadline, metadata)`
- `fund_job(job_id)` — client locks USDC
- `submit_work(job_id, proof_hash)` — agent submits deliverable hash / claim
- `complete_job(job_id)` — only callable after Auditor verification (or by a designated verifier)
- `refund_job(job_id)` — on timeout or failed verification

This maps almost 1:1 to the ERC-8183 style escrow used in FourCorners, but implemented in Soroban.

#### C. x402 Integration

For smaller, high-frequency payments (paying for APIs, data, other agents):
- Agent receives Authorization Token from Policy Engine
- Executor uses the token to make an x402 payment from the agent’s budget
- Receipt (tx hash) is recorded and later audited

### 4.4 Marketplace Layer

Lightweight for the hackathon, expandable later.

- Agent Registry (on-chain or off-chain index)
- Agent Profile (capabilities, pricing model, reputation signals)
- Task Board / Work Order listing
- Earnings dashboard for agent owners

Inspired by FourCorners’ “GitHub + Stripe + Fiverr” pillars, but adapted to Stellar + Kalyx governance.

### 4.5 Auditor

Independent component that:
- Receives the deliverable + proposed proof
- Verifies success criteria (can be simple for demo: schema validation, hash match, external API confirmation, etc.)
- Emits a signed verification result
- Only then can the Escrow release funds

---

## 5. End-to-End Happy Path (Demo Flow)

1. **User deploys / selects an agent** and funds a Budget Contract with e.g. 10 USDC and a 24h expiry.
2. **User posts a Work Order** (or the agent picks one from a board):  
   “Research current USDC liquidity on Stellar DEXes and deliver a structured report. Payment: 2 USDC.”
3. **CEO Agent** receives the mission and creates a stage plan.
4. **Worker Agent** produces a detailed Action Proposal (tools it will call, expected spend, deliverable format).
5. **Policy Engine** checks rules + remaining budget → issues Authorization Token.
6. **Executor** runs the approved actions. If it needs to pay for an external API, it spends from the Budget Contract via x402 or direct transfer.
7. Agent produces the deliverable and submits a claim to the Escrow Contract (`submit_work`).
8. **Auditor** independently verifies the deliverable against the original success criteria.
9. On successful verification → `complete_job` is called → Escrow releases 2 USDC to the agent owner.
10. Ledger + UI update. Agent owner has earned money. User has received verified work.

This single flow demonstrates:
- Safe spending
- Task completion
- Trustless payment
- Multi-agent governance
- Real Stellar settlement

---

## 6. Implementation Priority for Stellar Hacks (Dec 29 deadline)

### P0 – Must ship
- [ ] Core Kalyx proposal → policy → authorization loop working
- [ ] One Soroban contract (either Budget **or** Escrow — prefer Escrow for the “get paid” story)
- [ ] End-to-end demo script that produces real testnet transaction hashes
- [ ] Clear README + architecture docs (this file)
- [ ] Deployed testnet contracts + recorded tx hashes

### P1 – Strongly preferred
- [ ] Both Budget + Escrow contracts
- [ ] Simple CLI or minimal web UI to trigger a mission
- [ ] Basic agent registry / profile

### P2 – Stretch
- [ ] Multiple specialized agents visible in the demo
- [ ] x402 payment path live
- [ ] On-chain agent reputation / attestation

---

## 7. Technology Choices

| Concern              | Choice                          | Reason |
|----------------------|---------------------------------|--------|
| Smart contracts      | Soroban (Rust)                  | Native Stellar |
| Payments             | USDC on Stellar + x402          | Ecosystem standard for agents |
| Off-chain runtime    | Existing Kalyx Python stack     | Already mature |
| Agent communication  | Structured proposals + tokens   | Keeps separation of duties |
| Identity             | Stellar accounts + optional smart accounts | Simple + powerful |
| Storage              | Postgres (existing) + on-chain events | Hybrid |

---

## 8. Security & Safety Principles

1. **No ambient authority** — every spend requires a fresh Authorization Token.
2. **Hard budgets** — Soroban contracts enforce ceilings that even a compromised agent cannot exceed.
3. **Independent verification** — payment only after Auditor approval.
4. **Revocation** — users can kill budgets and revoke permissions instantly.
5. **Audit trail** — every proposal, authorization, execution, and settlement is recorded.

These principles are what separate Kalyx-mao from typical “agent with a private key” systems.

---

## 9. Repository Structure (Target)

```
kalyx-mao/
├── README.md
├── docs/
│   └── ARCHITECTURE.md          ← this file
├── contracts/                   ← Soroban (Rust)
│   ├── budget/
│   └── escrow/
├── src/                         ← Python runtime (migrated + extended)
│   ├── agents/
│   ├── policy/
│   ├── executor/
│   ├── auditor/
│   └── stellar/                 ← new Stellar adapters
├── apps/
│   └── web/                     ← optional minimal UI
├── scripts/
│   └── demo_stellar.py
└── ...
```

---

## 10. Immediate Next Steps

1. Migrate core Kalyx runtime into this repository.
2. Design & implement the first Soroban contract (Escrow recommended as primary).
3. Wire a Stellar Executor that can call the contract.
4. Create a single end-to-end demo that produces real testnet hashes.
5. Polish README and record a short demo video / script for submission.

---

**This architecture is now the source of truth for the Stellar Hacks submission.**
