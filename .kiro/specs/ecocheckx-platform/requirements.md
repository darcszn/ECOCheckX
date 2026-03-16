# Requirements Document

## Introduction

ECOCheckX is an open-source, mobile-first decentralized application (dApp) built on the Stellar network and Soroban smart contracts. The platform enables citizens to report litter and environmental hazards, organize community clean-up events, earn instant micro-rewards in XLM or custom Stellar tokens, and supply verified environmental data to governments, NGOs, and carbon credit registries on-chain. The system is designed for low-bandwidth, mobile-money-centric markets (with a focus on Africa) and is released under the MIT license for Stellar Wave contribution cycles.

---

## Glossary

- **Platform**: The ECOCheckX dApp as a whole, including mobile client, backend services, and smart contracts.
- **Reporter**: A citizen user who submits litter or environmental hazard reports.
- **Verifier**: A trusted community member or automated oracle that validates submitted reports.
- **Organizer**: A user who creates and manages community clean-up events.
- **Participant**: A user who joins and completes tasks in a clean-up event.
- **Admin**: A platform administrator with elevated governance privileges.
- **Report**: A geo-tagged, photo-evidenced submission of a litter or environmental hazard.
- **Clean-up Event**: A scheduled, location-bound community activity to address reported environmental issues.
- **Reward_Contract**: The Soroban smart contract responsible for distributing XLM or custom Stellar tokens to eligible users.
- **Verification_Oracle**: The on-chain or off-chain service that validates report authenticity and clean-up completion.
- **Token**: A Stellar-issued asset (XLM or custom Stellar token) used as a micro-reward.
- **Fund_Pool**: The on-chain treasury holding tokens allocated for rewards and event funding.
- **Data_Feed**: The verified, on-chain environmental dataset made available to governments, NGOs, and carbon credit registries.
- **Carbon_Credit_Registry**: An external system that consumes verified clean-up data to issue carbon credits.
- **Wallet**: A Stellar-compatible wallet used by the Reporter, Verifier, Organizer, or Participant.
- **KYC_Service**: The identity verification service used to prevent Sybil attacks and comply with local regulations.
- **Leaderboard**: A ranked list of users by contribution score, updated in real time.
- **Contribution_Score**: A numeric value assigned to a user based on verified reports and clean-up participation.
- **Mobile_Client**: The mobile-first web or native application through which users interact with the Platform.
- **API_Gateway**: The backend service layer that mediates between the Mobile_Client and on-chain contracts.
- **IPFS**: The InterPlanetary File System used to store photo evidence in a decentralized manner.
- **Horizon**: The Stellar network's REST API used for transaction submission and account queries.
- **Soroban**: The smart contract platform on the Stellar network.
- **SEP**: Stellar Ecosystem Proposal, a set of interoperability standards for the Stellar network.
- **Anchor**: A Stellar SEP-24/SEP-6 compliant service enabling fiat on/off-ramp for mobile-money users.

---

## Requirements

### Requirement 1: User Registration and Identity

**User Story:** As a citizen, I want to register an account and link my Stellar wallet, so that I can earn rewards and have my contributions attributed to my identity.

#### Acceptance Criteria

1. THE Platform SHALL allow a user to register using an email address and password, or via a social OAuth provider (Google, Apple).
2. WHEN a user completes registration, THE Platform SHALL create a Stellar account keypair for the user if the user does not already have one, and fund it with the minimum XLM reserve via a sponsored transaction.
3. WHEN a user provides an existing Stellar public key, THE Platform SHALL associate that key with the user account without overwriting it.
4. THE Platform SHALL allow a user to link a mobile-money account via an SEP-24 compliant Anchor integration.
5. IF a user attempts to register with an email address already in use, THEN THE Platform SHALL return an error message identifying the conflict without revealing whether the email belongs to an existing account.
6. WHERE KYC is required by local regulation, THE Platform SHALL integrate with the KYC_Service to verify user identity before enabling reward withdrawals above a configurable threshold.
7. THE Platform SHALL store all personally identifiable user data encrypted at rest using AES-256.
8. WHEN a user requests account deletion, THE Platform SHALL anonymize all on-chain references to the user's identity within 30 days while preserving the integrity of the Data_Feed.

