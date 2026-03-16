# Design Document — ECOCheckX Platform

## Overview

ECOCheckX is a mobile-first, open-source decentralized application (dApp) that turns passive citizens into active eco-stewards. Citizens report litter, join community clean-ups, earn instant micro-rewards in XLM or custom Stellar tokens, and feed tamper-proof environmental data to governments, NGOs, and carbon credit registries — all on the Stellar network via Soroban smart contracts.

### Design Goals

- **Low-cost, low-latency rewards**: Stellar's ~5-second finality and sub-cent fees make instant micro-rewards viable for Africa's mobile-money users.
- **Tamper-proof data**: All verified reports and reward flows are anchored on-chain; no single party can alter the record.
- **Progressive decentralization**: Start with a trusted API gateway and oracle, migrate governance on-chain as the community matures.
- **Offline-first mobile UX**: PWA with local queuing for low-bandwidth environments.
- **Open-source composability**: MIT license, OpenAPI specs, Docker Compose dev environment, and a public contract registry.

### Technology Choices

| Layer | Technology | Rationale |
|---|---|---|
| Smart contracts | Soroban (Rust) | Native to Stellar, auditable WASM, low fees |
| Blockchain | Stellar Mainnet / Testnet | Fast finality, built-in asset issuance, SEP standards |
| Mobile client | React + Vite PWA | Offline support, installable, broad device coverage |
| API gateway | Node.js / Fastify | Low overhead, OpenAPI-first, easy horizontal scaling |
| Database | PostgreSQL | Relational integrity for off-chain state, JSONB for flexible metadata |
| Photo storage | IPFS (via web3.storage / Pinata) | Content-addressed, decentralized, permanent |
| Image AI | Google Vision API / open-source CLIP model | Pre-screen litter photos, reduce false positives |
| Auth | JWT + OAuth2 (Google, Apple) | Standard, mobile-friendly |
| KYC | Persona / Smile Identity (Africa-focused) | Configurable, SEP-12 compatible |
| Anchor | MoneyGram Access / local SEP-24 anchor | Mobile-money off-ramp (M-Pesa, MTN MoMo) |
| Analytics dashboard | React + Recharts + Mapbox GL | Interactive heatmaps, PDF export |
| CI/CD | GitHub Actions | Automated tests, contract deployment, OpenAPI sync |

---

## Architecture

### High-Level System Diagram

```mermaid
graph TB
    subgraph Mobile Client [Mobile Client - PWA]
        MC[React PWA]
        SW[Service Worker / Offline Queue]
    end

    subgraph Backend [API Gateway - Node.js/Fastify]
        AG[API Gateway]
        AUTH[Auth Service]
        NOTIF[Notification Service]
        AI[Image Analysis Service]
        ORACLE[Verification Oracle Service]
        DATAFEED[Data Feed Service]
    end

    subgraph Storage
        PG[(PostgreSQL)]
        IPFS[(IPFS)]
        REDIS[(Redis Cache)]
    end

    subgraph Stellar [Stellar Network]
        HORIZON[Horizon API]
        subgraph Contracts [Soroban Contracts]
            RC[Reward Contract]
            FP[Fund Pool Contract]
            VO[Verification Oracle Contract]
            GOV[Governance Contract]
        end
    end

    subgraph External
        ANCHOR[SEP-24 Anchor]
        KYC[KYC Service]
        CARBON[Carbon Credit Registry]
        PUSH[Push / SMS Gateway]
    end

    MC <-->|HTTPS / REST| AG
    SW -->|queued reports| AG
    AG --> AUTH
    AG --> AI
    AG --> ORACLE
    AG --> DATAFEED
    AG <--> PG
    AG <--> REDIS
    AG --> IPFS
    AG <--> HORIZON
    ORACLE --> VO
    VO --> RC
    RC --> FP
    AG --> ANCHOR
    AG --> KYC
    AG --> CARBON
    AG --> PUSH
    HORIZON <--> Contracts
```

### Deployment Architecture

```mermaid
graph LR
    subgraph CDN
        PWA[PWA Static Assets]
    end
    subgraph K8s Cluster
        GW[API Gateway Pods]
        WK[Worker Pods - Oracle/Notifications]
        DB[(PostgreSQL RDS)]
        RD[(Redis)]
    end
    subgraph Stellar
        TN[Testnet]
        MN[Mainnet]
    end
    PWA --> GW
    GW --> DB
    GW --> RD
    GW --> MN
    WK --> MN
    WK --> DB
```

