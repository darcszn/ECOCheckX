# Contributing to ECOCheckX

Thank you for your interest in contributing to ECOCheckX. This guide covers everything you need to get started, aligned with Stellar Wave contribution cycle requirements.

---

## Code of Conduct

Be respectful, inclusive, and constructive. We follow the [Contributor Covenant](https://www.contributor-covenant.org/).

---

## Branch Naming

| Type | Pattern | Example |
|---|---|---|
| Feature | `feat/<short-description>` | `feat/report-offline-queue` |
| Bug fix | `fix/<short-description>` | `fix/reward-idempotency` |
| Contract | `contract/<name>-<change>` | `contract/reward-daily-cap` |
| Docs | `docs/<topic>` | `docs/api-reference` |
| Chore | `chore/<task>` | `chore/update-deps` |

---

## Pull Request Standards

1. PRs must reference at least one issue or requirement (e.g., `Closes #42`, `Implements req 4.1`)
2. All CI checks must pass before merge (lint, type-check, tests, `npm audit`, `cargo audit`)
3. Smart contract changes require two reviewer approvals
4. Include a brief description of what changed and why
5. Update `CHANGELOG.md` under `[Unreleased]` for user-facing changes

---

## Code Style

### TypeScript (services, PWA, dashboard)

- Formatter: **Prettier** (config at root `.prettierrc`)
- Linter: **ESLint** (config at root `eslint.config.js`)
- Run before committing: `npm run lint && npm run format`

### Rust (Soroban contracts)

- Formatter: `rustfmt` (`cargo fmt`)
- Linter: `clippy` (`cargo clippy -- -D warnings`)
- Run before committing: `cargo fmt && cargo clippy`

---

## Testing Requirements

- All new features must include unit or integration tests
- Soroban contracts must maintain ≥90% line coverage (`cargo-tarpaulin`)
- Property-based tests are encouraged for invariant validation
- Run tests: `npm test` (services/PWA) · `cargo test` (contracts)

---

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(reports): add offline queue with IndexedDB
fix(reward-contract): enforce idempotency on distribute_report_reward
docs(api): update OpenAPI spec for /datafeed endpoint
```

---

## Stellar Wave Contribution Cycle

- All Soroban contract changes must be deployed to testnet and verified before mainnet
- Contract addresses and WASM hashes must be updated in `contracts/registry.json` within 24 hours of testnet deployment
- OpenAPI spec (`openapi.yaml`) must stay in sync with the implementation (enforced by CI)
- Changelog must be updated with every release following [Keep a Changelog](https://keepachangelog.com/) format

---

## Getting Help

Open a GitHub Discussion or reach out in the project's community channels.