---

### Requirement 2: Litter and Environmental Hazard Reporting

**User Story:** As a Reporter, I want to submit geo-tagged, photo-evidenced litter reports from my mobile device, so that environmental issues are documented and actionable.

#### Acceptance Criteria

1. WHEN a Reporter submits a Report, THE Mobile_Client SHALL capture GPS coordinates with an accuracy of 10 meters or better before submission.
2. WHEN a Reporter submits a Report, THE Mobile_Client SHALL require at least one photo attachment of minimum resolution 640×480 pixels.
3. WHEN a Reporter submits a Report, THE Platform SHALL upload the photo to IPFS and store the resulting content-addressed hash on-chain via the Reward_Contract.
4. THE Platform SHALL support the following litter category classifications: plastic waste, organic waste, hazardous waste, illegal dumping, water pollution, and air pollution.
5. WHEN a Report is submitted, THE API_Gateway SHALL assign the Report a unique identifier and return it to the Reporter within 5 seconds under normal network conditions.
6. WHILE the Mobile_Client has no internet connectivity, THE Mobile_Client SHALL queue Reports locally and submit them automatically when connectivity is restored.
7. IF a Reporter submits more than 20 Reports within a 1-hour window from the same GPS location (within a 50-meter radius), THEN THE Platform SHALL flag the account for Sybil review and suspend reward eligibility for that batch.
8. THE Platform SHALL allow a Reporter to add a free-text description of up to 500 characters to each Report.
9. WHEN a Report is successfully stored on-chain, THE Platform SHALL notify the Reporter via push notification or SMS within 60 seconds.

---

### Requirement 3: Report Verification

**User Story:** As a Verifier, I want to review submitted reports and confirm their authenticity, so that only genuine environmental data enters the Data_Feed and triggers rewards.

#### Acceptance Criteria

1. THE Platform SHALL assign each submitted Report to at least 3 independent Verifiers drawn from a pool of users with a Contribution_Score above a configurable minimum threshold.
2. WHEN a Verifier reviews a Report, THE Platform SHALL present the photo evidence, GPS coordinates, category, and description without revealing the Reporter's identity.
3. WHEN a majority of assigned Verifiers (at least 2 out of 3) mark a Report as valid, THE Verification_Oracle SHALL record the verification result on-chain and trigger the reward flow.
4. WHEN a majority of assigned Verifiers mark a Report as invalid, THE Verification_Oracle SHALL record the rejection on-chain and no reward SHALL be issued for that Report.
5. IF a Verifier does not respond to a verification request within 48 hours, THEN THE Platform SHALL reassign the request to another eligible Verifier.
6. THE Platform SHALL reward each Verifier who participates in a successful verification with a configurable fraction of the Reporter's reward, funded from the Fund_Pool.
7. WHEN a Verifier's accuracy rate (ratio of verdicts matching the majority) falls below 70% over a rolling 30-day window, THE Platform SHALL demote the Verifier to Reporter status.
8. THE Platform SHALL provide an automated image analysis service that pre-screens photos for litter content and flags implausible submissions before human Verifier assignment, reducing false positives by at least 30% compared to unfiltered submission.
9. WHERE an automated Verification_Oracle is configured, THE Platform SHALL allow it to auto-approve Reports with a confidence score above a configurable threshold without requiring human Verifier votes.

---

### Requirement 4: Micro-Reward Distribution

**User Story:** As a Reporter or Participant, I want to receive instant micro-rewards in XLM or custom Stellar tokens after my contribution is verified, so that I am incentivized to keep contributing.

#### Acceptance Criteria