### Key Architectural Decisions

1. **Off-chain oracle, on-chain settlement**: Verification logic runs off-chain (cheaper, faster) but the final verdict and reward trigger are recorded on-chain via the Verification Oracle Contract. This balances cost with tamper-resistance.
2. **Escrow-per-event**: Each clean-up event locks its reward budget in a dedicated escrow account (a Stellar account controlled by the Fund Pool contract), preventing reward budget conflicts between concurrent events.
3. **IPFS for photos**: Photos are too large for on-chain storage. Content-addressed IPFS hashes stored on-chain provide integrity guarantees without cost.
4. **Sponsored transactions**: New users receive their first XLM reserve via Stellar's fee-bump / sponsorship mechanism, removing the onboarding friction of needing XLM before earning any.
5. **Progressive governance**: Admin multi-sig controls critical parameters initially; governance token voting is introduced after the community reaches a critical mass.

---

## Components and Interfaces

### 1. Mobile Client (PWA)

**Responsibilities**: Report submission, event discovery, reward history, leaderboard, wallet management, offline queuing.

**Key modules**:
- `ReportFlow` — GPS capture, photo compression (≤500 KB), category selection, offline queue
- `EventMap` — Mapbox GL interactive map, event join/task submission
- `WalletView` — Balance, reward history, withdrawal via SEP-24 in-app browser
- `Leaderboard` — Global / regional / event views, badge display
- `AuthFlow` — Email/password, OAuth, wallet linking
- `ServiceWorker` — Background sync for queued reports

**External interfaces**:
- REST calls to API Gateway (`/api/v1/*`)
- Stellar Wallets Kit (Freighter, LOBSTR, xBull) for signing transactions
- Anchor SEP-24 interactive iframe/redirect

### 2. API Gateway (Fastify)

**Responsibilities**: Auth, request validation, rate limiting, orchestration of backend services.

**Key routes**:

| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/auth/register` | User registration |
| POST | `/api/v1/auth/login` | JWT issuance |
| POST | `/api/v1/reports` | Submit a report |
| GET | `/api/v1/reports/:id` | Get report status |
| POST | `/api/v1/events` | Create clean-up event |
| GET | `/api/v1/events` | List/filter events |
| POST | `/api/v1/events/:id/join` | Join event |
| POST | `/api/v1/events/:id/tasks/:taskId/complete` | Submit task evidence |
| GET | `/api/v1/leaderboard` | Leaderboard query |
| GET | `/api/v1/datafeed` | Data feed query (GeoJSON/CSV) |
| GET | `/api/v1/fundpool` | Fund pool stats |
| POST | `/api/v1/withdraw` | Initiate SEP-24 withdrawal |

**Rate limiting**: 60 req/min per authenticated user (HTTP 429 on breach).

### 3. Verification Oracle Service

**Responsibilities**: Assign verifiers, collect votes, compute majority verdict, trigger on-chain settlement.

**Flow**:
```
Report submitted → AI pre-screen → assign 3 verifiers → collect votes (48h window)
→ majority verdict → call VerificationOracle contract → contract emits event
→ RewardContract triggered → tokens transferred
```

### 4. Soroban Smart Contracts

#### 4a. Reward Contract (`reward_contract`)

```rust
// Public interface (simplified)
pub trait RewardContractTrait {
    fn initialize(env: Env, admin: Address, fund_pool: Address, config: RewardConfig);
    fn distribute_report_reward(env: Env, report_id: BytesN<32>, reporter: Address, category: LitterCategory) -> Result<(), Error>;
    fn distribute_task_reward(env: Env, task_id: BytesN<32>, participant: Address) -> Result<(), Error>;
    fn distribute_verifier_reward(env: Env, report_id: BytesN<32>, verifier: Address) -> Result<(), Error>;
    fn pause(env: Env, admin: Address);
    fn unpause(env: Env, admin: Address);
    fn get_config(env: Env) -> RewardConfig;
    fn get_total_distributed(env: Env) -> i128;
}
```

#### 4b. Fund Pool Contract (`fund_pool_contract`)

```rust
pub trait FundPoolContractTrait {
    fn initialize(env: Env, admins: Vec<Address>, min_signers: u32, min_reserve: i128);
    fn deposit(env: Env, depositor: Address, amount: i128, token: Address);
    fn withdraw(env: Env, signers: Vec<Address>, recipient: Address, amount: i128, token: Address) -> Result<(), Error>;
    fn get_balance(env: Env, token: Address) -> i128;
    fn get_deposit_history(env: Env) -> Vec<DepositRecord>;
    fn schedule_release(env: Env, donor: Address, schedule: ReleaseSchedule);
}
```

#### 4c. Verification Oracle Contract (`verification_oracle_contract`)

```rust
pub trait VerificationOracleContractTrait {
    fn initialize(env: Env, oracle_keypair: Address, reward_contract: Address);
    fn record_verification(env: Env, report_id: BytesN<32>, verdict: Verdict, confidence: u32) -> Result<(), Error>;
    fn record_event_completion(env: Env, event_id: BytesN<32>, organizer: Address) -> Result<(), Error>;
    fn get_verification(env: Env, report_id: BytesN<32>) -> Option<VerificationRecord>;
}
```

#### 4d. Governance Contract (`governance_contract`)

```rust
pub trait GovernanceContractTrait {
    fn propose(env: Env, proposer: Address, proposal: Proposal) -> u64;
    fn vote(env: Env, voter: Address, proposal_id: u64, support: bool, weight: i128);
    fn execute(env: Env, proposal_id: u64) -> Result<(), Error>;
    fn get_proposal(env: Env, proposal_id: u64) -> Proposal;
}
```

### 5. Image Analysis Service

- Wraps Google Vision API (or self-hosted CLIP) behind an internal HTTP endpoint
- Returns `{ litter_detected: bool, confidence: float, flags: string[] }`
- Pre-screens before human verifier assignment; auto-approves if confidence > configurable threshold
- Target: reduce false positives by ≥30%

### 6. Data Feed Service

- Reads verified reports and events from PostgreSQL + on-chain contract state
- Exposes GeoJSON and CSV export endpoints
- Signs response payloads with the oracle's Stellar keypair (Ed25519)
- Pushes to Carbon Credit Registry API within 24h of event completion

### 7. Notification Service

- Channels: Firebase Cloud Messaging (push), Africa's Talking / Twilio (SMS)
- Events: report confirmed, reward received, badge earned, withdrawal status, fund pool alert

### 8. Analytics Dashboard

- Standalone React app (can be embedded or standalone)
- Reads from Data Feed REST API (no auth required for aggregate views)
- Mapbox GL heatmap, Recharts time-series
- PDF export via `react-pdf` with embedded cryptographic proof (SHA-256 hash of data + oracle signature)

---

## Data Models

### PostgreSQL Schema

```sql
-- Users
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email_hash TEXT UNIQUE,          -- SHA-256 of email, not plaintext
    stellar_public_key TEXT UNIQUE NOT NULL,
    role TEXT NOT NULL DEFAULT 'reporter', -- reporter | verifier | organizer | admin
    contribution_score INTEGER NOT NULL DEFAULT 0,
    kyc_status TEXT NOT NULL DEFAULT 'none', -- none | pending | verified
    device_fingerprint_hash TEXT,
    is_locked BOOLEAN NOT NULL DEFAULT FALSE,
    lock_expires_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ           -- soft delete / anonymization
);

-- Reports
CREATE TABLE reports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reporter_id UUID NOT NULL REFERENCES users(id),
    latitude DOUBLE PRECISION NOT NULL,
    longitude DOUBLE PRECISION NOT NULL,
    category TEXT NOT NULL,          -- plastic_waste | organic_waste | hazardous_waste | illegal_dumping | water_pollution | air_pollution
    description TEXT CHECK (char_length(description) <= 500),
    ipfs_hash TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'pending', -- pending | under_review | verified | rejected | flagged
    on_chain_tx_id TEXT,
    sybil_flagged BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Verifications
CREATE TABLE verifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    report_id UUID NOT NULL REFERENCES reports(id),
    verifier_id UUID NOT NULL REFERENCES users(id),
    verdict TEXT,                    -- valid | invalid | null (not yet voted)
    assigned_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    responded_at TIMESTAMPTZ,
    expires_at TIMESTAMPTZ NOT NULL  -- assigned_at + 48h
);

