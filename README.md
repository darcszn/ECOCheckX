# ECOCheckX

> A Stellar-powered, open-source, mobile-first decentralized application (dApp) for eco-reporting, community clean-ups, and on-chain micro-rewards.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stellar](https://img.shields.io/badge/Built%20on-Stellar-blue)](https://stellar.org)
[![Soroban](https://img.shields.io/badge/Smart%20Contracts-Soroban-purple)](https://soroban.stellar.org)

---

## Overview

ECOCheckX turns passive citizens into active eco-stewards. Citizens report litter, join community clean-ups, earn instant micro-rewards in XLM or custom Stellar tokens, and feed tamper-proof environmental data to governments, NGOs, and carbon credit registries — all on the Stellar network via Soroban smart contracts.

**Core value:** Verifiable environmental data that can unlock carbon credits or donor funding, with instant mobile-money rewards for contributors in Africa and beyond.

---

## Features

- **Litter Reporting** — Geo-tagged, photo-evidenced reports with offline queuing for low-bandwidth environments
- **Community Clean-up Events** — Organizers create events with reward budgets; participants earn on-chain rewards
- **Instant Micro-Rewards** — XLM or custom Stellar tokens distributed via Soroban smart contracts within seconds of verification
- **On-Chain Data Feed** — Verified environmental data signed by the oracle and accessible to governments, NGOs, and carbon credit registries
- **Mobile-Money Integration** — SEP-24 Anchor integration for M-Pesa, MTN MoMo, and other mobile-money withdrawals
- **Leaderboard & Badges** — Gamified contribution scoring with on-chain NFT-equivalent achievement badges
- **Analytics Dashboard** — Public heatmaps, impact metrics, and PDF reports with cryptographic proofs
- **On-Chain Governance** — Token-weighted voting on platform parameters via Soroban governance contract

---

## Architecture

```
apps/
  pwa/              # React + Vite PWA (mobile-first, offline-capable)
  dashboard/        # React analytics dashboard (Recharts + Mapbox GL)

services/
  api-gateway/      # Node.js / Fastify — auth, reports, events, rewards, data feed
  oracle/           # Verification oracle — verifier assignment, vote collection, on-chain settlement
  image-analysis/   # Image AI pre-screening (Google Vision API / CLIP)
  notifications/    # FCM push + SMS (Africa's Talking / Twilio)

contracts/
  reward_contract/           # Soroban — reward distribution, daily caps, circuit-breaker
  fund_pool_contract/        # Soroban — treasury, multi-sig withdrawals, time-locked donations
  verification_oracle_contract/ # Soroban — on-chain verification records, reward triggers
  governance_contract/       # Soroban — token-weighted voting, proposal execution
```

**Tech stack:** Soroban (Rust) · Stellar Mainnet/Testnet · React + Vite PWA · Node.js/Fastify · PostgreSQL · Redis · IPFS · GitHub Actions

---

## Quick Start

> Requires: Docker, Docker Compose, Node.js ≥20, Rust + `soroban-cli`

```bash
# Clone the repo
git clone https://github.com/darcszn/ECOCheckX.git
cd ECOCheckX

# Copy environment variables
cp .env.example .env

# Start all services (PostgreSQL, Redis, IPFS, Horizon proxy, API gateway, Oracle, etc.)
./scripts/dev-setup.sh
```

---

## Smart Contracts

| Contract | Description |
|---|---|
| `reward_contract` | Distributes XLM/token rewards; enforces daily caps and idempotency |
| `fund_pool_contract` | On-chain treasury with multi-sig withdrawals and time-locked donations |
| `verification_oracle_contract` | Records verified reports on-chain; triggers reward distributions |
| `governance_contract` | Token-weighted voting on platform parameter changes |

Contract addresses (testnet/mainnet) are published in [`contracts/registry.json`](contracts/registry.json) after each deployment.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for code style, branch naming, pull request, and review standards aligned with Stellar Wave contribution cycle requirements.

---

## License

[MIT](LICENSE) — free to use, modify, and distribute.

---

## Stellar Wave

This project is submitted as part of the **Stellar Drips Wave** contribution cycle. All smart contracts are implemented in Soroban (Rust), deployed on the Stellar network, and follow Stellar Ecosystem Proposal (SEP) standards for interoperability.