1. WHEN a Report is verified as valid, THE Reward_Contract SHALL transfer the configured reward amount in Token to the Reporter's Wallet within 10 seconds of on-chain verification confirmation.
2. THE Reward_Contract SHALL support configurable reward tiers based on litter category severity, with higher-severity categories yielding proportionally larger rewards.
3. WHEN a Participant completes a clean-up task in a Clean-up Event, THE Reward_Contract SHALL transfer the configured participation reward to the Participant's Wallet within 10 seconds of task completion confirmation.
4. THE Reward_Contract SHALL enforce a daily reward cap per user, configurable by Admin, to prevent economic abuse.
5. IF the Fund_Pool balance falls below a configurable minimum reserve, THEN THE Reward_Contract SHALL suspend reward distributions and emit an on-chain alert event.
6. THE Reward_Contract SHALL emit a structured on-chain event for every reward transfer, including Reporter or Participant address, amount, Token type, Report or Event identifier, and timestamp.
7. THE Platform SHALL support reward distribution in XLM and in any Stellar-issued custom asset that has been whitelisted by Admin.
8. WHEN a user's Wallet has not been activated on the Stellar network, THE Reward_Contract SHALL use Stellar's fee-bump or sponsored transaction mechanism to cover the minimum account reserve, ensuring the user receives the reward without needing prior XLM.
9. THE Platform SHALL provide a reward history view in the Mobile_Client showing all past reward transactions with their on-chain transaction IDs.

---

### Requirement 5: Fund Pool Management

**User Story:** As an Admin or NGO donor, I want to deposit funds into the on-chain treasury and configure reward parameters, so that the reward economy remains sustainable and transparent.

#### Acceptance Criteria

1. THE Fund_Pool SHALL be implemented as a Soroban smart contract with a publicly readable balance accessible via Horizon.
2. WHEN an Admin or authorized donor deposits XLM or a whitelisted Token into the Fund_Pool, THE Fund_Pool contract SHALL record the deposit with the depositor's Stellar address, amount, and timestamp.
3. THE Fund_Pool contract SHALL enforce a multi-signature withdrawal policy requiring approval from at least 2 out of a configurable set of Admin signers for any non-reward withdrawal above a configurable threshold.
4. WHEN the Fund_Pool balance drops below 10% of its 30-day rolling average, THE Platform SHALL send automated alerts to all Admin accounts via email and push notification.
5. THE Platform SHALL expose a public dashboard showing Fund_Pool inflows, outflows, current balance, and projected runway at the current reward rate, updated in real time from on-chain data.
6. THE Fund_Pool contract SHALL support time-locked donations, where a donor specifies a release schedule and the contract releases funds automatically according to that schedule.
7. IF an unauthorized account attempts a withdrawal from the Fund_Pool, THEN THE Fund_Pool contract SHALL reject the transaction and emit a security alert event on-chain.

---

### Requirement 6: Community Clean-up Event Management

**User Story:** As an Organizer, I want to create and manage community clean-up events with defined locations, tasks, and reward budgets, so that citizens can coordinate and be rewarded for collective action.

#### Acceptance Criteria

1. WHEN an Organizer creates a Clean-up Event, THE Platform SHALL require a title, description, GPS bounding area, start date/time, end date/time, maximum Participant count, and a reward budget drawn from the Fund_Pool or a dedicated event escrow.
2. THE Platform SHALL display available Clean-up Events on an interactive map in the Mobile_Client, filtered by the user's current location within a configurable radius.
3. WHEN a Participant joins a Clean-up Event, THE Platform SHALL record the join action on-chain and reserve the Participant's reward allocation from the event escrow.
4. WHEN a Clean-up Event ends, THE Verification_Oracle SHALL require Organizer confirmation and photo evidence of the cleaned area before releasing Participant rewards from escrow.
5. IF a Clean-up Event is cancelled by the Organizer before it starts, THEN THE Platform SHALL return all reserved reward allocations to the Fund_Pool within 60 seconds.
6. THE Platform SHALL allow Organizers to define sub-tasks within a Clean-up Event (e.g., collect plastic, photograph before/after), each with an individual reward allocation.
7. WHEN a Participant completes a sub-task, THE Platform SHALL require the Participant to submit photo evidence, which is subject to the same verification flow as a standalone Report.
8. THE Platform SHALL limit each Organizer to a maximum of 5 active Clean-up Events simultaneously, configurable by Admin.
9. WHEN a Clean-up Event reaches its maximum Participant count, THE Platform SHALL close registration and display the event as full in the Mobile_Client.