-- Events
CREATE TABLE events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organizer_id UUID NOT NULL REFERENCES users(id),
    title TEXT NOT NULL,
    description TEXT,
    bbox JSONB NOT NULL,             -- {min_lat, min_lng, max_lat, max_lng}
    starts_at TIMESTAMPTZ NOT NULL,
    ends_at TIMESTAMPTZ NOT NULL,
    max_participants INTEGER NOT NULL,
    reward_budget_xlm NUMERIC NOT NULL,
    escrow_account TEXT,             -- Stellar account address
    status TEXT NOT NULL DEFAULT 'open', -- open | full | active | completed | cancelled
    on_chain_tx_id TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Event Tasks
CREATE TABLE event_tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id UUID NOT NULL REFERENCES events(id),
    title TEXT NOT NULL,
    reward_allocation_xlm NUMERIC NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Event Participants
CREATE TABLE event_participants (
    event_id UUID NOT NULL REFERENCES events(id),
    user_id UUID NOT NULL REFERENCES users(id),
    joined_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    reward_reserved BOOLEAN NOT NULL DEFAULT FALSE,
    PRIMARY KEY (event_id, user_id)
);

-- Rewards
CREATE TABLE reward_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    amount_xlm NUMERIC NOT NULL,
    token_type TEXT NOT NULL DEFAULT 'XLM',
    source_type TEXT NOT NULL,       -- report_reward | task_reward | verifier_reward
    source_id UUID NOT NULL,
    stellar_tx_id TEXT UNIQUE NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Badges
CREATE TABLE badges (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    badge_type TEXT NOT NULL,        -- first_report | ten_reports | first_event | top10_regional
    stellar_asset_code TEXT,
    on_chain_tx_id TEXT,
    issued_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Governance Proposals (off-chain mirror)
CREATE TABLE governance_proposals (
    id BIGINT PRIMARY KEY,           -- matches on-chain proposal_id
    proposer_stellar_key TEXT NOT NULL,
    description TEXT NOT NULL,
    status TEXT NOT NULL,            -- active | passed | rejected | executed
    voting_ends_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- API Keys (Data Feed consumers)
CREATE TABLE api_keys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    consumer_name TEXT NOT NULL,
    key_hash TEXT UNIQUE NOT NULL,
    scopes TEXT[] NOT NULL,
    rate_limit_per_min INTEGER NOT NULL DEFAULT 60,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### On-Chain Data Structures (Soroban)

```rust
// Reward Config stored in contract storage
#[contracttype]
pub struct RewardConfig {
    pub base_reward_xlm: i128,
    pub category_multipliers: Map<LitterCategory, u32>, // basis points, 10000 = 1x
    pub verifier_reward_fraction: u32,                  // basis points
    pub daily_cap_xlm: i128,
    pub fund_pool: Address,
    pub paused: bool,
}

#[contracttype]
pub enum LitterCategory {
    PlasticWaste,
    OrganicWaste,
    HazardousWaste,
    IllegalDumping,
    WaterPollution,
    AirPollution,
}

#[contracttype]
pub struct VerificationRecord {
    pub report_id: BytesN<32>,
    pub verdict: Verdict,
    pub oracle_signature: BytesN<64>,
    pub timestamp: u64,
}

#[contracttype]
pub enum Verdict {
    Valid,
    Invalid,
}

#[contracttype]
pub struct DepositRecord {
    pub depositor: Address,
    pub amount: i128,
    pub token: Address,
    pub timestamp: u64,
}

#[contracttype]
pub struct Proposal {
    pub id: u64,
    pub proposer: Address,
    pub param_key: Symbol,
    pub new_value: Val,
    pub yes_votes: i128,
    pub no_votes: i128,
    pub voting_ends_at: u64,
    pub executed: bool,
}
```

### Report Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> Queued : submitted offline
    [*] --> Pending : submitted online
    Queued --> Pending : connectivity restored
    Pending --> UnderReview : AI pre-screen passed, verifiers assigned
    Pending --> Flagged : AI pre-screen failed / Sybil detected
    UnderReview --> Verified : majority valid votes
    UnderReview --> Rejected : majority invalid votes
    Verified --> RewardIssued : Reward_Contract transfer confirmed
    Flagged --> [*] : Admin review
```

