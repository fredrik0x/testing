# Ethereum Access Layer Personas

## Access Paths

Ethereum's protocol layer creates credible neutrality.

The issue is that personas does not interact with Ethereum directly. Today, most users interact through:

```text
device
→ OS
→ network
→ browser/app
→ frontend
→ wallet
→ RPC
→ mempool
→ execution
```

In the future, it is likely this will shift more towards:
```text
device
→ OS
→ network
→ LLM / agent
→ wallet policy engine / signer
→ RPC / bundler / paymaster
→ mempool
→ execution
```

## Personas

1. [Cypherpunk sovereign user](#cypherpunk-sovereign-user)
2. [High-risk journalist / human-rights user](#high-risk-journalist--human-rights-user)
3. [Civil-society / humanitarian operator](#civil-society--humanitarian-operator)
4. [Non-financial issuer / operator](#non-financial-issuer--operator)
5. [Non-financial participant / verifier](#non-financial-participant--verifier)
6. [Regulated institution / bank / DAT](#regulated-institution--bank--dat)
7. [Dapp / access-layer developer](#dapp--access-layer-developer)
8. [DeFi power user / onchain trader](#defi-power-user--onchain-trader)
9. [Everyday financial-access user](#everyday-financial-access-user)
10. [AI-delegating user](#ai-delegating-user)
11. [Home validator / solo staker](#home-validator--solo-staker)

## Variants covered inside personas

- Western journalist
- NGO / open-source foundation worker
- Humanitarian aid operator
- Institutional ETH holder
- Bank
- Corporate treasury
- Unbanked user
- Small merchant
- Global freelancer
- DAO contributor


## Cypherpunk sovereign user

This user wants maximum self-sovereignty. They assume states, ISPs, exchanges, app stores, RPCs, analytics firms, hosted frontends, and cloud providers can become adversarial.

Ethereum gives this user a neutral execution and settlement layer that does not require permission from banks, states, payment processors, cloud providers, app stores, or custodians.


### Access stack

| Layer | Likely setup |
|---|---|
| Computer | ThinkPad, System76, Framework, custom desktop |
| Desktop OS | Qubes OS, Tails, Debian, Whonix, OpenBSD |
| Mobile | Pixel |
| Mobile OS | GrapheneOS |
| Network | Tor, Tor bridges, VPN, multiple ISPs |
| Browser | Tor Browser |
| Wallet | Hardware wallet, air-gapped signer, multisig |
| RPC/node | Own Ethereum node, light client, fallback RPCs, local inference model |
| Frontend | Local frontend, static frontend, IPFS, reproducible builds |
| Recovery | Metal backups, multisigs, geographically separated shares |


### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 5 |
| Open source | 5 |
| Privacy | 5 |
| Security | 5 |


### Cores

| Verb | Requirement |
|---|---|
| Read | Private, independent state access |
| Write | Censorship-resistant transaction propagation |
| Prove | Minimal-disclosure claims |
| Delegate | Narrow, revocable delegation only |
| Exit | Full portability across wallets, nodes, frontends, networks |


### Hidden trust assumptions

- Hosted frontends are authentic and available.
- RPCs do not observe, censor, or lie.
- Token metadata is authentic.
- L2 sequencers include transactions.
- Bridge frontends and message relayers remain available.
- Simulation APIs do not mislead the user.
- AI assistants do not leak wallet state or route through censorable paths.


### Access Layer failure

Even if the user runs their own node, they may still depend on compromised dapp UIs, offchain metadata, L2 sequencer APIs, bridge frontends, or simulation services.


### Access Layer asks

- CROPS wallet with Tor-native support.
- Verifiable frontends.
- Verifiable RPC.
- Private reads.
- Encrypted/private mempool options.
- Metadata verification.
- Plausible-deniability wallet modes.
- Transaction construction that can be independently verified.
- Local-first dapp interfaces.
- Strong account and wallet portability.


## High-risk journalist / human-rights user

A journalist, activist, researcher, human-rights lawyer, or dissident investigates state violence, corruption, war crimes, election fraud, sanctions abuse, or institutional wrongdoing. They may face surveillance, banking censorship, device seizure, border search, source exposure, and physical risk.

Ethereum can provide funding, emergency savings, censorship-resistant payments, source payments, publication provenance, and publishing resilience when local banks and media infrastructure are compromised.

This persona also covers a journalist in a western country, where the physical threat model may be lower but source protection, donor privacy, legal resilience, and public provenance still matter.


### Access stack

| Layer | Likely setup |
|---|---|
| Computer | Cheap laptop, second-hand laptop, MacBook, or secure laptop |
| Desktop OS | Tails, Ubuntu, Windows, Qubes if advanced |
| Mobile | Android phone, ideally GrapheneOS if available |
| Network | Censored mobile ISP, public Wi-Fi, Tor bridges, VPN |
| Browser | Tor Browser, Firefox |
| Wallet | Mobile wallet, hidden wallet, emergency wallet, hardware wallet for larger funds |
| RPC | Default RPC unless wallet supports alternatives |
| Frontend | Donation page, publishing page, wallet app, stablecoin app |
| Recovery | Memorized backup, trusted foreign contact, split recovery |


### Cores

| Verb | Requirement |
|---|---|
| Read | Check funds without revealing IP, location, or wallet graph |
| Write | Receive and move funds even under censorship |
| Prove | Prove authorship, publication, or eligibility without revealing legal identity |
| Delegate | Allow emergency recovery without surrendering funds |
| Exit | Recover if phone, wallet, ISP, app store, or country becomes hostile |


### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 5 |
| Open source | 4 |
| Privacy | 5 |
| Security | 5 |


### Hidden trust assumptions

- Wallet does not leak metadata.
- RPC does not link IP to address.
- Donation frontend is not compromised.
- Wallet notifications do not expose activity.
- Public address reuse does not expose donors/sources.
- Transaction history does not reveal sources.
- Hosted publishing/donation infrastructure remains available.
- Recovery helpers cannot steal funds.


### Access Layer failure

The user receives funds but exposes donors, sources, location, travel, subscriptions, legal-defense funding, or escape routes through RPC logs, public address reuse, notifications, exchange links, browser metadata, or device seizure.


### Access Layer asks

- Journalist-safe wallet mode.
- No-notification / stealth mode.
- Decoy wallet.
- Duress mode.
- Private balance checks.
- Tor-native transaction submission.
- Donation privacy.
- Address rotation.
- Source-safe payment playbooks.
- Signed donation and publishing frontends.
- Emergency recovery with hidden guardian relationships.
- Plausible-deniability tooling.
- Wallet identity separation.


## Civil-society / humanitarian operator

An NGO, civil-liberties group, open-source foundation, humanitarian organization, or public-goods fund receives donations, sends grants, distributes aid, and protects vulnerable recipients.

Ethereum enables global grants, public-goods funding, transparent treasury management, direct aid distribution, reduced intermediary leakage, and permissionless coordination.

This persona covers both NGO / open-source foundation workers and humanitarian aid operators.


### Access stack

| Layer | Likely setup |
|---|---|
| Computer | MacBook, ThinkPad, managed NGO laptops |
| OS | macOS, Ubuntu, Arch, Qubes for high-risk roles |
| Mobile | iPhone or Android; Android devices for field teams |
| Network | Office ISP, corporate VPN, mobile networks, Starlink, VPN |
| Browser | Chrome, Firefox, Tor Browser for high-risk work |
| Wallet | Safe multisig, hardware signers, smart accounts, voucher wallets |
| RPC | Public RPC, managed RPC with fallback, sometimes own node |
| Frontend | Safe UI, grant dashboard, aid dashboard, merchant redemption app |
| Data | Indexers, accounting exports, grant databases |
| Identity | Minimal identity, selective disclosure |
| Assets | Stablecoins, vouchers, tokenized aid credits |


### Cores

| Verb | Requirement |
|---|---|
| Read | Monitor treasury, grants, and aid delivery without exposing recipients |
| Write | Send grants or aid globally despite banking failure |
| Prove | Prove fund usage, eligibility, delivery, or milestones privately |
| Delegate | Let staff or field workers act within limits |
| Exit | Rotate signers, migrate treasury, change frontends/RPCs, continue if vendors fail |


### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 5 |
| Open source | 5 |
| Privacy | 5 |
| Security | 5 |


### Hidden trust assumptions

- Frontend is authentic.
- RPC is available and uncensored.
- Accounting/indexer data is correct.
- Public treasury flows do not endanger grantees or recipients.
- Signers understand transactions.
- Field devices are secure.
- Eligibility proofs do not expose identity.
- Merchant redemption does not leak recipient location.
- Aid frontend remains available.


### Access Layer failure

The organization may protect its treasury but expose grantees, field workers, recipients, or local merchants.

A transparent aid system can become a public map of vulnerable recipients.


### Access Layer asks

- Sender/receiver privacy.
- Privacy-preserving aid distribution.
- Selective-disclosure eligibility.
- Verifiable frontends.
- Clear-signing for multisig actions.
- Staff and field-worker spending limits.
- Public transparency with private recipients.
- Recipient protection threat models.
- Shared-device-safe wallets.
- Low-bandwidth modes.
- Merchant privacy.
- Humanitarian recovery standards.
- Plausible-deniability flows.


## Non-financial issuer / operator

A sophisticated actor wants to run or issue something onchain where the main value is not financial transfer.

Examples:

- DAO running an onchain vote.
- Cooperative running a member vote.
- Local government running a public consultation.
- Open-source project publishing onchain version history.
- Maintainer publishing release attestations.
- Certificate authority publishing revocations.
- University issuing credentials.
- Standards body publishing membership or voting eligibility.

Ethereum provides a neutral public record, tamper resistance, global verifiability, censorship resistance, durable audit trails, and open infrastructure.

Non-financial use cases often have two sides:

1. A sophisticated issuer/operator.
2. Participants/verifiers who may interact with Ethereum only once.


### Access stack

| Layer | Likely setup |
|---|---|
| Computer | Managed laptop or developer workstation |
| OS | macOS, Linux, Windows |
| Wallet | Safe multisig, hardware wallet, smart account |
| RPC/node | Own node, managed RPC, fallback RPC |
| Frontend | Voting UI, revocation UI, version-control UI, attestation UI |
| Data | Indexers, membership lists, attestations, proofs |
| Proving | ZK membership / eligibility proofs |
| Sponsorship | Paymaster or gas sponsor |
| Recovery | Admin key rotation, multisig recovery, exit process |


### Cores

| Verb | Requirement |
|---|---|
| Read | Verify system state and participation |
| Write | Publish votes, revocations, releases, attestations, or registries |
| Prove | Verify eligibility without exposing unnecessary data |
| Delegate | Delegate admin rights safely |
| Exit | Participants can verify or participate if the operator frontend disappears |


### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 5 |
| Open source | 5 |
| Privacy | 4 |
| Security | 5 |


### Hidden trust assumptions

- Operator frontend is authentic.
- Vote, certificate, or version-control UI is not compromised.
- Membership proofs are correct.
- Sponsor cannot selectively include users.
- Indexer does not hide votes, revocations, releases, or attestations.
- Participants can verify results independently.
- Admin keys cannot alter outcomes after the fact.
- The contract state is readable without trusting the operator.


### Access Layer failure

The operator runs a "decentralized" vote, revocation registry, release system, or attestation system, but users still depend on one frontend, one sponsor, one RPC, one indexer, or one admin.


### Access Layer asks

- Signed/verifiable frontends.
- Public templates for onchain voting.
- Public templates for certificate revocation.
- Public templates for version and release attestations.
- Verifiable membership systems.
- ZK eligibility proofs.
- Non-discretionary gas sponsorship.
- Verifiable indexers.
- Simple audit views.
- Emergency frontend and RPC fallback.
- Operator playbooks for non-financial Ethereum use cases.


## Non-financial participant / verifier

This person is not an Ethereum user. They are using Ethereum because an institution, DAO, cooperative, government, project, or standard chose Ethereum as the public verification layer.

This may be their first and only Ethereum interaction.

Examples:

- DAO member voting once.
- Citizen voting in a local consultation.
- Cooperative member voting on a proposal.
- Employee checking credential validity.
- Browser or OS checking certificate revocation.
- Developer verifying package release provenance.
- User checking whether a certificate, credential, software release, or vote has been revoked or modified.

Ethereum provides a public verification layer that can outlive the operator and resist tampering.


### Access stack

| Layer | Likely setup |
|---|---|
| Device | Mobile phone or ordinary laptop |
| OS | iOS, Android, macOS, Windows |
| Browser | Normal browser, no extension |
| Wallet | None, embedded wallet, passkey wallet, one-time smart account |
| ETH balance | Usually zero |
| RPC | Hidden behind app/frontend |
| Read client | Needs proof-carrying UI or embedded light-client verification |
| Sponsorship | Gas paid automatically by rules, not by operator discretion |
| Proving | ZK proof of membership/eligibility |
| Recovery | Usually not relevant, unless persistent membership account exists |


### Cores

| Verb | Requirement |
|---|---|
| Read | Verify result, revocation, release, or vote without trusting the operator |
| Write | Vote or submit action without owning ETH |
| Prove | Prove membership or eligibility privately |
| Delegate | Rare; may delegate vote or signing authority |
| Exit | Verify or participate if the main UI is down or censored |


### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 5 |
| Open source | 4 |
| Privacy | 5 for voting; 3-4 for verification |
| Security | 5 |


### Hidden trust assumptions

- UI shows the real proposal, certificate, or release.
- Vote choices are not modified by the frontend.
- Membership proof does not reveal identity.
- Gas sponsorship is not discretionary.
- Operator cannot choose whose transactions get sponsored.
- Participant can verify the result without installing crypto tooling.
- The read path is not just a trusted hosted API.
- The wallet or passkey flow does not become a new lock-in.


### Access Layer failure

The participant cannot vote or verify unless the central operator provides a working website, pays gas for them, and tells them what the chain says. That reintroduces the operator as the trusted party.


### Access Layer asks

- Browser-native or embedded light-client verification.
- Proof-carrying onchain UIs.
- No-extension verification flows.
- Passkey or one-time smart accounts.
- Gas sponsorship based on ZK eligibility proofs.
- Private voting or privacy-preserving participation.
- Public fallback frontend.
- Simple receipts proving what was submitted.
- Verifiable result pages.
- Participant-safe UX for one-time Ethereum interactions.


### Non-discretionary sponsorship

For non-financial use cases, gas sponsorship must not depend on operator discretion.

Bad model:

```text
operator decides whose transactions to sponsor
```

Better model:

```text
anyone who proves eligibility gets sponsored automatically
```

Example rule:

```text
Sponsor transaction if:
- user proves membership in the eligible set,
- user has not already voted,
- transaction calls the approved voting contract,
- transaction stays within allowed gas limits.
```

The sponsor should not learn unnecessary identity information and should not be able to selectively include or exclude participants.


## Regulated institution / bank / DAT

A regulated or semi-regulated institution uses Ethereum for ETH exposure, custody, staking, tokenized deposits, stablecoin settlement, securities settlement, collateral movement, client wallet services, or treasury operations.

Ethereum provides neutral programmable settlement. For institutions, censorship resistance means settlement assurance and protection from single-jurisdiction capture.

This persona covers institutional ETH holders, DATs, ETF-like actors, banks, custodians, corporate treasury teams, and web3 startup treasury teams.


### Access stack

| Layer | Likely setup |
|---|---|
| Computer | Managed corporate laptops |
| OS | Windows/macOS enterprise |
| Network | Corporate VPN, private networks, secure datacenters, cloud VPC |
| Wallet | Custodian, MPC, HSM, multisig, policy engine |
| RPC/node | Own nodes, institutional node provider, private nodes |
| Frontend | Custody dashboard, staking dashboard, treasury dashboard, Safe |
| Data | Accounting systems, compliance tools, indexers, oracles |
| Privacy | Selective disclosure, ZK proofs, private ledgers |
| Recovery | Legal custody process, operational controls, dual approval, audit logs |


### Cores

| Verb | Requirement |
|---|---|
| Read | Independently verify holdings, settlement, reserves, staking, and client flows |
| Write | Move funds or settle transactions under strict policy |
| Prove | Prove reserves, custody, solvency, compliance, or accounting status |
| Delegate | Delegate custody, staking, finance, compliance, and treasury operations |
| Exit | Change custodian, staking provider, RPC, node provider, privacy system, or execution path |


### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 5 |
| Open source | 4 |
| Privacy | 5 |
| Security | 5 |


### Hidden trust assumptions

- Custodian remains solvent and honest.
- Node provider gives correct state.
- Staking provider does not centralize risk.
- Transaction path is not censored.
- Treasury moves are not leaked before execution.
- Dashboards and accounting tools are correct.
- Client flows are not publicly exposed.
- Compliance tools do not become surveillance defaults.
- Oracles/data feeds are correct.
- Vendors cannot lock the institution in.
- Settlement cannot be blocked by one jurisdiction.


### Access Layer failure

The institution holds or uses ETH but cannot independently verify, transact, stake, settle, or exit because operations depend on one custodian, one node provider, one dashboard, one staking provider, one compliance vendor, or one jurisdiction.

For banks specifically, client-facing Ethereum flows may be unacceptable if privacy, selective disclosure, and vendor exit are inadequate.


### Access Layer asks

- Institutional privacy libraries.
- Private read/write paths.
- Private transactions.
- Proof-of-reserves tooling.
- Multi-node verification.
- Signed operational frontends.
- Auditable account delegation.
- Vendor exit standards.
- Oracle/data integrity guarantees.
- Staking-provider risk dashboards.
- Clear-signing for institutional workflows.


## Dapp / access-layer developer

A developer builds Ethereum applications, wallets, SDKs, frontends, DeFi protocols, DAO tools, games, identity systems, account-abstraction tooling, or public-goods infrastructure.

Ethereum gives developers a shared open execution environment, composable contracts, public standards, and neutral settlement.


### Access stack

| Layer | Likely setup |
|---|---|
| Computer | MacBook Pro, Linux workstation |
| OS | macOS, Ubuntu, Arch Linux, NixOS |
| Browser | Brave, Chrome, Firefox |
| Wallets | MetaMask, Rabby, Safe, test wallets |
| Dev tools | Foundry, Hardhat, Anvil, viem, ethers, wagmi |
| RPC | Local Anvil, commercial RPCs, self-hosted nodes |
| Data | Subgraphs, custom indexers, explorer APIs |
| Frontend | Vercel, IPFS/static hosting, CDN |
| Metadata | Token lists, NFT metadata, chain config |
| Account abstraction | Bundlers, paymasters, session keys |
| AI | Coding assistants, code generation tools |


### Cores

| Verb | Requirement |
|---|---|
| Read | Reliable raw and indexed data |
| Write | Safe deployment and interaction flows |
| Prove | Integrate credentials, ZK proofs, attestations, and proof-carrying UIs |
| Delegate | Use account abstraction, session keys, agent permissions, and role-based control |
| Exit | Avoid vendor lock-in across RPC, wallet SDK, frontend, indexer, metadata, and account systems |


### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 4 |
| Open source | 5 |
| Privacy | 4 |
| Security | 5 |


### Hidden trust assumptions

- SDKs are safe.
- Frontend cannot be silently modified.
- Indexer data is correct.
- Chain config is authentic.
- Token metadata is authentic.
- Simulation results are correct.
- Wallet capability detection is reliable.
- AI-generated code is safe.
- Bundler/paymaster behavior is not censoring users.
- Users can still access the app if the main frontend disappears.


### Access Layer failure

The dapp is non-custodial at the contract layer but centralized at the frontend, RPC, indexer, metadata, simulation, and transaction construction layers.


## Access Layer asks

- CROPS-native developer "package".
    - Private-read libraries.
    - Verified RPC support.
    - Verifiable indexer integrations.
    - Signed frontend templates.
    - Reproducible frontend builds.
    - Clear-signing schemas.
    - Proof-carrying UI templates.
    - Non-discretionary gas sponsorship patterns.
- Onchain chain config registries.
- Token metadata verification.
- Local-first fallback mode.
- AA/bundler/paymaster conformance tests.
- AI-generated-code safety requirements.
- Threat-model templates.
- Integration guides and playbooks.


## DeFi power user / onchain trader

A user trades assets, provides liquidity, borrows, lends, manages collateral, uses perps, bridges assets, uses solvers/intents, and optimizes execution.

Ethereum gives this user open global financial markets without needing a broker, bank, or centralized exchange.


### Access stack

| Layer | Likely setup |
|---|---|
| Computer | High-end desktop or laptop |
| OS | Windows, macOS, Linux |
| Network | Fiber ISP, mobile backup, VPN sometimes |
| Browser | Chrome, Brave, Firefox |
| Wallet | Rabby, MetaMask, hardware wallet, Safe |
| RPC | Enterprise RPC, private RPC, MEV-protected route |
| Data | Indexers, portfolio trackers, price APIs |
| Execution | Aggregators, solvers, intents, private mempool |
| Frontend | DeFi apps, bridge UIs, analytics dashboards |
| External data | Oracles, price feeds, risk dashboards |


### Cores

| Verb | Requirement |
|---|---|
| Read | Monitor positions, prices, collateral, liquidation risk, bridge state |
| Write | Execute quickly and privately |
| Prove | Prove collateral or eligibility |
| Delegate | Use bots, limit orders, agents, session keys, and solvers |
| Exit | Withdraw, bridge, revoke approvals, close positions, change route |


### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 4 |
| Open source | 3 |
| Privacy | 5 |
| Security | 5 |


### Hidden trust assumptions

- Frontend constructs the right transaction.
- Simulation API is correct.
- Oracle is correct.
- Indexer is fresh.
- Private relay does not censor.
- Solver is honest or replaceable.
- RPC does not leak strategy.
- Transaction is not reordered, delayed, or sandwiched.
- Bridge or L2 exit path is usable.
- Price feed failure will not silently liquidate the user.


### Access Layer failure

The trader loses funds because the frontend, simulation, oracle, solver, indexer, bridge, L2 sequencer, or transaction path fails, not because the core protocol failed.


### Access Layer asks

- Private execution paths.
- Verifiable simulations through Transaction Assertions.
- Oracle risk labeling.
- MEV-aware transaction routing.
- Multi-RPC failover.
- Approval and delegation dashboards.
- Bridge and solver risk receipts.
- Position privacy.
- Local fallback for critical actions.


## Everyday financial-access user

A person or small business uses Ethereum because ordinary financial infrastructure is unavailable, expensive, unstable, discriminatory, or politically controlled.

Ethereum can provide stable money, remittances, online income, merchant payments, savings, and payment access without requiring a traditional bank account.

This persona covers unbanked users, underbanked users, small merchants, global freelancers, migrant workers, DAO contributors paid in stablecoins, and people living under high inflation or capital controls.


### Access stack

| Layer | Likely setup |
|---|---|
| Computer | Often none; sometimes basic Windows laptop |
| Mobile | Low/mid-range Android, iPhone for some users |
| OS | Android, iOS, Windows |
| Network | Prepaid mobile data, unstable Wi-Fi, local ISP |
| Browser | Chrome mobile, in-app browser |
| Wallet | Mobile wallet, embedded wallet, exchange wallet, Safe for larger merchants |
| RPC | Wallet default |
| Assets | Stablecoins, small ETH/gas balance |
| Metadata | Token lists, price APIs, chain config |
| Accounting | Spreadsheet, local POS, export tool for merchants |
| Recovery | Screenshots, cloud backups, trusted friend, weak seed handling |
| Off-ramp | P2P, local agent, exchange, merchant network |


### Core verbs

| Verb | Requirement |
|---|---|
| Read | Check balances, payments, invoices, and exchange rates cheaply and privately |
| Write | Send and receive low-cost payments |
| Prove | Prove payment, work, eligibility, invoice, or reputation |
| Delegate | Let trusted helpers or employees assist without full custody |
| Exit | Recover account and move funds if provider, wallet, exchange, or government fails |


### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 5 |
| Open source | 3 |
| Privacy | 4 |
| Security | 5 |


### Hidden trust assumptions

- Stablecoin is real.
- Token metadata is authentic.
- Chain config is safe.
- Wallet provider remains available.
- Recovery does not expose the account.
- Public balance does not create robbery/extortion risk.
- Off-ramp remains available.
- QR code is correct.
- Price feed is correct.
- Employee or helper access is limited.
- Public wallet does not reveal revenue, customers, suppliers, or payroll.


### Access Layer failure

The user is pushed into custodial apps because self-custody is too hard, recovery is unsafe, gas is confusing, and metadata is spoofable.

For merchants, a public address can expose revenue, customers, suppliers, payroll, and inventory cycles to criminals, competitors, or authorities.

For freelancers and DAO contributors, one public wallet can become a full dossier of income, votes, grants, politics, donations, spending, savings, and social graph.


## Access Layer asks

- Low-resource wallet profile.
- Stablecoin-native UX.
- Verified token lists.
- Safe network config.
- Gas sponsorship.
- Recoverable self-custody.
- Private balance display.
- Low-bandwidth mode.
- Local-language warnings.
- Non-custodial helper recovery.
- Merchant-safe wallet mode.
- Rotating receive addresses.
- Verified payment requests.
- Employee spending limits.
- Private invoice metadata.
- QR substitution protection.
- Accounting exports.
- Private payroll.
- Portable identity and contribution records.


## AI-delegating user

### Scenario

A user lets an AI assistant help with Ethereum actions: paying invoices, rebalancing assets, claiming rewards, bridging, voting, checking risk, handling transactions, or any other on-chain activity.

Ethereum can allow agents to act under enforceable user-owned rules rather than platform-controlled accounts.

## Access stack

| Layer | Likely setup |
|---|---|
| Device | Laptop or mobile |
| OS | macOS, Windows, iOS, Android |
| AI | External model, local model, wallet agent, browser agent |
| Wallet | Smart account, passkey wallet, hardware approval for high-risk actions |
| Delegation | Spending limits, time limits, contract limits, session keys |
| RPC | Agent-selected unless constrained |
| Policy layer | Wallet policy engine, user rules, allowlists, risk thresholds |
| Recovery | Human override, revocation, emergency lock |

## Cores

| Verb | Requirement |
|---|---|
| Read | AI can inspect state without over-leaking data |
| Write | AI can act only within explicit limits |
| Prove | AI can help create proofs without unnecessary disclosure |
| Delegate | User grants narrow, revocable authority |
| Exit | User can revoke AI and recover direct control |

## CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 4 |
| Open source | 4 |
| Privacy | 5 |
| Security | 5 |

## Hidden trust assumptions

- AI does not become custodian.
- AI does not leak wallet state to model providers.
- Agent cannot exceed permissions.
- Agent cannot be prompt-injected into malicious actions.
- User understands what authority was delegated.
- AI does not choose censorable or surveilled routing by default.
- Revocation works immediately.
- The wallet, not the LLM, is the authority.

## Access Layer failure

AI makes Ethereum easier to use but silently centralizes decision-making, routing, privacy, transaction construction, and custody to centralized LLM providers.

## Access Layer asks

- SKILLS.md files with CROPS guides for agents.
- Local/open model options.
- Wallet-native policy engine.
- AI wallet permission receipt.
- Human approval thresholds.
- Spending and contract limits.
- Time-limited session keys.
- Prompt-injection-resistant transaction flows.
- Transaction simulation before execution.
- Agent audit logs.
- Revocation dashboard.
- Strict separation between AI advice and signing authority.


## Home validator / solo staker

### Scenario

A technically capable user runs Ethereum validators from home to support decentralization and earn staking rewards.

Ethereum allows individuals to participate directly in consensus instead of relying only on professional staking providers.

### Access stack

| Layer | Likely setup |
|---|---|
| Hardware | NUC, mini-PC, server |
| OS | Ubuntu, Arch Linux |
| Network | Residential fiber, UPS, 4G/5G backup |
| Clients | Execution client + consensus client |
| Wallet | Cold withdrawal keys, validator signing keys |
| Monitoring | Grafana, Prometheus, alerts |
| Security | Firewall, SSH hardening, backups |


### Cores

| Verb | Requirement |
|---|---|
| Read | Independently verify chain state |
| Write | Attest and propose blocks |
| Prove | Prove validator performance and rewards |
| Delegate | Optionally delegate staking without losing sovereignty |
| Exit | Exit validator, rotate keys, switch clients |

## CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 5 |
| Open source | 5 |
| Privacy | 3 |
| Security | 5 |

### Hidden trust assumptions

- Client implementation is correct.
- Relay/builder path does not censor.
- Monitoring stack is accurate.
- Home network remains available.
- Validator keys are protected.
- Slashing protections are correct.

### Access Layer failure

Validation centralizes because solo staking is too operationally complex, too risky, or too dependent on professional/cloud infrastructure.

### Access Layer asks

- Easier home-staking setup.
- Better validator key management.
- Client-switching tools.
- Relay risk indicators.
- Censorship-resistance dashboards.
- Home-validator privacy improvements.
- Non-cloud monitoring.
- Safer slashing protection UX.