---

### Requirement 7: On-Chain Environmental Data Feed

**User Story:** As a government agency or NGO, I want to access verified, tamper-proof environmental data from the platform, so that I can make evidence-based policy decisions and unlock donor funding.

#### Acceptance Criteria

1. THE Platform SHALL publish all verified Reports and completed Clean-up Events to a structured on-chain Data_Feed accessible via a public Soroban contract read interface and a REST API endpoint.
2. THE Data_Feed SHALL include for each verified Report: unique identifier, GPS coordinates, litter category, verification timestamp, IPFS photo hash, and anonymized Reporter identifier.
3. THE Data_Feed SHALL include for each completed Clean-up Event: unique identifier, GPS bounding area, start and end timestamps, Participant count, total waste category breakdown, and IPFS before/after photo hashes.
4. THE Platform SHALL provide a Data_Feed export in GeoJSON and CSV formats via the API_Gateway, with filtering by date range, geographic bounding box, and litter category.
5. WHEN a government or NGO registers as a Data_Feed consumer, THE Platform SHALL issue an API key with configurable rate limits and data access scopes.
6. THE Data_Feed SHALL be cryptographically signed by the Verification_Oracle's Stellar keypair, allowing consumers to verify data integrity without trusting the API_Gateway.
7. THE Platform SHALL maintain a 99.5% uptime SLA for the Data_Feed REST API endpoint, measured on a rolling 30-day basis.
8. WHERE a Carbon_Credit_Registry integration is configured, THE Platform SHALL format and transmit verified clean-up data to the registry's API in the registry's required schema within 24 hours of event completion.

---

### Requirement 8: Leaderboard and Gamification

**User Story:** As a Reporter or Participant, I want to see my ranking and achievements on a public leaderboard, so that I am motivated to contribute more.

#### Acceptance Criteria

1. THE Platform SHALL maintain a Leaderboard ranking users by Contribution_Score, updated within 60 seconds of a verified Report or completed Clean-up Event.
2. THE Contribution_Score SHALL be calculated as a weighted sum of: verified Reports submitted (weight configurable by Admin), clean-up tasks completed (weight configurable by Admin), and verification accuracy for Verifiers (weight configurable by Admin).
3. THE Platform SHALL display the Leaderboard in the Mobile_Client with global, regional (country/city), and event-specific views.
4. THE Platform SHALL issue on-chain achievement badges as Stellar NFT-equivalent assets (non-transferable Stellar tokens) for milestones such as first verified Report, 10 verified Reports, first clean-up event, and top 10 regional ranking.
5. WHEN a user earns a badge, THE Platform SHALL notify the user via push notification and record the badge issuance on-chain.
6. THE Platform SHALL allow users to share their Leaderboard rank and badge collection via a public profile URL.

---

### Requirement 9: Mobile-First User Interface

**User Story:** As a citizen in a low-bandwidth environment, I want a fast, accessible mobile interface, so that I can use the platform on an entry-level smartphone with limited data.

#### Acceptance Criteria

1. THE Mobile_Client SHALL achieve a Lighthouse performance score of 80 or above on a simulated 3G network connection.
2. THE Mobile_Client SHALL function as a Progressive Web App (PWA) installable on Android and iOS without requiring an app store download.
3. THE Mobile_Client SHALL support offline Report queuing as specified in Requirement 2, Criterion 6.
4. THE Mobile_Client SHALL render all primary user flows (report submission, event discovery, reward history, leaderboard) within 3 seconds on a 3G connection after initial load.
5. THE Mobile_Client SHALL support English, French, Swahili, and Arabic as initial interface languages, with a localization framework that allows community-contributed translations.
6. THE Mobile_Client SHALL comply with WCAG 2.1 Level AA contrast and navigation requirements.
7. THE Mobile_Client SHALL compress photo attachments to a maximum of 500 KB before upload while maintaining sufficient quality for litter identification.
8. WHEN the Mobile_Client detects a network transition from offline to online, THE Mobile_Client SHALL automatically attempt to submit all queued Reports without requiring user action.

