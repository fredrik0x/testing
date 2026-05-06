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
[Average Ethereum user](#Average-Ethereum-user)
[Cypherpunk sovereign user](#Cypherpunk-sovereign-user)
[Jouralists in oppressed country](#Journalist-in-oppressed-country)
[Journalist in western country](#Journalist-in-western-country)
[NGO / open-source foundation worker](#NGO--open-source-foundation-worker)
[Institutional ETH holder / DAT / ETF-like actor](#Institutional-ETH-holder--DAT--ETF-like-actor)
[Bank / regulated financial institution](#Bank--regulated-financial-institution)
[Dapp developer](#Dapp-developer)
[On-chain trader / DeFi power user](#On-chain-trader--DeFi-power-user)
[Unbanked / underbanked user](#Unbanked--underbanked-user)
[Small merchant in unstable economy](#Small-merchant-in-unstable-economy)
[Global Freelancer](#Global-freelancer)
[Humanitarian aid operator]((#Humanitarian-aid-operator))
[Home validator / solo staker](#Home-validator--solo-staker)
[Corporate treasury / web3 startup](#Corporate-treasury--web3-startup)


## Average Ethereum user

The average user is aware they are using Ethereum, but is unaware that they are at the same time depending on a long string of supply chain intermediaries.

Ethereum protocol is decentralized, but the user's path is centralized at nearly every access point.

### Access stack

| Layer | Typical dependency |
|---|---|
| Device | iPhone, Android, laptop |
| OS | iOS, Android, macOS, Windows |
| Network | ISP, mobile carrier, Wi-Fi |
| App/browser | Wallet app, dapp frontend, in-app browser |
| Wallet | Browser wallet, mobile wallet, embedded wallet |
| RPC | Default external RPC |
| Data | Indexer, explorer, token list, price API |
| Meta layer | DNS, CDN, frontend hosting, chain config |
| Chain | L1, L2, bridge, contract |
| Recovery | Email, seed phrase, cloud backup, social recovery |

### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 4 |
| Open source | 3 |
| Privacy | 4 |
| Security | 5 |

### Hidden trust assumptions

- The wallet is honest.
- The RPC is honest and available.
- The frontend is not compromised.
- DNS/CDN serves the right code.
- The indexer shows correct data.
- Token metadata is not spoofed.
- The simulation API is correct.
- The L2 sequencer includes the transaction.
- The recovery provider cannot capture the account.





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


### Asks

- CROPS wallet with Tor-native support.
- Verifiable frontends.
- Verifiable RPC.
- Private reads.
- Encrypted/private mempool options.
- Metadata verification.
- Plausible-deniability wallet modes.
- Transaction construction that can be independently verified.


## Journalist in oppressed country

A journalist who investigates state violence, corruption, war crimes, or election fraud. They face surveillance, banking censorship, device seizure, border search, source exposure, and physical risk.

Ethereum can provide funding, emergency savings, censorship-resistant payments, and provenance tools when local banks and media infrastructure are compromised.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | Cheap laptop, sometimes shared or second-hand |
| Desktop OS | Tails, Ubuntu, Windows, Qubes if advanced |
| Mobile | Android phone, ideally GrapheneOS if available |
| Network | Censored mobile ISP, public Wi-Fi, Tor bridges, VPN |
| Browser | Tor Browser |
| Wallet | Mobile wallet, hidden wallet, emergency wallet |
| RPC | Default RPC
| Frontend | Donation page, wallet app, stablecoin app |
| Recovery | Memorized backup, trusted foreign contact, split recovery |

### Cores

| Verb | Requirement |
|---|---|
| Read | Check funds without revealing IP, location, or wallet graph |
| Write | Receive and move funds even under censorship |
| Prove | Prove authorship or eligibility without revealing legal identity |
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
- Recovery helpers cannot steal funds.

### Access Layer failure

The journalist receives funds but exposes their donors, sources, location, or escape route through RPC logs, public address reuse, notifications, exchange links, or device seizure.

### Access Layer asks

- Wallets
    - No-notification / stealth mode.
    - Decoy wallet.
    - Duress mode.
    - Privacy.
- Plausible-deniability tooling.


## Journalist in western country

A journalist in a democratic country investigates governments, corporations, surveillance vendors, corruption, or financial crime. They need source protection, donor privacy, legal resilience, and public provenance.

Ethereum can support independent funding, source payments, document timestamping, provenance, public-interest grants, and censorship-resistant publication infrastructure.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | MacBook, Windows laptop, Linux laptop |
| OS | macOS, Windows, Ubuntu |
| Mobile | iPhone or Android |
| Network | Newsroom network, home ISP, mobile data, VPN |
| Browser | Firefox, Chrome, Tor Browser |
| Wallet | Hardware wallet, browser wallet, donation wallet |
| RPC | Wallet default |
| Frontend | Donation site, publishing site, DAO/grant frontend |
| Recovery | Hardware-wallet backup, newsroom process |

### Cores

| Verb | Requirement |
|---|---|
| Read | Monitor funds without linking all activity |
| Write | Refund/Pay sources or contributors safely |
| Prove | Timestamp documents or prove provenance |
| Delegate | Let newsroom finance/legal staff manage funds |
| Exit | Rotate wallets and migrate donation infrastructure |

### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 3 |
| Open source | 4 |
| Privacy | 5 |
| Security | 5 |

### Hidden trust assumptions

- Frontends are authentic.
- Donor graph is not trivially exposed.
- Wallet does not merge identities.
- RPC/indexer does not leak sensitive lookups.
- Hosted publishing/donation infrastructure remains available.
- Transaction history does not reveal sources.

### Access Layer failure

A public donation address becomes a surveillance endpoint that reveals donors, sources, travel, subscriptions, legal-defense funding, and operational behavior.

### Access Layer asks

- Source-safe payment playbooks.
- Signed donation frontends.
- Wallet identity separation.


## NGO / open-source foundation worker

An NGO, civil-liberties group, or open-source foundation receives donations, sends grants, funds public goods, and protects vulnerable recipients.

Ethereum enables global grants, public-goods funding, transparent treasury management, and permissionless coordination.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | MacBook, ThinkPad |
| OS | macOS, Ubuntu, Arch, Qubes |
| Mobile | iPhone or Android |
| Network | Office ISP, corporate VPN |
| Browser | Chrome, Firefox |
| Wallet | Safe multisig, hardware signers |
| RPC | Public RPC, sometimes own node |
| Frontend | Safe UI, grant dashboard, DAO tools |
| Data | Indexers, accounting exports, grant databases |

### Cores

| Verb | Requirement |
|---|---|
| Read | Monitor treasury and grant status |
| Write | Send grants globally |
| Prove | Prove fund usage or grant milestones |
| Delegate | Let staff sign within limits |
| Exit | Rotate signers, migrate treasury, change frontends/RPCs |

### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 4 |
| Open source | 5 |
| Privacy | 4 |
| Security | 5 |

### Hidden trust assumptions

- Frontend is authentic.
- RPC is available and uncensored.
- Accounting/indexer data is correct.
- Public treasury flows do not endanger grantees.
- Signers understand transactions.

### Access Layer failure

The NGO may experience compromised frontends or exposes recipients through public grant flows.

### Access Layer asks

- Sender/Receiver privacy.
- Verifiable frontends.
- Clear-signing for multisig actions.
- Public transparency with private recipients.


## Institutional ETH holder / DAT / ETF-like actor

A regulated or semi-regulated institution holds ETH directly or through a product. This includes ETH treasury companies, digital asset treasury firms, funds, custodians, and ETF-like structures.

Ethereum is a neutral global settlement and asset layer. For institutions, censorship resistance means settlement assurance and protection from single-jurisdiction capture.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | Managed corporate laptops |
| OS | Windows or macOS |
| Network | Corporate VPN, private networks, cloud VPC |
| Wallet | Custodian, MPC, HSM, multisig |
| RPC/node | Institutional node provider, private nodes |
| Frontend | Custody dashboard, staking dashboard |
| Data | Accounting systems, compliance tools, indexers |
| Recovery | Legal custody process, operational controls |

### Cores

| Verb | Requirement |
|---|---|
| Read | Independently verify holdings, staking, and settlement |
| Write | Move funds under strict policy |
| Prove | Prove reserves, custody, or accounting status |
| Delegate | Delegate custody/staking within enforceable limits |
| Exit | Change custodian, staking provider, RPC, node provider, or execution path |

### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 4 |
| Open source | 4 |
| Privacy | 4 |
| Security | 5 |

### Hidden trust assumptions

- Custodian remains solvent and honest.
- Node provider gives correct state.
- Staking provider does not centralize risk.
- Transaction path is not censored.
- Treasury moves are not leaked before execution.
- Dashboards and accounting tools are correct.

### Access Layer failure

The institution holds ETH but cannot independently verify, transact, stake, or exit because operations depend on one custodian, one node provider, one dashboard, or one jurisdiction.

### Access Layer asks

- Private transactions.
- Proof-of-reserves tooling.
- Signed operational frontends.


## Bank / regulated financial institution

A bank wants tokenized deposits, stablecoin settlement, securities settlement, collateral movement, client wallet services, or private institutional flows.

Ethereum can provide neutral programmable settlement. A bank may comply with local regulation while still needing protection from foreign censorship, infrastructure capture, and client-data exposure.

### Access stack

| Layer | Likely setup |
|---|---|
| Devices | Enterprise-managed laptops and phones |
| OS | Windows/macOS enterprise, iOS |
| Network | Private network, secure datacenters, cloud VPC |
| Wallet | HSM, MPC, policy engine |
| RPC/node | Own nodes, private node providers |
| Privacy | Selective disclosure, ZK proofs, private ledgers |
| Data | Oracles, compliance systems, audit systems |
| Recovery | Institutional controls, dual approval, audit logs |

### Cores

| Verb | Requirement |
|---|---|
| Read | Verify settlement without leaking client activity |
| Write | Settle without foreign or vendor censorship |
| Prove | Prove compliance without total surveillance |
| Delegate | Assign roles across custody, compliance, treasury |
| Exit | Switch vendors, privacy systems, custodians, and networks |

### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 5 |
| Open source | 4 |
| Privacy | 5 |
| Security | 5 |

### Hidden trust assumptions

- Client flows are not publicly exposed.
- Compliance tools do not become surveillance defaults.
- Oracles/data feeds are correct.
- Private systems interoperate.
- Vendors cannot lock the bank in.
- Settlement cannot be blocked by one jurisdiction.

### Access Layer failure

The bank wants Ethereum settlement but are concerned about using it for client-facing flows because privacy is inadequate.

### Access Layer asks

- Institutional privacy libraries.
- Private read/write paths.
- Auditable account delegation.
- Oracle/data integrity guarantees.


## Dapp developer

A developer builds Ethereum applications, wallets, SDKs, frontends, DeFi protocols, DAO tools, games, identity systems, or public-goods infrastructure.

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

### Access Layer failure

The dapp is non-custodial at the contract layer but centralized at the frontend, RPC, indexer, metadata, and transaction construction layers.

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


## On-chain trader / DeFi power user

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

### Access Layer failure

The trader loses funds because the frontend, simulation, oracle, solver, indexer, bridge, or transaction path fails, not because the core protocol failed.

### Access Layer asks

- Private execution paths.
- Verifiable simulations through Transaction Assertions.
- Oracle risk labeling.


## Unbanked / underbanked user

A person cannot easily access banking due to geography, documentation, migration status, discrimination, poverty, currency instability, or weak financial infrastructure.

Ethereum can provide stable money, remittances, online income, and payment access without a bank account.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | Often none |
| Mobile | Low/mid-range Android |
| OS | Android |
| Network | Prepaid mobile data, unstable Wi-Fi |
| Browser | Chrome mobile or in-app browser |
| Wallet | Mobile wallet, embedded wallet, exchange wallet |
| RPC | Wallet default |
| Assets | Stablecoins, small ETH/gas balance |
| Recovery | Screenshots, cloud backups, trusted friend |
| Off-ramp | P2P, local agent, exchange, merchant |

### Core verbs

| Verb | Requirement |
|---|---|
| Read | Check balances cheaply and privately |
| Write | Send and receive low-cost payments |
| Prove | Prove payment, work, eligibility, or reputation |
| Delegate | Let trusted helpers assist without custody |
| Exit | Recover account and move funds if provider fails |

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

### Access Layer failure

The user is pushed into custodial apps because self-custody is too hard, recovery is unsafe, and metadata is spoofable.


## Access Layer asks

- Low-resource wallet profile.
- Recoverable self-custody.
- Private balance display.


## Small merchant in unstable economy

A small business owner in a high-inflation, capital-controlled, or banking-constrained economy accepts stablecoins, pays suppliers, and preserves working capital.

Ethereum gives the merchant access to global payments and stable assets when local banking is unreliable or politically controlled.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | Basic Windows laptop or Android tablet |
| Mobile | Android phone |
| Network | Local ISP, mobile data |
| Browser | Chrome |
| Wallet | Mobile stablecoin wallet, exchange wallet |
| Metadata | Token lists, price APIs |
| Accounting | Spreadsheet, local POS, export tool |
| Employees | Shared access, role-based payment handling |

### Cores

| Verb | Requirement |
|---|---|
| Read | Confirm settlement and balances |
| Write | Pay suppliers and employees |
| Prove | Produce invoices, receipts, tax/accounting records |
| Delegate | Let employees receive payments with limits |
| Exit | Move funds if wallet, exchange, or government blocks access |

### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 5 |
| Open source | 3 |
| Privacy | 4 |
| Security | 5 |

### Hidden trust assumptions

- QR code is correct.
- Token is authentic.
- Price feed is correct.
- Employee access is limited.
- Public wallet does not reveal revenue.
- Off-ramp is available.

### Access Layer failure

A public address exposes revenue, customers, suppliers and payroll to criminals or competitors

### Access Layer asks

- Merchant-safe wallet.


## Global freelancer

A global worker gets paid by DAOs, open-source projects, crypto startups, or online communities. They use wallets for income, reputation, governance, and identity.

Ethereum enables global work, direct payment, public reputation, token governance, and coordination without employer <> bank dependence.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | MacBook or Linux laptop |
| OS | macOS, Ubuntu |
| Network | Home ISP, coworking Wi-Fi, VPN |
| Browser | Chrome, Brave |
| Wallet | MetaMask, Rabby, Safe, hardware wallet |
| Identity | ENS, GitHub, Discord, Farcaster, attestations |
| Payroll | DAO tools, Safe, streams, grants |
| Data | DAO dashboards, governance indexers |


### Core verbs

| Verb | Requirement |
|---|---|
| Read | Track income, votes, claims, vesting, reputation |
| Write | Vote, claim, transfer, swap, bridge |
| Prove | Prove work, credentials, eligibility |
| Delegate | Delegate votes or payment authority |
| Exit | Leave DAO, revoke permissions, move identity/reputation |

### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 4 |
| Open source | 5 |
| Privacy | 4 |
| Security | 4 |

### Hidden trust assumptions

- DAO frontend is safe.
- Payroll data does not expose personal finances.
- ENS identity does not link all activity.
- Governance indexer is correct.
- Delegate permissions do not persist unnoticed.
- Tax tools do not get excessive wallet access.

### Access Layer failure

One public wallet becomes a full dossier: income, votes, grants, politics, donations, spending, savings, and social graph.


### Access Layer asks

- Private payroll.
- Portable identity and contribution records.


## Humanitarian aid operator

An aid organization distributes money, vouchers, or goods in a conflict zone, refugee context, disaster zone, or area with broken banking infrastructure.

Ethereum can support direct aid distribution, reduce intermediary leakage, and provide verifiable donor reporting.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | Managed NGO laptops |
| Mobile | Android devices for field teams |
| Network | Mobile networks, starlink, VPN |
| Wallet | Smart accounts, voucher wallets, custodial-lite wallets |
| Identity | Minimal identity, selective disclosure |
| RPC | Managed RPC with fallback |
| Frontend | Aid dashboard, merchant redemption app |
| Assets | Stablecoins, vouchers, tokenized aid credits |

### Cores

| Verb | Requirement |
|---|---|
| Read | Verify aid delivery without exposing recipients |
| Write | Send aid despite banking failure |
| Prove | Prove eligibility and delivery privately |
| Delegate | Let field workers distribute within limits |
| Exit | Continue if vendor, government, or network blocks access |

### CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 5 |
| Open source | 4 |
| Privacy | 5 |
| Security | 5 |

### Hidden trust assumptions

- Recipient wallets are not public target lists.
- Eligibility proofs do not expose identity.
- Field devices are secure.
- Merchant redemption does not leak recipient location.
- Aid frontend remains available.

### Access Layer failure

A transparent aid system becomes a public map of vulnerable recipients.

### Access Layer asks

- Privacy-preserving aid distribution.
- Plausible deniability.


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
- Home-validator privacy improvements.

## Corporate treasury / web3 startup

### Scenario

A crypto-native company manages runway, payroll, grants, vendors, protocol revenue, token treasury, governance, and liquidity.

Ethereum enables global corporate finance, programmable treasury control, transparent governance, and direct settlement.

### Access stack

| Layer | Likely setup |
|---|---|
| Computer | Managed MacBooks |
| OS | macOS, Windows |
| Network | Office/home ISP, VPN |
| Browser | Brave, Chrome, Firefox |
| Wallet | Safe multisig, hardware wallets |
| RPC | Default RPC |
| Frontend | Safe, treasury dashboard, DAO tools |
| Data | Accounting, indexers, approval dashboards |
| Controls | Signer roles, spending limits, simulations |

## Cores

| Verb | Requirement |
|---|---|
| Read | Monitor balances, approvals, payroll, liabilities |
| Write | Pay employees/vendors and execute governance |
| Prove | Prove solvency, vesting, payments, audit status |
| Delegate | Assign roles to finance, founders, legal, agents |
| Exit | Rotate signers, revoke permissions, replace vendors/frontends |

## CROPS dependency

| Property | Importance |
|---|---:|
| Censorship resistance | 4 |
| Open source | 4 |
| Privacy | 4 |
| Security | 5 |

### Hidden trust assumptions

- Safe frontend is authentic.
- Transaction builder is safe.
- Simulation API is correct.
- Signers understand what they sign.
- Transactions does not leak sensitive information.

### Access Layer failure

A compromised frontend, bad approval, signer mistake, or false simulation drains the treasury.

### Access Layer asks

- Verifiable treasury frontends.
- Clear-signing for multisigs.
- Policy-based multisig.
- Privacy.
- Local transaction simulation.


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
| Wallet | Direct connection to the chain without browser |
| Delegation | Spending limits, time limits, contract limits |
| RPC | Agent-selected unless provided through ethereum crops skills.md |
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

## Access Layer failure

AI makes Ethereum easier to use but silently centralizes decision-making, routing, privacy, and custody to centralized LLM providers.

## Access Layer asks

- SKILLS.md files with CROPS guides for agents.
- Local/open model options.
- Human approval thresholds.
- Prompt-injection-resistant transaction flows.
