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
→ LLM
→ RPC
→ mempool
→ execution
```

## Personas
[AI delegating user](#AI-delegating-user)
[Cypherpunk sovereign user](#Cypherpunk-sovereign-user)
[High-risk journalist / human-rights user](#High-risk-journalist--human-rights-user)
[Civil-society / humanitarian operator](#Civil-society--humanitarian-operator)
[Non-financial issuer / operator](#Non-financial-issuer--operator)
[Non-financial participant / verifier](#Non-financial-participant--verifier)
[Regulated institution / bank / DAT](#Regulated-institution--bank--DAT)
[Dapp / access-layer developer](#Dapp--access-layer-developer)
[DeFi power user / onchain trader](#DeFi-power-user--onchain-trader)
[Everyday financial-access user](#Everyday-financial-access-user)
[Home validator / solo staker](#Home-validator--solo-staker)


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

- Local node or light client verifies state instead of trusting external RPC.
- Frontends are reproducible, signed, locally hosted, or otherwise verifiable.
- Token metadata and chain configuration are verified, not blindly trusted.
- Private reads do not leak wallet graph or IP address.
- Transaction construction can be independently checked.
- L2, bridge, and sequencer assumptions are understood before funds are moved there.
- AI tools, if used, run locally and never become signing authority.

### Access Layer failure

Even if the user runs their own node, CROPS can still fail through compromised dapp UIs, spoofed metadata, bridge frontends, L2 sequencer APIs, hosted simulation services, or unsafe wallet signing flows.

### Asks

- CROPS wallet with Tor-native support.
- Verifiable frontends.
- Verifiable RPC.
- Private reads.
- Encrypted/private mempool options.
- Metadata verification.
- Plausible-deniability wallet modes.
- Transaction construction that can be independently verified.
- Local-first dapp interfaces.
- Strong account portability and credible exits.


## High-risk journalist / human-rights user

A journalist, activist, researcher, human-rights lawyer, or dissident investigates state violence, corruption, war crimes, election fraud, sanctions abuse, or institutional wrongdoing. They may face surveillance, banking censorship, device seizure, border search, source exposure, and physical risk.

Ethereum can provide funding, emergency savings, censorship-resistant payments, source payments, document timestamping, provenance tools, public-interest grants, and censorship-resistant publication infrastructure when local banks, media infrastructure, or publishing platforms are compromised.

This includes journalists in oppressed countries and journalists in western countries. The physical risk may differ, but both need source protection, donor privacy, legal resilience, and public provenance.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | Cheap laptop, second-hand laptop, MacBook, Windows laptop, or Linux laptop |
| Desktop OS | Tails, Ubuntu, Windows, Qubes if advanced, macOS |
| Mobile | Android phone, ideally GrapheneOS if available, or iPhone |
| Network | Censored mobile ISP, public Wi-Fi, newsroom network, home ISP, Tor bridges, VPN |
| Browser | Tor Browser, Firefox, Chrome |
| Wallet | Mobile wallet, hidden wallet, emergency wallet, hardware wallet, donation wallet |
| RPC | Default RPC, ideally private RPC or Tor-compatible route |
| Frontend | Donation page, wallet app, stablecoin app, publishing/provenance page |
| Recovery | Memorized backup, trusted foreign contact, split recovery, newsroom process |

### Cores

| Verb | Requirement |
|---|---|
| Read | Check funds without revealing IP, location, or wallet graph |
| Write | Receive and move funds even under censorship |
| Prove | Prove authorship, timestamp documents, or prove eligibility without revealing legal identity |
| Delegate | Allow emergency recovery or newsroom finance/legal support without surrendering funds |
| Exit | Recover if phone, wallet, ISP, app store, country, or publication infrastructure becomes hostile |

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
- Recovery helpers cannot steal funds.
- Token metadata and stablecoin identity are authentic.
- Publishing/provenance tools do not expose sources.
- Donation, grant, or legal-defense pages can be migrated if pressured or censored.

### Access Layer failure

The journalist receives funds but exposes their donors, sources, location, travel, subscriptions, legal-defense funding, or escape route through RPC logs, public address reuse, notifications, exchange links, browser metadata, or device seizure.

### Access Layer asks

- Wallets
    - No-notification / stealth mode.
    - Decoy wallet.
    - Duress mode.
    - Privacy.
    - Address rotation.
    - Private reads.
    - Tor-native transaction submission.
- Source-safe payment playbooks.
- Signed donation and publishing frontends.
- Wallet identity separation.
- Private donor flows.
- Provenance tools with selective disclosure.
- Plausible-deniability tooling.


## Civil-society / humanitarian operator

An NGO, civil-liberties group, open-source foundation, humanitarian organization, or public-goods fund receives donations, sends grants, distributes aid, and protects vulnerable recipients.

Ethereum enables global grants, public-goods funding, transparent treasury management, direct aid distribution, reduced intermediary leakage, and permissionless coordination.

This includes NGO / open-source foundation workers and humanitarian aid operators.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | MacBook, ThinkPad, managed NGO laptops |
| OS | macOS, Ubuntu, Arch, Qubes |
| Mobile | iPhone or Android; Android devices for field teams |
| Network | Office ISP, corporate VPN, mobile networks, starlink, VPN |
| Browser | Chrome, Firefox |
| Wallet | Safe multisig, hardware signers, smart accounts, voucher wallets, custodial-lite wallets |
| RPC | Public RPC, managed RPC with fallback, sometimes own node |
| Frontend | Safe UI, grant dashboard, DAO tools, aid dashboard, merchant redemption app |
| Data | Indexers, accounting exports, grant databases |
| Identity | Minimal identity, selective disclosure |
| Assets | Stablecoins, vouchers, tokenized aid credits |

### Cores

| Verb | Requirement |
|---|---|
| Read | Monitor treasury, grants, and aid delivery without exposing recipients |
| Write | Send grants or aid globally despite banking failure |
| Prove | Prove fund usage, grant milestones, eligibility, and delivery privately |
| Delegate | Let staff, signers, or field workers act within limits |
| Exit | Rotate signers, migrate treasury, change frontends/RPCs, continue if vendor, government, or network blocks access |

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
- Public treasury flows do not endanger grantees.
- Signers understand transactions.
- Grant dashboards do not expose vulnerable recipients.
- Donations, grants, and public reporting do not collapse recipient privacy.
- Alternative frontends and RPCs exist if the main provider disappears.
- Recipient wallets are not public target lists.
- Eligibility proofs do not expose identity.
- Field devices are secure.
- Merchant redemption does not leak recipient location.
- Aid frontend remains available.
- Gas sponsorship cannot selectively exclude eligible recipients.
- Recipients can recover access despite lost phones, displacement, or shared devices.

### Access Layer failure

The organization may experience compromised frontends or expose recipients through public grant or aid flows.

A transparent aid system can become a public map of vulnerable recipients.

### Access Layer asks

- Sender/Receiver privacy.
- Verifiable frontends.
- Clear-signing for multisig actions.
- Public transparency with private recipients.
- Recipient-risk threat models.
- Private grant disbursement patterns.
- Privacy-preserving aid distribution.
- Plausible deniability.
- Selective-disclosure eligibility.
- Shared-device-safe wallets.
- Non-discretionary sponsorship for eligible recipients.
- Low-bandwidth modes.


## Non-financial issuer / operator

A sophisticated actor wants to run or issue something onchain where the primary purpose is not financial transfer.

Examples include a DAO running an onchain vote, a cooperative running a member vote, a local government running a public consultation, an open-source project publishing onchain version history, a maintainer publishing release attestations, a certificate authority publishing revocations, a university issuing credentials, or a standards body publishing voting eligibility.

Ethereum gives this actor a neutral public record, tamper resistance, global verifiability, censorship resistance, durable audit trails, and open infrastructure.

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
| Read | Operator verifies system state and participation |
| Write | Operator publishes votes, revocations, releases, attestations, or registries |
| Prove | Operator verifies eligibility without exposing unnecessary data |
| Delegate | Operator delegates admin rights safely |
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

The operator runs a “decentralized” vote, revocation registry, release system, or attestation system, but users still depend on one frontend, one sponsor, one RPC, one indexer, or one admin.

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


## Non-financial participant / verifier

This person is not necessarily an Ethereum user. They are using Ethereum because an institution, DAO, cooperative, government, project, or standard chose Ethereum as the public verification layer.

This may be their first and only Ethereum interaction.

Examples include a DAO member voting once, a citizen voting in a local consultation, a cooperative member voting on a proposal, an employee checking credential validity, a browser or OS checking certificate revocation, a developer verifying package release provenance, or a user checking whether a certificate, credential, software release, or vote has been revoked or modified.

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

### Non-discretionary sponsorship

For non-financial use cases, sponsorship should not depend on the operator choosing whose transactions to pay for.

Bad model:

```text
operator decides whose transactions to sponsor
```

Better model:

```text
anyone who proves eligibility gets sponsored automatically
```

Example:

```text
Sponsor transaction if:
- user proves membership in the eligible set,
- user has not already voted,
- transaction calls the approved voting contract,
- transaction stays within allowed gas limits.
```


## Regulated institution / bank / DAT

A regulated or semi-regulated institution uses Ethereum for ETH exposure, custody, staking, tokenized deposits, stablecoin settlement, securities settlement, collateral movement, client wallet services, or treasury operations.

Ethereum is a neutral global settlement and asset layer. For institutions, censorship resistance means settlement assurance and protection from single-jurisdiction capture.

This includes institutional ETH holders, DATs, ETF-like actors, banks, corporate treasury teams, custodians, and web3 startup treasuries.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | Managed corporate laptops |
| Devices | Enterprise-managed laptops and phones |
| OS | Windows or macOS, Windows/macOS enterprise, iOS |
| Network | Corporate VPN, private networks, secure datacenters, cloud VPC |
| Wallet | Custodian, MPC, HSM, multisig, policy engine |
| RPC/node | Institutional node provider, private nodes, own nodes |
| Privacy | Selective disclosure, ZK proofs, private ledgers |
| Frontend | Custody dashboard, staking dashboard, treasury dashboard, Safe |
| Data | Accounting systems, compliance tools, indexers, oracles, audit systems |
| Recovery | Legal custody process, operational controls, dual approval, audit logs |
| Controls | Signer roles, spending limits, simulations |

### Cores

| Verb | Requirement |
|---|---|
| Read | Independently verify holdings, staking, settlement, reserves, approvals, payroll, liabilities, and client activity |
| Write | Move funds, settle transactions, pay employees/vendors, and execute governance under strict policy |
| Prove | Prove reserves, custody, solvency, compliance, vesting, payments, or accounting status |
| Delegate | Delegate custody, staking, finance, compliance, treasury, and signer roles within enforceable limits |
| Exit | Change custodian, staking provider, RPC, node provider, privacy system, vendors, frontends, or execution path |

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
- Institution can switch custody, staking, RPC, dashboard, and accounting providers.
- Private transaction paths are available for sensitive treasury operations.
- Client flows are not publicly exposed.
- Compliance tools do not become surveillance defaults.
- Oracles/data feeds are correct.
- Private systems interoperate.
- Vendors cannot lock the institution in.
- Settlement cannot be blocked by one jurisdiction.
- Selective disclosure can satisfy compliance without making all user activity public.
- Safe frontend is authentic.
- Transaction builder is safe.
- Simulation API is correct.
- Signers understand what they sign.
- Payroll, runway, vendors, and strategy are not exposed by default.
- Signer and approval state is visible and revocable.

### Access Layer failure

The institution holds or uses ETH but cannot independently verify, transact, stake, settle, or exit because operations depend on one custodian, one node provider, one dashboard, one staking provider, one compliance vendor, one frontend, or one jurisdiction.

The bank wants Ethereum settlement but is concerned about using it for client-facing flows because privacy is inadequate.

A compromised frontend, bad approval, signer mistake, or false simulation can drain an organizational treasury.

### Access Layer asks

- Private transactions.
- Proof-of-reserves tooling.
- Signed operational frontends.
- Multi-node verification.
- Custodian and staking-provider exit standards.
- Audit-ready access receipts.
- Institutional privacy libraries.
- Private read/write paths.
- Auditable account delegation.
- Oracle/data integrity guarantees.
- Selective-disclosure compliance patterns.
- Vendor exit standards.
- Verifiable treasury frontends.
- Clear-signing for multisigs.
- Policy-based multisig.
- Local transaction simulation.
- Approval and delegation dashboards.
- Payroll privacy.


## Dapp / access-layer developer

A developer builds Ethereum applications, wallets, SDKs, frontends, DeFi protocols, DAO tools, games, identity systems, non-financial systems, or public-goods infrastructure.

Ethereum gives developers a shared open execution environment, composable contracts, public standards, and neutral settlement.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | MacBook Pro, Linux workstation |
| OS | macOS, Ubuntu, Arch Linux |
| Browser | Brave, Chrome, Firefox |
| Wallets | MetaMask, Rabby |
| Dev tools | Foundry, Hardhat |
| RPC | Local Anvil, commercial RPCs, self-hosted nodes |
| Data | Subgraphs, custom indexers, explorer APIs |
| Frontend | Vercel, IPFS/static hosting, CDN |
| Metadata | Token lists, NFT metadata, chain config |
| AI | Coding assistants, code generation tools |
| Sponsorship | Bundlers, paymasters, relayers |

### Cores

| Verb | Requirement |
|---|---|
| Read | Reliable raw and indexed data |
| Write | Safe deployment and interaction flows |
| Prove | Integrate credentials, ZK proofs, attestations |
| Delegate | Use account abstraction, session keys, agent permissions |
| Exit | Avoid vendor lock-in across RPC, wallet SDK, frontend, indexer |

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
- AI-generated code is safe.
- Bundler/paymaster behavior is not censoring users.
- Non-financial participants can read/verify without wallet extensions or ETH.
- Gas sponsorship is rule-based, not discretionary.

### Access Layer failure

The dapp is non-custodial at the contract layer but centralized at the frontend, RPC, indexer, metadata, and transaction construction layers.

For non-financial applications, the operator may be sophisticated, but participants may be one-time users with no wallet, no ETH, no node, and no ability to verify the chain unless the dapp provides a proof-carrying access path.

## Access Layer asks

- CROPS-native developer "package".
    - Private-read libraries.
    - Verified RPC support.
    - Verifiable indexer integrations.
    - Signed frontend templates.
    - Reproducible frontend builds.
    - Clear-signing schemas.
- Onchain chain config registries.
- Token metadata verification.
- Local-first fallback mode.
- Proof-carrying UI templates.
- Non-discretionary gas sponsorship patterns.
- AI-generated-code safety requirements.


## DeFi power user / onchain trader

A user trades assets, provides liquidity, borrows, lends, manages collateral, uses perps, bridges assets, and optimizes execution.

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

### Cores

| Verb | Requirement |
|---|---|
| Read | Monitor positions, prices, collateral, liquidation risk |
| Write | Execute quickly and privately |
| Prove | Prove collateral or eligibility |
| Delegate | Use bots, limit orders, agents, session keys |
| Exit | Withdraw, bridge, revoke approvals, close positions |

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
- Transaction is not reordered or sandwiched.
- Bridge/L2 exit path is usable during market stress.
- Approval and delegation state is visible and revocable.

### Access Layer failure

The trader loses funds because the frontend, simulation, oracle, solver, indexer, bridge, or transaction path fails, not because the core protocol failed.

### Access Layer asks

- Private execution paths.
- Verifiable simulations through Transaction Assertions.
- Oracle risk labeling.
- Bridge/solver risk receipts.
- Approval and delegation dashboards.
- Multi-RPC fallback.


## Everyday financial-access user

A person, worker, contributor, or small business uses Ethereum because ordinary financial infrastructure is unavailable, expensive, unstable, discriminatory, or politically controlled.

Ethereum can provide stable money, remittances, online income, direct payment, public reputation, token governance, merchant payments, and payment access without needing a bank account or employer <> bank dependence.

This includes unbanked users, underbanked users, small merchants, global freelancers, DAO contributors, migrant workers, and people living in high-inflation or capital-controlled economies.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | Often none; basic Windows laptop, Android tablet, MacBook, or Linux laptop |
| Mobile | Low/mid-range Android, Android phone, iPhone |
| OS | Android, iOS, Windows, macOS, Ubuntu |
| Network | Prepaid mobile data, unstable Wi-Fi, local ISP, coworking Wi-Fi, VPN |
| Browser | Chrome mobile, in-app browser, Chrome, Brave |
| Wallet | Mobile wallet, embedded wallet, exchange wallet, MetaMask, Rabby, Safe, hardware wallet |
| RPC | Wallet default |
| Assets | Stablecoins, small ETH/gas balance |
| Metadata | Token lists, price APIs, chain config |
| Accounting | Spreadsheet, local POS, export tool |
| Employees | Shared access, role-based payment handling |
| Identity | ENS, GitHub, Discord, Farcaster, attestations |
| Payroll | DAO tools, Safe, streams, grants |
| Data | DAO dashboards, governance indexers |
| Recovery | Screenshots, cloud backups, trusted friend |
| Off-ramp | P2P, local agent, exchange, merchant |

### Core verbs

| Verb | Requirement |
|---|---|
| Read | Check balances, settlement, payments, income, votes, claims, vesting, reputation, and exchange rates cheaply and privately |
| Write | Send and receive low-cost payments, pay suppliers/employees, vote, claim, transfer, swap, bridge |
| Prove | Prove payment, work, credentials, eligibility, invoices, receipts, or reputation |
| Delegate | Let trusted helpers, employees, or delegates assist without custody |
| Exit | Recover account, move funds, revoke permissions, move identity/reputation, and leave providers or DAOs if they fail |

### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 5 |
| Open source | 4 |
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
- Gas sponsorship or fee abstraction does not become a new censoring intermediary.
- QR code is correct.
- Price feed is correct.
- Employee access is limited.
- Public wallet does not reveal revenue.
- Accounting exports do not leak sensitive business information.
- Receive addresses can rotate without confusing customers.
- DAO frontend is safe.
- Payroll data does not expose personal finances.
- ENS identity does not link all activity.
- Governance indexer is correct.
- Delegate permissions do not persist unnoticed.
- Tax tools do not get excessive wallet access.
- Reputation and contribution records are portable if the DAO or platform fails.
- Voting or eligibility proofs do not over-reveal identity.

### Access Layer failure

The user is pushed into custodial apps because self-custody is too hard, recovery is unsafe, gas is confusing, and metadata is spoofable.

A public address exposes revenue, customers, suppliers and payroll to criminals or competitors.

One public wallet becomes a full dossier: income, votes, grants, politics, donations, spending, savings, and social graph.

## Access Layer asks

- Low-resource wallet profile.
- Recoverable self-custody.
- Private balance display.
- Stablecoin-native UX.
- Verified token lists.
- Safer gas sponsorship.
- Local-language warnings.
- Merchant-safe wallet.
- Rotating receive addresses.
- Verified payment requests.
- Employee spending limits.
- Private invoice metadata.
- QR substitution protection.
- Private payroll.
- Portable identity and contribution records.
- Selective reputation proofs.
- Delegation dashboards.
- Governance privacy.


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
- The operator can switch clients, relays, and infrastructure without losing safety.

### Access Layer failure

Validation centralizes because solo staking is too operationally complex, too risky, or too dependent on professional/cloud infrastructure.

### Access Layer asks

- Easier home-staking setup.
- Better validator key management.
- Home-validator privacy improvements.
- Client-switching tools.
- Relay risk indicators.


## AI-delegating user

### Scenario

A user lets an AI assistant help with Ethereum actions: paying invoices, rebalancing assets, claiming rewards, bridging, voting, checking risk, handling transactions, or any other on-chain activity.

Ethereum can allow agents to act under enforceable user-owned rules rather than platform-controlled accounts.

## Access stack

| Layer | Likely setup |
|---|---|
| Device | Laptop or mobile |
| OS | macOS, Windows, iOS, Android |
| AI | External model, local model |
| Wallet | Wallet policy engine, smart account, passkey wallet, hardware approval for high-risk actions |
| Delegation | Spending limits, time limits, contract limits, session keys |
| RPC | Agent-selected unless constrained by CROPS policy |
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
- The wallet, not the LLM, is the authority.
- Revocation works immediately.
- AI routing does not silently default to centralized or censoring infrastructure.

## Access Layer failure

AI makes Ethereum easier to use but silently centralizes decision-making, routing, privacy, and custody to centralized LLM providers.

## Access Layer asks

- SKILLS.md files with CROPS guides for agents.
- Local/open model options.
- Human approval thresholds.
- Prompt-injection-resistant transaction flows.
- Wallet-native policy engine.
- Agent permission receipts.
- Revocation dashboard.
- Agent audit logs.