---

### Requirement 10: Stellar and Soroban Smart Contract Architecture

**User Story:** As a developer or auditor, I want the platform's reward and fund management logic to be implemented in auditable Soroban smart contracts, so that all financial flows are transparent and tamper-proof.

#### Acceptance Criteria

1. THE Platform SHALL implement the Reward_Contract, Fund_Pool contract, and Verification_Oracle contract as separate, independently deployable Soroban contracts.
2. THE Reward_Contract SHALL expose a public read interface returning the total rewards distributed, current reward rates per category, and Fund_Pool address.
3. THE Platform SHALL use Stellar's built-in transaction fee mechanism, targeting a maximum transaction fee of 0.01 XLM per reward distribution under normal network load.
4. THE Platform SHALL implement contract upgrade paths using Soroban's contract upgrade mechanism, requiring multi-signature Admin approval before any upgrade is applied.
5. WHEN a Soroban contract is deployed or upgraded, THE Platform SHALL publish the contract WASM hash and deployment transaction ID in the public documentation and on-chain metadata.
6. THE Platform SHALL include a comprehensive test suite for all Soroban contracts with a minimum of 90% line coverage, using the Soroban SDK test framework.
7. THE Platform SHALL undergo a third-party security audit of all Soroban contracts before mainnet deployment, and the audit report SHALL be published in the open-source repository.
8. THE Platform SHALL implement circuit-breaker logic in the Reward_Contract that allows an Admin multi-sig to pause all reward distributions within a single transaction in the event of a detected exploit.

---

### Requirement 11: Anchor and Mobile-Money Integration

**User Story:** As a mobile-money user in Africa, I want to withdraw my earned tokens to my mobile-money account (e.g., M-Pesa, MTN MoMo), so that I can access real-world value from my contributions.

#### Acceptance Criteria

1. THE Platform SHALL integrate with at least one SEP-24 compliant Stellar Anchor that supports mobile-money withdrawal for the target launch markets.
2. WHEN a user initiates a withdrawal to a mobile-money account, THE Platform SHALL redirect the user to the Anchor's SEP-24 interactive flow within the Mobile_Client's in-app browser.
3. THE Platform SHALL display the estimated withdrawal fee and exchange rate to the user before the user confirms the withdrawal.
4. WHEN a withdrawal transaction is submitted to the Anchor, THE Platform SHALL track the transaction status via the Anchor's SEP-24 status endpoint and notify the user of completion or failure within 5 minutes.
5. IF a withdrawal fails at the Anchor level, THEN THE Platform SHALL return the tokens to the user's Wallet and notify the user with a descriptive error message within 60 seconds of failure confirmation.
6. THE Platform SHALL support a minimum withdrawal amount configurable by Admin to prevent uneconomical micro-withdrawals that exceed Anchor fees.

---

### Requirement 12: Governance and Administration

**User Story:** As an Admin, I want on-chain governance tools to configure platform parameters and manage the ecosystem, so that the platform can evolve transparently without centralized control.

#### Acceptance Criteria

1. THE Platform SHALL implement a governance contract on Soroban that allows token-weighted voting on parameter changes, including reward rates, verification thresholds, and Fund_Pool policies.
2. WHEN a governance proposal is submitted, THE Platform SHALL enforce a minimum voting period of 72 hours before the proposal can be executed.
3. THE Platform SHALL require a minimum quorum of 10% of circulating governance token supply for a vote to be valid.
4. WHEN a governance vote passes, THE Platform SHALL execute the approved parameter change automatically via the governance contract without requiring manual Admin intervention.
5. THE Platform SHALL maintain an immutable on-chain log of all governance proposals, votes, and outcomes accessible via the Data_Feed API.
6. THE Admin SHALL be able to configure the following parameters without a governance vote, subject to multi-signature approval: daily reward caps, Sybil detection thresholds, API rate limits, and KYC thresholds.
7. IF a governance proposal would reduce the Fund_Pool minimum reserve below a safety floor defined at contract deployment, THEN THE governance contract SHALL reject the proposal automatically.

---

### Requirement 13: Security and Anti-Abuse

**User Story:** As a platform stakeholder, I want robust anti-abuse mechanisms, so that the reward economy is not exploited by bots or coordinated Sybil attacks.

#### Acceptance Criteria

1. THE Platform SHALL implement rate limiting on the API_Gateway, rejecting requests exceeding 60 per minute per authenticated user with an HTTP 429 response.
2. THE Platform SHALL use device fingerprinting in the Mobile_Client to detect multiple accounts operating from the same device and flag them for Admin review.
3. WHEN a Report's GPS coordinates are identical to those of another Report submitted by the same user within the preceding 24 hours, THE Platform SHALL require the user to confirm the location is genuinely the same site before submission proceeds.
4. THE Platform SHALL integrate a CAPTCHA or proof-of-work challenge for new accounts during the first 7 days of activity to deter automated account creation.
5. THE Reward_Contract SHALL enforce idempotency on reward distributions: a given Report or clean-up task identifier SHALL trigger at most one reward transfer, regardless of the number of times the distribution function is called.
6. THE Platform SHALL log all failed authentication attempts and lock an account for 15 minutes after 5 consecutive failed login attempts within a 10-minute window.
7. THE Platform SHALL conduct automated dependency vulnerability scanning on every code commit and block merges that introduce critical or high-severity CVEs.

---

### Requirement 14: Open-Source and Developer Ecosystem

**User Story:** As an open-source contributor or third-party developer, I want well-documented APIs and contribution guidelines, so that I can extend the platform and integrate it with other systems.

#### Acceptance Criteria

1. THE Platform SHALL publish all source code under the MIT license in a public version-controlled repository.
2. THE Platform SHALL provide OpenAPI 3.0 specification documents for all API_Gateway endpoints, kept in sync with the implementation via automated CI checks.
3. THE Platform SHALL provide a local development environment setup using Docker Compose that starts all required services (API_Gateway, database, Stellar testnet node or Horizon proxy) with a single command.
4. THE Platform SHALL maintain a public changelog following the Keep a Changelog format, updated with every release.
5. WHEN a new Soroban contract version is deployed to testnet, THE Platform SHALL publish the contract address and ABI in the repository's contract registry file within 24 hours of deployment.
6. THE Platform SHALL include a CONTRIBUTING.md file defining code style, branch naming, pull request, and review standards aligned with Stellar Wave contribution cycle requirements.

---

### Requirement 15: Analytics and Reporting Dashboard

**User Story:** As an NGO program manager or government official, I want an analytics dashboard showing environmental impact metrics, so that I can report outcomes to donors and policymakers.

#### Acceptance Criteria

1. THE Platform SHALL provide a web-based analytics dashboard accessible without authentication, displaying aggregate environmental impact metrics derived from the Data_Feed.
2. THE dashboard SHALL display the following metrics updated at least every 5 minutes: total verified Reports by category, total clean-up events completed, total estimated waste collected (kg, where reported), total unique contributors, and total rewards distributed.
3. THE dashboard SHALL render an interactive heatmap of verified Reports and clean-up events, filterable by date range, country, and litter category.
4. THE Platform SHALL allow authenticated NGO or government users to generate and download PDF impact reports for a specified date range and geographic scope.
5. WHEN a PDF impact report is generated, THE Platform SHALL include a cryptographic proof linking the report data to the on-chain Data_Feed, allowing independent verification.
6. THE dashboard SHALL display Fund_Pool balance and reward distribution trends over time, sourced directly from on-chain data via Horizon.
