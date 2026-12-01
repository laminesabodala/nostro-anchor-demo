# Nostro: technical architecture of the Stellar integration

Team: Lamine Tall, CEO, anchor and backend ([laminesabodala](https://github.com/laminesabodala)); James Kokou Gaglo, backend and DevOps ([freemanpolys](https://github.com/freemanpolys)); Ibrahima Ciss, CTO, mobile application and client-side integration ([Bionik6](https://github.com/Bionik6)). Sandbox: [sandbox-api.nostro.finance](https://sandbox-api.nostro.finance/.well-known/stellar.toml) and [developer documentation](https://nostro.mintlify.site/quickstart).


Repository: [nostro-anchor-demo](https://github.com/laminesabodala/nostro-anchor-demo) (anchor code, evidence of the 20 October 2026 run, MILESTONES.md).

This document has two parts. The first explains the service and the path of the money. The second is the technical annex: accounts, interfaces, payment states, data model, threats and acceptance tests.

## 1. Summary

Nostro lets a bank in West Africa serve customers who live abroad without opening a branch outside its country. These customers open and fund an account at their home bank through Nostro, which holds the technical relationship with foreign payment rails and with PI-SPI, the BCEAO instant payment system that connects 175 institutions across the eight WAEMU countries (as of the participant list of 30 September 2026).

Our Stellar integration has two parts:

- **Integration 1, collect from more places.** Each partner bank gets local collection accounts (euro area, United Kingdom, United States), cash collection at MoneyGram, Latin American collection at Koywe and Stellar payment links; a customer pays by bank transfer, in cash, in local currency or in USDC, EURC or USDT0, from Stellar or from another chain, and every collection becomes a Stellar payment identified by a unique memo, which triggers the XOF credit. Status: designed, Bridge commercial proposal received.
- **Integration 2, PI-SPI reachable from Stellar.** The Stellar Anchor Platform (SEP-1, 10, 12, 38, 31) is connected to PI-SPI through Nostro's connection: any approved payment business on Stellar can pay an account at any PI-SPI participant we have activated, route by route, up to the 175 institutions, through a single SEP-31 anchor. Status: live on testnet, run end to end on 20 October 2026, replayable in six steps.

**Custody principle.** Neither the bank nor Nostro keeps a stablecoin balance. On the direct routes, every Stellar payment is addressed to a settlement instruction created for that payment at Bridge, which converts and pays the currency into the bank's correspondent account. On the Koywe and MoneyGram routes, Nostro operates for the bank a receiving account at DFNS whose signing policy allows a single destination, swept within minutes (sections 6.6 and 14). The anchor key and the refund account also live at DFNS under policies. The bank receives euros or dollars, never a stablecoin balance.

**Stellar ecosystem building blocks we implement** (same names in the milestones):

| Building block | Role in Nostro |
|---|---|
| Stellar Anchor Platform | SEP-31 receiving anchor: SEP endpoints, SEP-10 tokens, SEP-38 quotes, payment observer |
| Bridge | One settlement instruction per payment, EUR, GBP and USD virtual accounts, conversion and payout to the bank |
| DFNS | Custody of Nostro's operational accounts: keys never reassembled, destination and quorum policies |
| Stellar Wallets Kit | Payment businesses connect to the Partner Portal with their own wallet |
| Stellar Broker | Quoting and executing the USDT0 to USDC conversion at the best price on the network |
| CCTP V2 | A payer brings their USDC from Ethereum, Base, Arbitrum or Solana to Stellar, with no wrapped token |
| LayerZero (USDT0) | A payer brings their USDT from another chain to Stellar as USDT0 |
| Koywe | Collection in Latin American local currency (PIX, SPEI, PSE, Khipu), delivered as USDC on Stellar |
| MoneyGram Ramps | Cash deposit at a MoneyGram location where cash deposit is offered, delivered as USDC on Stellar |

**What Stellar brings.** One settlement rail for every source: each collection, wherever it comes from, ends in a Stellar payment identified by a memo, with finality in seconds and negligible fees. The same watcher, the same ledger and the same reconciliation therefore serve every source. And a single SEP-31 anchor opens the whole PI-SPI network to the ecosystem, one activated institution at a time.

```mermaid
%%{init: {"flowchart": {"curve": "linear", "nodeSpacing": 15, "rankSpacing": 25}}}%%
flowchart TB
    subgraph SRC["PAYERS"]
        PB["Payment business<br/>Stellar wallet, or arriving via CCTP / USDT0"]
        CL["Customer abroad<br/>bank transfer, SEP-7, Koywe, MoneyGram"]
        PP["Partner Portal<br/>Wallets Kit, Stellar Broker, CCTP, USDT0"]
    end
    subgraph NOSTRO["NOSTRO (off chain)"]
        AP["Anchor Platform<br/>SEP-1, 10, 12, 38, 31"]
        CORE["Nostro core<br/>routing, ledger, watcher, Bank Console"]
        ADP["Adapters<br/>Bridge, Koywe, MoneyGram, PI-SPI"]
    end
    subgraph STELLAR["STELLAR"]
        PAY["Stellar payment<br/>USDC, EURC, USDT0, unique memo"]
        RA["Receiving accounts<br/>at DFNS, single destination"]
    end
    subgraph PART["PARTNERS"]
        SI["Bridge<br/>per-payment instruction, virtual accounts, conversion"]
        KM["Koywe, MoneyGram<br/>local-currency and cash collection"]
    end
    subgraph BANK["BANK AND PI-SPI"]
        BK["Partner bank<br/>correspondent account, XOF position"]
        PISPI["PI-SPI (BCEAO)<br/>175 institutions"]
    end
    SRC ~~~ NOSTRO
    NOSTRO ~~~ STELLAR
    STELLAR ~~~ PART
    PART ~~~ BANK
    PB --> PP
    PP -->|SEP-31| AP
    PB -->|pays| PAY
    CL -->|SEP-7| PAY
    CL -->|bank transfer| SI
    CL -->|fiat or cash| KM
    KM -->|USDC| RA
    SI -->|USDC or EURC| PAY
    PAY -->|instruction| SI
    RA -->|sweep| SI
    SI -->|EUR or USD| BK
    AP <--> CORE
    CORE --> ADP
    ADP -->|XOF| PISPI
    CORE -.->|under mandate| BK
    style SRC fill:#64748b14,stroke:#64748b
    style NOSTRO fill:#64748b14,stroke:#64748b
    style STELLAR fill:#64748b14,stroke:#64748b
    style PART fill:#64748b14,stroke:#64748b
    style BANK fill:#64748b14,stroke:#64748b
    classDef boite fill:#64748b33,stroke:#64748b,stroke-width:1.5px
    class PB,CL,PP,AP,CORE,ADP,PAY,RA,SI,KM,BK,PISPI boite
```

## 2. Why Stellar

- **The three stablecoins we need are native on Stellar.** USDC and EURC from Circle, USDT0 from Tether (via LayerZero, live on Stellar since 2 September 2026). Each has a distinct role (section 6.2): USDC is the reference; EURC removes the bank's exchange risk, because the CFA franc is pegged to the euro (1 EUR = 655.957 XOF); USDT0 lets payers who hold USDT pay without going through an exchange. The bank chooses its settlement asset per route; the payer pays in the asset they hold.
- **Stellar is reachable from other chains with no wrapped token.** CCTP V2 (Circle) brings USDC from Ethereum, Base, Arbitrum or Solana by burning and native minting; USDT0 (LayerZero OFT) does the equivalent for USDT, locked on Ethereum and minted natively on Stellar. A payment business that keeps its treasury elsewhere pays Nostro without changing bank or asset.
- **One memo per payment, finality in seconds.** Every Stellar payment carries a unique memo issued by the anchor. This is what lets us reconcile hundreds of small collections without human intervention and credit the XOF account on confirmation, instead of waiting 24 to 48 hours for an aggregated SWIFT transfer.
- **The SEP standards turn a product into infrastructure.** With SEP-31 and SEP-38, our PI-SPI connection becomes a payout destination that any wallet, remittance company or disbursement platform can use without knowing us, through a `stellar.toml` and a standard API. MoneyGram Ramps already speaks SEP-24 and SEP-10: our cash collection is an integration of standards, not bespoke development.
- **The ramps settle on Stellar in both directions.** Bridge virtual accounts, Koywe and MoneyGram deliver USDC or EURC on Stellar; Bridge transfers accept USDC or EURC on Stellar as the source for SEPA, Wire, ACH or Faster Payments. The network is both the landing point of every collection and the starting point of the conversion into currency, without a bank ever holding a digital asset.

## 3. How the money moves

### 3.1 Who holds what

| Actor | Holds | Does |
|---|---|---|
| Partner bank (also called the payout bank when it provides the XOF of a SEP-31 payment) | Its local collection accounts (in its name, at Bridge), its correspondent account (EUR or USD), its XOF position at PI-SPI | Approves a standing mandate for Nostro. Keeps the customer relationship and the deposits. Receives the currency of each payment in its correspondent account |
| Bridge (conversion and payout) | The bank's virtual accounts and, for a few seconds to a few hours, the stablecoins being converted | Delivers incoming transfers as USDC or EURC on Stellar. Receives Stellar payments on its settlement instructions, converts and pays into the correspondent account |
| Nostro | No Stellar key of its own: its operational accounts (anchor key, receiving accounts, refund account) are at DFNS, under policies that fix the destination, the limits and the approval quorum | Software and operations under the bank's mandate: issues instructions, reconciles each payment, triggers PI-SPI payouts, keeps the ledger, reports to the bank |
| DFNS | The key shares of Nostro's operational accounts, never reassembled in one place | Signs only what the policies allow: a sweep from a receiving account to its single destination, a refund approved by two people |
| Koywe | A Latin American customer's fiat while their order executes | Collects in local currency, delivers USDC on Stellar to the bank's receiving account, with the order ID |
| MoneyGram | The cash deposited at the location | Verifies the depositor's identity, delivers USDC on Stellar to the bank's receiving account, with the deposit memo |
| Plaid (euro area and United Kingdom) | Nothing | Starts the customer's push transfer from their own bank, reference prefilled |
| PI-SPI (BCEAO) | Nothing | Moves XOF from the payout bank's position to the beneficiary's account at any of the 175 institutions |

Three rules follow:

1. **Nostro acts under the bank's standing mandate.** The bank approves in advance the operations Nostro may instruct on its behalf: pay out from its XOF position within set limits, direct conversions to its single registered correspondent account. Anything outside the mandate needs a new approval.
2. **Nostro never advances funds.** Payouts come from the XOF the bank provides. If the position is insufficient, the payment waits and the bank is alerted.
3. **No personal data on chain.** Stellar transactions carry only opaque references.

### 3.2 The timing gap the bank carries

The bank credits the beneficiary's XOF as soon as the Stellar payment is confirmed and reconciled. The matching currency reaches its correspondent account once Bridge has converted and paid out: minutes on SEPA Instant or Faster Payments, the next business day on Wire or ACH. During that delay the bank carries a receivable on Bridge, not on Nostro. On a route settled in USDC, it also carries the USD/XOF rate of the firm quote until the payout: this is why the SEP-38 firm quote is valid for ten minutes and why we propose EURC as the default settlement asset to banks in the XOF zone.

### 3.3 The two journeys

- **Integration 1 (collections).** A customer in Europe, the United Kingdom or the United States pays by push transfer into a local account in their bank's name; Bridge converts the transfer into USDC or EURC and delivers it on Stellar. A customer in Latin America pays in local currency at Koywe, which delivers USDC on Stellar. A customer without a bank account deposits cash at a MoneyGram location, which delivers USDC on Stellar. A customer who already holds USDC, EURC or USDT0 pays a SEP-7 link directly. In every case the customer's account is credited in XOF as soon as the Stellar payment is confirmed.
- **Integration 2 (SEP-31 payouts).** An approved payment business on Stellar sends USDC, EURC or USDT0 through our anchor to the settlement instruction created for that payment in the payout bank's name. If it keeps its treasury on another chain, the Partner Portal first brings it to Stellar through CCTP V2 (USDC) or USDT0 (USDT). PI-SPI then credits the beneficiary at the institution that holds their account, among the 175. The beneficiary's institution does not need to be a Nostro partner or to integrate Stellar.

## 4. What exists today

We run a sandbox on Stellar testnet, hosted independently of our development machines. It uses the official Stellar Anchor Platform, Circle's testnet USDC and the BCEAO PI-SPI sandbox with virtual XOF. On 20 October 2026, a recorded run pushed 0.2 testnet USDC through the full SEP-31 flow and produced a payout of 100 virtual XOF in the PI-SPI sandbox (section 15). Anyone can replay the run in six steps, without a wallet, with the [quickstart](https://nostro.mintlify.site/quickstart) or the [cURL walkthrough](https://nostro.mintlify.site/curl-walkthrough).

This proves the core of integration 2. What follows: moving the backend to production (ledger, outbox, exceptions), custody of the operational accounts at DFNS, per-bank routing and Bridge settlement instructions, collections (virtual accounts, Koywe, MoneyGram), the Partner Portal with its payments from another chain, the Bank Console and hardening (sections 12 and 14).

| Component | Today (testnet sandbox) | Production |
|---|---|---|
| Stellar Anchor Platform: SEP-1, 10, 12, 38, 31 | 2.11.2, pinned by container digest, live | 5.0 (October 2026), mainnet configuration, SEP-10 restricted to approved clients, quotes in USDC, EURC and USDT0 |
| Nostro API gateway: rate limits, idempotent payment creation, requests capped at 64 KiB | Live | Same, plus per-partner limits |
| Nostro core: customer checks, quotes, funding verification, PI-SPI payout, reconciliation | Live | Double-entry ledger, outbox workers, exception handling |
| PI-SPI adapter: payouts to bank accounts and mobile money | Live against the PI-SPI sandbox (virtual XOF) | Production PI-SPI under the payout bank's sponsorship |
| Destination of Stellar payments | One testnet demonstration account | One Bridge settlement instruction per payment, in the payout bank's name |
| Nostro operational accounts | Sandbox keys in a secrets manager | At DFNS, under destination and quorum policies |
| Sandbox helpers: session (`/sandbox/auth`) and funding (`/sandbox/payments/{id}/fund`) | Live, so a reader needs no wallet | Replaced by the Partner Portal: partners sign SEP-10 and pay from their own wallet |
| End-to-end testnet run | Executed on 20 October 2026 | Replayed after each testnet reset, signed result archived in the repository |
| Bridge adapter: transfers, virtual accounts, drains, webhooks | Designed, commercial proposal received | To build |
| Koywe adapter: quotes, orders, webhooks | Designed | To build |
| MoneyGram adapter: SEP-24 client of MoneyGram Ramps | Designed | To build |
| Plaid adapter: payment initiation (euro area, United Kingdom) | Designed | To build, outside the scope of this application |
| Payment watcher | Designed | To build |
| Partner Portal (Stellar Wallets Kit, Stellar Broker, CCTP V2, USDT0) | Designed (section 10) | To build |
| Bank Console | Designed (section 10) | To build |
| KYC and screening in live conditions | Outside the sandbox | To connect |
| Hosting | One OVH server | AWS ECS Fargate, RDS, testnet and mainnet separated |

The sandbox demonstrates the SEP-31 to PI-SPI path on testnet with synthetic customers, testnet USDC and virtual XOF. It demonstrates neither production PI-SPI sponsorship, nor real currency conversion, nor mainnet settlement.

## 5. System architecture

| Component | Technology | Responsibility |
|---|---|---|
| Stellar Anchor Platform | `stellar/anchor-platform` 5.0 (October 2026), pinned by digest, PostgreSQL | SEP endpoints, SEP-10 tokens, SEP-31 records, payment observer, events |
| API gateway | Nostro, in front of the SEP server | Rate and size limits, idempotent payment creation, sandbox helpers |
| Nostro core | Node.js 22, TypeScript, Fastify, PostgreSQL, `@stellar/stellar-sdk` v16 | Orchestration, reconciliation, ledger, Bank Operations API |
| Bank routing service | Nostro core module, answers the `GET /unique-address` callback | Picks the payout bank for a route and creates the payment's settlement instruction |
| Payment watcher | Node.js worker: Stellar RPC in real time, Horizon for catch-up | Re-reads every expected Stellar payment, with its memo, and checks it against the platform observer |
| Key service | DFNS API (TypeScript SDK), signing policies | Holds Nostro's operational accounts; signs sweeps from receiving accounts and approved refunds; signs the anchor's SEP-10 challenges |
| Bridge adapter | Bridge API: customers, external accounts, transfers, virtual accounts, liquidation addresses, webhooks | Bank onboarding, settlement instructions, deposit and drain events |
| Koywe adapter | Koywe API: quotes, deals, `order.paid` and `order.completed` webhooks | Collection in Latin American local currency, USDC delivery on Stellar, reconciliation by order ID |
| MoneyGram adapter | SEP-10 and SEP-24 client of MoneyGram Ramps | Cash deposit: opens the MoneyGram flow, tracks the transaction, USDC delivery with memo |
| Rate service | Nostro core module, Stellar Broker quoting API | Firm quotes per asset; for USDT0, quotes the conversion to USDC at the best price on the network |
| Plaid adapter | Plaid Payment Initiation (euro area, United Kingdom) | Customer push transfer, reference set by Nostro |
| PI-SPI adapter | Nostro's PI-SPI connection | XOF payouts to any participating institution |
| Partner Portal | React, Vite, `@creit-tech/stellar-wallets-kit` v2, Stellar Broker client, CCTP V2 and USDT0 OFT contracts through their SDKs | Payment businesses sign SEP-10, fund their payments with their wallet, convert USDT0 and bring their funds from another chain |
| Bank Console | Web application on the Bank Operations API | Visibility, mandate approval, exceptions, reconciliation |
| Nostro customer app | Existing application of the service, outside this budget | Where the customer picks an amount and a collection channel (bank transfer, SEP-7 link, Koywe, MoneyGram) |

**Two databases, one reference.** The Anchor Platform owns its protocol records. Nostro owns payments, the ledger and customer data. The SEP-31 transaction ID is stored on the Nostro payment record and serves as the shared reference. Neither system writes into the other's database: Nostro reads and updates platform state only through the Platform API (JSON-RPC `notify_*` methods).

**Two independent signals, one record.** The Anchor Platform's own observer watches the anchor's distribution accounts; a Bridge settlement instruction is not one of them, since Bridge creates it per payment. Funding is therefore never confirmed on a single signal: the Payment watcher reads the payment on Stellar (asset, issuer, amount, memo, destination) and the counterparty's event confirms it (Bridge `funds_received` with the transaction hash for an instruction, the partner's event for a receiving account). Only when both agree does Nostro call `notify_onchain_funds_received` with the hash, and the platform moves the SEP-31 transaction to `pending_receiver`; the platform remains the record of the protocol state. A watcher reading with no matching event, or an event with no matching reading, holds the payment (`HELD_FOR_REVIEW`). Stellar RPC keeps about seven days of history and does not stream, so the watcher polls RPC for real time and Horizon for catch-up after an outage and for thirty-day reconciliation.

**Every adapter behind one interface.** Bridge, Koywe, MoneyGram, Plaid and PI-SPI are separate modules behind the same collection or payout interface, so a change at one cannot affect the others. Webhooks are verified by signature, stored raw and processed idempotently on the partner's event ID.

## 6. Accounts, assets and settlement

### 6.1 Accounts and keys

| Account | Keys held by | Use |
|---|---|---|
| Anchor signing key | DFNS (key shares, never reassembled); policy: signing SEP-10 challenges and callbacks only | Signs SEP-10 challenges and platform callbacks. Holds no funds |
| Bridge settlement instructions (one per payment) | Bridge | Receive the Stellar payment of a SEP-31 sender or a SEP-7 customer, then are converted and paid into the bank's correspondent account |
| Bridge liquidation addresses (one per bank and per asset) | Bridge | Stellar destination of the virtual accounts and of the receiving-account sweeps: each deposit is converted then paid out in currency |
| Receiving accounts (one per bank and per route that needs one: Koywe, MoneyGram) | DFNS; policy: payments to a single allowed destination only (the bank's Bridge liquidation address), SEP-10 challenge signing allowed since it moves no funds | Receive deliveries from partners that cannot pay a per-payment instruction, then are swept within minutes |
| Refund account | DFNS; policy: per-transaction and daily caps, two named approvals | Small USDC float to refund a sender or a customer on Stellar |
| Sender accounts | Payment businesses, customers paying in stablecoin | Fund the payments |

Nostro holds no key that could move a customer's or a bank's funds. Its operational accounts are at DFNS: key shares never leave their enclaves, every signing request goes through the policy engine, and a policy can only be changed by a quorum of administrators. A receiving account can pay only its registered destination: an operator, or an attacker holding their credentials, cannot divert a sweep.

### 6.2 Assets

Two distinct notions. The **accepted asset** is what the payer sends; the **settlement asset** is what the bank's route converts into currency.

| Asset | Network | Issuer | Accepted | Settlement |
|---|---|---|---|---|
| USDC | Mainnet | `GA5ZSEJYB37JRC5AVCIA5MOP4RHTM335X2KGX3IHOJAPP5RE34K4KZVN` | Yes | Yes, through Bridge |
| USDC | Testnet (sandbox) | `GBBD47IF6LWK7P7MDEVSCWR7DPUWV3NY3DTQEVFL4NAT4AQH3ZLLFLA5` | Sandbox | Sandbox |
| EURC | Mainnet | `GDHU6WRG4IEQXM5NZ4BMPKOXHW76MZM4Y2IEMFDVXBSDP6SJY4ITNPP2` | Yes | Yes, through Bridge |
| EURC | Testnet | `GB3Q6QDZYTHWT7E5PVS3W7FUT5GVAFC5KSZFFLPU25GO7VTC3NM2ZTVO` | Sandbox | Sandbox |
| USDT0 | Mainnet (issued on Stellar since 2 September 2026, no testnet) | `GATISXX6BZ6NC7IKQBY37CJD4SOZL3CYZJWXEDG6JVIY4WBS6KXJHN6Q` (contract `CBSJZEIO5C7KC2SF3MKSNXXJSW5G3VTNBX4ATMKUI3B2MR4JKM4R26YF`) | Yes, converted to USDC by Stellar Broker | No |
| XOF | Off chain | `iso4217:XOF`, paid out by PI-SPI | | |

**Why three assets and not just USDC.** USDC alone would be enough technically. Each additional asset solves a precise problem for a precise party:

| Asset | For whom | The problem it solves | What it does not do |
|---|---|---|---|
| USDC | The bank whose correspondent account is in dollars; any payer | Reference asset: converted by Bridge, liquid, available on testnet for the sandbox | A bank that settles in USDC carries the USD/XOF rate between the quote and the payout |
| EURC | The bank in the XOF zone (default settlement asset); customers who pay in euros | The CFA franc is pegged to the euro: settling in EURC removes all exchange risk for the bank. Diaspora transfers arrive in euros and WAEMU banks' correspondent accounts are often in euros: going through USDC would impose two conversions and two spreads instead of none | Nothing more than a euro: a bank whose correspondent is in dollars gains nothing from it |
| USDT0 | The payer: payment businesses and customers who keep their treasury in USDT, the digital dollar many payment businesses in Africa and in emerging markets already hold | Without it, every payment from these payers would go through an exchange before reaching the anchor. With it, they pay in what they hold, converted to USDC inside their own transaction | Never a settlement asset: Bridge does not handle it on Stellar, and the bank never sees it |

An accepted asset widens the circle of payers; a settlement asset reduces the bank's risk. The two choices are independent: a payer in USDT0 can fund a route settled in EURC.

A fourth asset, EURCV from Société Générale-FORGE, may be added later for a partner bank that holds a redemption account at the issuer and prefers a banking counterparty: it is outside this application and would be built at our own cost, with its own receiving account and redemption flow.

Issuer addresses are pinned in configuration and checked on every payment. An asset with the right code but another issuer is rejected: several accounts issue an asset named "USDT0" on Stellar and only the one above is backed by USDT. The Circle addresses are those of Circle's documentation; the USDT0 address is that of the launch page of 2 September 2026 and of usdt0.to, with the contract derived from the asset verified with the Stellar CLI.

### 6.3 Settlement routes

A route binds a payout bank, a corridor, a settlement asset and a conversion mechanism. The bank chooses its settlement asset per route:

| Settlement asset | Conversion into currency | Destination of the Stellar payment | Exchange risk for the bank |
|---|---|---|---|
| USDC | Bridge: USDC on Stellar to USD (Wire, ACH) or EUR (SEPA) in the correspondent account | Bridge settlement instruction created for the payment | USD/XOF between the firm quote and the payout |
| EURC | Bridge: EURC on Stellar to EUR (SEPA) in the correspondent account | Bridge settlement instruction created for the payment | None: fixed EUR/XOF peg |

A SEP-31 sender may pay in USDC, EURC or USDT0. If the asset paid differs from the route's settlement asset, conversion happens before or inside the instruction:

- **USDC paid on an EURC route, or EURC paid on a USDC route**: Bridge converts within the same instruction. A USDC payment on an EURC route is delivered in euros.
- **USDT0 paid**: Bridge does not handle USDT on Stellar. The SEP-38 quote prices the USDT0 to USDC conversion at Stellar Broker's price, and the payer converts before paying: the Partner Portal opens a Stellar Broker session for the quoted amount, with a slippage tolerance set so that the USDC received covers the instruction; the session routes the swap across the DEX and the Soroban pools and the payer's wallet signs each swap transaction through the signing callback; if the price moves beyond the tolerance the session stops. Only once the payer's USDC balance covers the instruction does the portal build the USDC payment to the instruction, which the payer signs within the ten-minute quote. No payment is ever sent to the instruction without the USDC already in the payer's account. The Partner Portal runs both steps in one session (section 10.2); a sender integrating the API without the portal receives the quote and pays in USDC.

### 6.4 Setting up a bank at Bridge

Once, when a bank goes live:

1. Create the bank as a Bridge customer (business verification in the bank's name).
2. Register its correspondent account as a Bridge external account. It is the only allowed conversion destination.
3. Create one Stellar liquidation address per asset (USDC, EURC) to that external account: the destination of the virtual accounts and of the sweeps.
4. Create one virtual account per region, each delivering to the liquidation address:

| Region | The customer pays by | Virtual account | Delivered on Stellar as |
|---|---|---|---|
| Euro area | SEPA Instant (SEPA when instant is unavailable), started by Plaid | IBAN in the bank's name | EURC |
| United Kingdom | Faster Payments, started by Plaid | UK account number in the bank's name | USDC or EURC depending on the route |
| United States | ACH or Wire, pushed by the customer from their bank with the reference | US account and routing numbers in the bank's name | USDC |

5. Verify one settlement instruction end to end with a payment of a few units before activating the route.

### 6.5 One settlement instruction per payment

For each SEP-31 transaction or SEP-7 link, the Bridge adapter creates a Bridge transfer in the bank's name: source `payment_rail: stellar` in the asset received (USDC or EURC), destination the bank's external account (or `EURC` on Stellar for an EURC route paid in USDC). Bridge returns deposit instructions: a Stellar address and a `blockchain_memo` specific to that transfer. The Bank routing service returns them to the Anchor Platform as the payment's `stellar_account_id` and `stellar_memo`. The sender pays Bridge directly; Bridge reports `funds_received` with the Stellar transaction hash, then `payment_submitted` and `payment_processed` with the bank transfer reference. Nostro reconciles three signals: the platform observer, the Payment watcher and the Bridge webhook. For a virtual account, the Bridge activity event carries the incoming transfer reference and the hash of the Stellar delivery; the liquidation address drain carries `deposit_tx_hash`, which closes the loop through to the payout.

```mermaid
%%{init: {"sequence": {"wrap": true, "width": 130, "messageMargin": 12}}}%%
sequenceDiagram
    participant S as Sender
    participant AP as Anchor Platform
    participant N as Nostro core and PI-SPI adapter
    participant B as Bridge
    participant ST as Stellar
    S->>AP: POST /sep31/transactions
    AP->>N: GET /unique-address (signed)
    N->>B: POST /transfers (Stellar source)
    B-->>N: address and blockchain_memo
    N-->>AP: stellar_account_id, stellar_memo
    AP-->>S: instructions, pending_sender
    S->>ST: USDC payment with the memo
    ST-->>N: watcher reads asset, amount, memo
    B-->>N: funds_received with the hash
    N->>AP: notify_onchain_funds_received
    N->>N: FUNDING_CONFIRMED, ledger, outbox
    N->>N: XOF payout via PI-SPI, reference
    N->>AP: notify_offchain_funds_sent, completed
    B-->>N: payment_processed, transfer reference
    N->>N: correspondent reconciliation
```

### 6.6 Receiving accounts and sweeps

Koywe and MoneyGram deliver USDC to an address we give them, with an order ID or a memo, not to a Bridge instruction created per payment. For these two cases, each bank has one receiving account per route at DFNS:

1. The delivery arrives with the payment's memo (MoneyGram) or with the order ID in the partner's event (Koywe). The watcher and the partner's event must agree.
2. The Key service asks DFNS to sign a sweep of the received amount to the only destination the policy allows: the bank's Bridge liquidation address. The request carries the payment ID as its idempotency key.
3. Bridge converts and pays out; the drain carries `deposit_tx_hash`, reconciled to the sweep.

A receiving account's balance must return to zero after each sweep; a residual balance above a threshold opens an exception. A partner that settles several collections in a single Stellar payment provides a settlement report: Nostro links the batch to that transaction and allocates it to each collection; the allocations must equal the on-chain amount exactly, or the whole batch is held.

## 7. Integration 2: SEP-31 receiving anchor connected to PI-SPI

### 7.1 stellar.toml (sandbox, live)

Served at `https://sandbox-api.nostro.finance/.well-known/stellar.toml`:

```toml
VERSION="2.7.0"
NETWORK_PASSPHRASE="Test SDF Network ; September 2015"
SIGNING_KEY="GDS2YVPCIY3UOQDP42LITYLZA6K5SDA7TE3EKWGXV7ZKFKGPEDPVFE7W"
WEB_AUTH_ENDPOINT="https://sandbox-api.nostro.finance/auth"
KYC_SERVER="https://sandbox-api.nostro.finance/sep12"
DIRECT_PAYMENT_SERVER="https://sandbox-api.nostro.finance/sep31"
ANCHOR_QUOTE_SERVER="https://sandbox-api.nostro.finance/sep38"
[DOCUMENTATION]
ORG_NAME="Nostro Testnet Demonstration"
ORG_DESCRIPTION="Synthetic customers, Circle test USDC and PI-SPI virtual money only. No real bank deposits."
[[CURRENCIES]]
code="USDC"
issuer="GBBD47IF6LWK7P7MDEVSCWR7DPUWV3NY3DTQEVFL4NAT4AQH3ZLLFLA5"
is_asset_anchored=false
desc="Circle Testnet USDC. No monetary value."
```

The mainnet file changes the passphrase, the signing key (at DFNS), the domain and the USDC issuer, adds EURC and USDT0 and the organisation's legal information.

### 7.2 Payment endpoints as implemented

| Step | Endpoint | Notes |
|---|---|---|
| Discover | `GET /.well-known/stellar.toml`, `GET /sep31/info`, `GET /sep38/info` | Assets, payout methods, customer requirements |
| Authenticate | `GET /auth`, then `POST /auth` (SEP-10) | The sandbox also offers `/sandbox/auth`, which returns a token and a shared test sending account |
| Register customers | `PUT /sep12/customer`, `GET /sep12/customer?id=` | One sender and one receiver (bank account or mobile money wallet). Both must be `ACCEPTED` |
| Quote | `POST /sep38/quote`, `GET /sep38/quote/{id}` | `sell_asset = stellar:USDC:<issuer>`, EURC or USDT0, `buy_asset = iso4217:XOF`, `sell_amount` or `buy_amount`, never both. Valid for ten minutes |
| Create the payment | `POST /sep31/transactions` | `sender_id`, `receiver_id`, `quote_id`, `amount`. Returns the ID, then `stellar_account_id`, `stellar_memo`, `stellar_memo_type` |
| Pay | The sender pays the asset with the memo | Sandbox: `POST /sandbox/payments/{id}/fund`, where a sponsor account signs and submits |
| Track | `GET /sep31/transactions/{id}` | Until `completed` or `error`. Returns the Stellar transaction link and the PI-SPI reference in `external_transaction_id` |

**Payout methods and beneficiary institutions.** `bank_account` and `mobile_money`. The sandbox institutions are `BIMAO_SANDBOX` (routed to a PI-SPI sandbox bank) and `PI_SPI_EME_CI_SANDBOX` (routed to a sandbox e-money issuer). Production adds one institution code per PI-SPI participant, after a route test, up to the 175 institutions of the BCEAO list of 30 September 2026. Each new institution is a configuration entry, not a new integration.

**Sandbox limits.** 100 to 2,500 whole XOF (0.2 to 5 test USDC), fixed rate of 500 XOF per USDC, no service fee, shared sponsored funding budget (50 payments today, raised to 500 before submission). Production limits come from each bank's mandate and are enforced a second time in Nostro core.

### 7.3 Quotes

- The Anchor Platform calls Nostro's `GET /rate` with `type=indicative` for prices and `type=firm` for quotes, and `context=sep31`.
- In production, a firm rate on a USDC route uses the payout bank's USD/XOF rate plus the route fee, valid for ten minutes; on an EURC route, the fixed peg minus the route fee.
- For a USDT0 quote, the Rate service asks Stellar Broker for the price of the conversion from USDT0 to the expected USDC amount, adds a protection margin, and returns a maximum `sell_amount` in USDT0. The payer spends only what the conversion actually costs; the difference stays in their account.
- A quote is bound to its instructions. Changing the amount, the receiver or the method on a bound quote returns `409`, and the sender requests a new quote.
- Each firm quote reserves XOF coverage capacity for ten minutes. The number of open quotes per account is capped, and the firm reservation (`xof_reserved`) is only made on confirmed funding.

### 7.4 Callbacks implemented by Nostro core

| Callback | Called when | Nostro behaviour |
|---|---|---|
| `GET /customer`, `PUT /customer`, `DELETE /customer` | SEP-12 calls | Stores KYC in the Nostro database, never in the platform's. Returns `NEEDS_INFO`, `PROCESSING`, `ACCEPTED` or `REJECTED`. Receiver data: name, phone, PI-SPI destination (bank account or mobile money wallet). `DELETE` erases the record |
| `GET /rate` | SEP-38 prices and quotes | Indicative or firm rate, fee breakdown, expiry; conversion price for USDT0 |
| `GET /unique-address` | SEP-31 transaction created | Returns the address and memo of the Bridge settlement instruction created for this payment (section 6.5) |
| `POST /event` | Transaction or customer events | Updates the Nostro payment record. Idempotent on event ID and stage |

Every callback received is checked against the platform's signature before any processing; every event is delivered at least once, so every handler is idempotent; state transitions only move forward.

SEP-10 proves control of a Stellar account. The platform is configured with mandatory client attribution and an allow list of domains: only an approved payment business gets a token. Nostro separately checks that the sender is contractually authorised on the route.

### 7.5 Funding confirmed and payment completed

Two distinct milestones, tracked separately:

- **Funding confirmed**: the Stellar payment has arrived on the payment's settlement instruction (or on its route's receiving account), is reconciled, and every check below passes.
- **Payment completed**: PI-SPI confirms that the beneficiary's account is credited. The payment only moves to `completed` at that point.

Checks before any payout. If one fails, the payment is held for review and no payout is sent.

| # | Check | Detail |
|---|---|---|
| 1 | Network | Correct network passphrase and endpoint |
| 2 | Asset | Code and pinned issuer match the route; what counts is the asset received by the destination, not any asset converted beforehand |
| 3 | Destination | This payment's settlement instruction, or its route's receiving account, and no other |
| 4 | Identification | Memo (SEP-31, SEP-7, MoneyGram), transfer reference in the Bridge event or Koywe order ID matches an open payment |
| 5 | Amount | Equals the expected amount, after the partner's stated fees. Underpayments and overpayments are held |
| 6 | Timing | Received before the quote expires |
| 7 | Sender | SEP-31: the authenticated payment business's account. Collections: the expected partner's delivery for this bank |
| 8 | Uniqueness | (transaction hash, operation index) is unique. One Stellar payment funds one payment only |

### 7.6 State mapping

| Nostro payment state | SEP-31 status | Trigger |
|---|---|---|
| `QUOTED` | (no transaction yet) | Firm quote issued |
| `AWAITING_FUNDS` | `pending_sender` | Payment instructions issued |
| `FUNDING_CONFIRMED` | `pending_receiver` | Stellar payment on the settlement instruction, reconciled, checks passed |
| `HELD_FOR_REVIEW` | `pending_receiver` | A check failed. No automatic payout |
| `NEEDS_INFO` | `pending_customer_info_update` | PI-SPI rejected the beneficiary details |
| `PAYOUT_SENT` | `pending_external` | PI-SPI accepted the instruction |
| `PAYOUT_UNCERTAIN` | `pending_external` | PI-SPI result uncertain (timeout). Stays here until verified |
| `COMPLETED` | `completed` | PI-SPI confirms the beneficiary credit |
| `EXPIRED` | `expired` | No funds before the quote expired |
| `REFUND_PENDING` | `pending_stellar` | Refund approved, signed at DFNS, sent on Stellar |
| `REFUNDED` | `refunded` | Refund confirmed on Stellar, `notify_refund_sent` with its hash |
| `FAILED` | `error` | Unrecoverable error |

## 8. Integration 1: collections

### 8.1 Transfers started by Plaid (euro area, United Kingdom)

The customer picks an amount in the Nostro app. Nostro creates a payment with a unique reference and asks Plaid to start a push transfer from the customer's bank to their bank's virtual account for that region, reference included. The customer approves in their own banking app. They never type an IBAN or a reference.

### 8.2 Transfers pushed by the customer (United States)

The customer receives their bank's account number, routing number and reference, and pushes an ACH or Wire transfer themselves from their bank. Bridge reconciles the transfer by the reference. No debit is ever initiated: all customer transfers are pushed (SEPA Instant, Faster Payments, ACH, Wire) and cannot be recalled once the account is credited.

### 8.3 Sequence of a bank-transfer collection

```mermaid
%%{init: {"sequence": {"wrap": true, "width": 130, "messageMargin": 12}}}%%
sequenceDiagram
    participant C as Customer abroad
    participant N as Nostro core and PI-SPI adapter
    participant PL as Plaid
    participant B as Bridge
    participant ST as Stellar
    C->>N: picks an amount
    N->>N: payment and unique reference
    alt euro area or United Kingdom
        N->>PL: push transfer with the reference
        C->>PL: approves in their bank
    else United States
        N-->>C: account, routing, reference
        C->>B: ACH or Wire transfer
    end
    B->>ST: USDC or EURC to the liquidation address
    B-->>N: virtual account activity, reference, hash
    ST-->>N: watcher confirms asset, amount, destination
    N->>N: FUNDING_CONFIRMED
    N->>N: XOF credit via PI-SPI
    B->>B: drain, deposit_tx_hash
    B-->>N: payment_processed, currency paid out
```

Funding is confirmed when the Plaid status (where applicable), the Bridge event and the Stellar transaction agree. The customer's account is credited on confirmed funding, within seconds on instant rails. On a non-instant rail (standard SEPA, Wire), the customer is credited when the stablecoin lands on Stellar, not when the transfer is sent.

### 8.4 Customers paying in USDC, EURC or USDT0

Nostro issues a SEP-7 payment link and a QR code with the destination, asset, amount and a unique memo prefilled. The customer pays in one step from Freighter, xBull or any SEP-7 wallet. On a USDC or EURC route, the destination is the Bridge settlement instruction created for that payment. A customer who holds USDT0 goes through the Partner Portal, which runs the conversion and then the payment to the instruction (section 10.2). The watcher reconciles the memo and the customer is credited the same way.

```text
web+stellar:pay?destination=<instruction address>&amount=100&asset_code=EURC&asset_issuer=GDHU6WRG4IEQXM5NZ4BMPKOXHW76MZM4Y2IEMFDVXBSDP6SJY4ITNPP2&memo=<instruction memo>&memo_type=MEMO_TEXT
```

### 8.5 Collection in Latin America (Koywe)

A customer in Mexico, Brazil, Colombia, Chile, Peru or Argentina picks an amount in the Nostro app. The Koywe adapter requests a quote (`ONRAMP`, local currency to USDC on Stellar) then creates the deal, Koywe's order object, to the bank's receiving account, registered at Koywe as the destination account. The customer pays in local currency through their country's instant rail (PIX, SPEI, PSE or Nequi, Khipu); Koywe delivers USDC on Stellar and reports `order.paid` then `order.completed` with the hash. The watcher and the Koywe event must agree on amount and destination; the payment is reconciled by order ID, then swept to the bank's Bridge liquidation address (section 6.6). Koywe identifies the customer in its own flow; Nostro is the merchant, verified once at account opening.

### 8.6 Cash deposit (MoneyGram Ramps)

A customer without a bank account, or who prefers cash, picks "deposit cash" in the Nostro app. The MoneyGram adapter authenticates with MoneyGram through SEP-10 using the bank's receiving account, opens a SEP-24 deposit transaction for that account with the payment's memo, and shows the MoneyGram flow inside the app: the customer identifies themselves with MoneyGram, receives a reference code, and deposits the cash at a MoneyGram location that offers cash deposit. MoneyGram delivers USDC to the receiving account with the memo; Nostro tracks the SEP-24 transaction to `completed`, the watcher confirms, and the receiving account is swept to Bridge. MoneyGram performs all identification of the depositor; Nostro neither sees nor stores their documents.

```mermaid
%%{init: {"sequence": {"wrap": true, "width": 130, "messageMargin": 12}}}%%
sequenceDiagram
    participant C as Customer
    participant N as Nostro core, DFNS Key service, PI-SPI adapter
    participant MG as MoneyGram Ramps
    participant ST as Stellar
    participant B as Bridge
    C->>N: "deposit cash", amount
    N->>MG: SEP-10 then SEP-24 deposit (USDC, memo)
    MG-->>N: flow URL, transaction ID
    N-->>C: MoneyGram flow inside the app
    C->>MG: identification, reference code
    C->>MG: cash deposit at the location
    MG->>ST: USDC to the receiving account, memo
    ST-->>N: watcher confirms asset, amount, memo
    N->>MG: GET /transaction, completed, hash
    N->>N: FUNDING_CONFIRMED
    N->>N: XOF credit via PI-SPI
    N->>ST: sweep signed at DFNS (single destination)
    B-->>N: drain, deposit_tx_hash, currency paid out
```

## 9. Refunds and orphaned funds

A refund is a Stellar payment in its own right, with its own state machine. It leaves Nostro's refund account at DFNS for the sender's account, with the original memo or the `refund_memo` provided. The DFNS policy on this account requires two named approvals (compliance and treasury), applies a per-transaction and a daily cap, and refuses any signature outside these rules: a refund can be neither issued by one person nor exceed the float. The float is replenished from Nostro's own account, never from the banks' funds.

Cases covered: quote expired before funds arrived, underpayment or overpayment not regularised, beneficiary rejected by PI-SPI without correction, wrong asset or unknown memo on an instruction or a receiving account, partner batch that does not allocate. For each case, an "orphaned funds" runbook describes how to find the payment (observer, watcher, Bridge drains, Koywe and MoneyGram events), who authorises the refund, the return payment, the ledger entry and the message to the sender. The runbook is rehearsed on testnet before any mainnet launch.

## 10. Partner Portal and Bank Console

### 10.1 Partner Portal (Stellar Wallets Kit)

The Partner Portal replaces the sandbox helpers. A payment business signs in with its own Stellar wallet, registers its customers, gets quotes and funds its payments by signing the transfer itself. Nostro never touches the partner's keys.

- React and Vite application, testnet and mainnet environments. No Soroban contract written by Nostro: the system relies on classic payments, the SEPs and the existing contracts of Circle and LayerZero.
- Stellar Wallets Kit v2 provides Freighter, xBull and the other wallets of the kit through one interface.

```ts
import { StellarWalletsKit, Networks } from "@creit-tech/stellar-wallets-kit";
import { defaultModules } from "@creit-tech/stellar-wallets-kit/modules/utils";

// v2 is a static singleton: init once, then call static methods
StellarWalletsKit.init({ modules: defaultModules(), network: Networks.TESTNET });
// authModal() opens the wallet picker and returns the chosen address
const { address } = await StellarWalletsKit.authModal();

// SEP-10: sign the anchor's challenge with the partner's wallet
const { transaction } = await fetch(`${ANCHOR}/auth?account=${address}`).then(r => r.json());
const { signedTxXdr: signedChallenge } = await StellarWalletsKit.signTransaction(transaction);
const { token } = await fetch(`${ANCHOR}/auth`, {
  method: "POST", headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ transaction: signedChallenge }),
}).then(r => r.json());

// Funding: build the payment to stellar_account_id with stellar_memo, then sign it
const fundingXdr = buildPayment(address, payment.stellar_account_id, payment.stellar_memo, payment.amount_in, payment.asset);
const { signedTxXdr } = await StellarWalletsKit.signTransaction(fundingXdr);
await submitToRpc(signedTxXdr);
```

### 10.2 Paying in USDT0 (Stellar Broker)

When the partner chooses to pay in USDT0, the portal asks the Rate service for the quote, which carries the conversion price returned by Stellar Broker and the maximum USDT0 to spend. The portal then opens a Stellar Broker session: USDT0 sold from the partner's account, routed across the DEX and the Soroban pools, with a slippage tolerance set so that the USDC received covers the instruction. The partner's wallet signs each swap transaction through the session's signing callback; the session reports its progress and stops if the price moves beyond the tolerance; the USDC lands in the partner's own account. The portal then builds the plain USDC payment to the instruction's address and memo, and the partner signs it. Before each signature, the portal checks the network passphrase, the pinned issuers, the maximum to spend and the trustlines; it never sends USDT0 to the instruction and never sends the payment before the USDC is in the account. Both steps fit inside the ten-minute quote; if the second step does not happen, the partner simply keeps the USDC.

### 10.3 Paying from another chain (CCTP V2 and USDT0)

A payment business that holds its USDC on Ethereum, Base, Arbitrum or Solana, or its USDT on Ethereum or another USDT0 chain, does not need to go through an exchange. The portal offers "pay from another chain": it connects the source-chain wallet (wagmi for EVM chains, wallet adapter for Solana) next to the partner's Stellar wallet, and runs the transfer to the partner's own Stellar account, which then pays the instruction as in 10.1 or 10.2.

- **USDC through CCTP V2.** The portal calls `depositForBurnWithHook` on the source chain with `mintRecipient` and `destinationCaller` set to Stellar's `CctpForwarder` contract (domain 27) and the partner's Stellar account in the hook data, after checking its USDC trustline. Circle attests the burn; the portal submits the message and attestation to `mint_and_forward`, which mints native USDC and hands it to the partner in a single invocation. A `mintRecipient` that were a `G…` account would lock the funds with no recourse: the portal never leaves that field free. Amounts travel in six decimals in the message and are scaled to Stellar's seven on arrival, so the full amount burned is minted. CCTP carries USDC; EURC from another chain is not supported towards Stellar today.
- **USDT through USDT0.** The portal calls `send` on the source chain's USDT0 OFT contract towards Stellar, after `quote_oft`: the receipt (`amount_received_ld`) is authoritative, because the OFT works in six shared decimals and truncates the rest. The USDT0 lands on the partner's Stellar account (trustline checked), then the portal chains into the USDT0 payment of section 10.2.

In both cases the portal tracks the operation until it lands on Stellar (Circle attestation, LayerZero Scan), shows the hash of each step, and only creates the Bridge instruction once the funds are on Stellar, so that the ten-minute firm quote does not run during the transfer.

```mermaid
%%{init: {"sequence": {"wrap": true, "width": 130, "messageMargin": 12}}}%%
sequenceDiagram
    participant PB as Payment business
    participant PP as Partner Portal
    participant SRC as Source chain and attestation
    participant ST as Stellar
    participant AP as Anchor Platform
    PB->>PP: "pay from another chain"
    PP->>PP: checks the partner's trustline
    PB->>SRC: depositForBurnWithHook (CCTP) or send (OFT)
    SRC-->>PP: Circle attestation or DVN verification
    PP->>ST: mint_and_forward or OFT delivery
    PP->>AP: POST /sep38/quote, POST /sep31/transactions
    AP-->>PP: address and memo of the instruction
    PB->>ST: USDC payment, after USDT0 conversion if needed
```

### 10.4 Bank Console

Web application on the Bank Operations API, with no wallet connection:

- per-payment view: collections (by source: bank transfer, Koywe, MoneyGram, stablecoin, SEP-31), XOF payouts, Bridge conversions and currency received in the correspondent account, XOF position usage, exceptions
- approval of the standing mandate and its changes (limits, routes, settlement asset per route, enabled collection sources)
- daily reconciliation reports and exception handling

## 11. Ledger, controls and data

### 11.1 Main tables

| Table | Key columns |
|---|---|
| `banks` | `id`, `name`, `network`, `bridge_customer_id`, `correspondent_external_account_id`, `koywe_destination_account_id`, `pispi_participant_code`, `status` |
| `settlement_routes` | `bank_id`, `corridor`, `settlement_asset`, `conversion` (`bridge`, `issuer_redemption`), `liquidation_address_id`, `receiving_account_id`, `status` |
| `receiving_accounts` | `id`, `bank_id`, `route_kind` (`KOYWE`, `MONEYGRAM`), `stellar_address`, `dfns_wallet_id`, `allowed_destination`, `status` |
| `virtual_accounts` | `bank_id`, `region`, `bridge_virtual_account_id`, `currency`, `destination_asset` |
| `mandates` | `bank_id`, `routes`, `sources`, `per_tx_limit`, `daily_limit`, `xof_account_ref`, `approved_by`, `valid_from`, `valid_to` |
| `payments` | `id`, `bank_id` (payout bank), `route_id`, `beneficiary_institution`, `flow` (`SEP31`, `BANK_TRANSFER`, `STABLECOIN`, `KOYWE`, `MONEYGRAM`), `sep31_tx_id`, `plaid_payment_id`, `partner_order_id`, `reference`, `memo`, `asset_paid`, `asset_received`, `amount_expected`, `amount_out_xof`, `quote_id`, `state`, `version` |
| `settlement_instructions` | `payment_id`, `bridge_transfer_id`, `stellar_address`, `memo`, `state`, `deposit_tx_hash`, `fiat_reference`, `fiat_amount` |
| `sweeps` | `id`, `receiving_account_id`, `payment_ids`, `amount`, `dfns_request_id`, `stellar_tx_hash`, `drain_id`, `state` |
| `stellar_receipts` | `tx_hash`, `op_index`, `ledger`, `from`, `to`, `asset`, `amount`, `memo`, `payment_id`. Unique on (`tx_hash`, `op_index`) |
| `payouts` | `id`, `payment_id`, `pispi_reference`, `idempotency_key` (unique), `state`, `attempts` |
| `refunds` | `id`, `payment_id`, `destination_account`, `memo`, `dfns_request_id`, `approvals`, `stellar_tx_hash`, `state` |
| `ledger_accounts`, `ledger_entries` | Double-entry journal, append-only |
| `outbox` | `id`, `topic`, `payload`, `available_at`, `locked_by` |

### 11.2 Ledger accounts per bank

| Account | Currency | Meaning |
|---|---|---|
| `settlement_in_transit` | USDC / EURC | Stellar payments received by Bridge or by a receiving account, not yet converted |
| `payout_obligation` | USDC / EURC | Received for payouts not yet delivered in XOF |
| `fiat_receivable` | EUR / USD | Owed by Bridge or by the issuer to the bank, payout in progress |
| `fiat_due_to_bank` | EUR / USD | Counterpart of the conversion: what the bank should receive for this payment |
| `fiat_settled` | EUR / USD | Credited to the correspondent account, reconciled by reference |
| `xof_available` | XOF | The bank's XOF position available for payouts |
| `xof_reserved` | XOF | Reserved for payouts in progress |
| `xof_paid_out` | XOF | Paid to beneficiaries |
| `fx_and_partner_fees` | EUR / USD | Gap between the stablecoin amount and the currency credited |
| `held_for_review` | any | Payments that failed a check |

A USDT0 payment has no USDT0 account: the conversion happens in the payer's own wallet before the payment, and the ledger records the USDC received by the instruction, as for any other USDC payment.

### 11.3 Example: 100 EURC collected, 1 EUR = 655.957 XOF

| Step | Debit | Credit |
|---|---|---|
| 1. Funding confirmed | `settlement_in_transit` 100 EURC | `payout_obligation` 100 EURC |
| 2. XOF reserved | `xof_reserved` 65,596 XOF | `xof_available` 65,596 XOF |
| 3. PI-SPI confirms the credit | `xof_paid_out` 65,596 XOF | `xof_reserved` 65,596 XOF |
| 4. Bridge converts (EURC journal) | `payout_obligation` 100 EURC | `settlement_in_transit` 100 EURC |
| 4b. Bridge converts (EUR journal) | `fiat_receivable` 100 EUR | `fiat_due_to_bank` 100 EUR |
| 5. Correspondent credit reconciled | `fiat_settled` 99.90 EUR and `fx_and_partner_fees` 0.10 EUR | `fiat_receivable` 100 EUR |

After step 5, this payment's flow accounts (`settlement_in_transit`, `payout_obligation`, `xof_reserved`, `fiat_receivable`) are back to zero; `fiat_settled` carries the currency the bank actually received and `fiat_due_to_bank` what it was owed, the gap sitting in `fx_and_partner_fees`. Each journal balances in a single currency. Nostro's service fee is billed to the bank separately and does not reduce the flow. Every payment is covered by one settlement instruction or one sweep, and only one.

### 11.4 Controls against double payouts

Already in the sandbox:

- Payment creation is idempotent: the same request with the same quote and customer IDs returns the same payment, changed instructions return `409`.
- Funding is idempotent: the funding record keeps the signed transaction and reconciles its hash, so replaying the same ID does not send twice.
- When a result is uncertain (timeout, `409` awaiting reconciliation), the existing record is reconciled instead of creating a new one.

Additions for production:

- The payment state and an outbox row are written in a single database transaction before any external call. Workers claim rows with `SELECT … FOR UPDATE SKIP LOCKED`.
- Every PI-SPI instruction carries the payment ID as its idempotency key, unique in the database. Every Bridge transfer, every Koywe order and every DFNS signing request carries the payment, sweep or refund ID as its idempotency key.
- These controls reduce the risk of duplicates inside Nostro. The end-to-end outcome also depends on how PI-SPI handles a repeated instruction. An uncertain result therefore stays `PAYOUT_UNCERTAIN` until Nostro has queried PI-SPI by reference. It is never resent blindly.

### 11.5 Other controls

- Mandate enforcement before every payout: active mandate, authorised route and source, limits respected, XOF available. If XOF is missing, the payment waits and the bank is alerted. Nostro never funds it.
- API credentials: the Bridge, Koywe, Plaid and DFNS keys have minimal permissions, live in a secrets manager, are used only by the adapters, and are rotated. A service's DFNS credentials only allow the signing requests its policy permits; human approvals go through passkeys. Every call to a partner is logged with the bank, the mandate and the user or rule that triggered it.
- Bank isolation: every row carries `bank_id` and `network`. PostgreSQL row-level security applies to per-bank tables, and the Bank Operations API derives `bank_id` from the authenticated session.
- Data: no personal data on chain. KYC data stays in the Nostro database, encrypted at rest, never in the platform's. MoneyGram and Koywe keep the documents of their own flows; Nostro only receives the status.

### 11.6 Daily reconciliation

A seven-way reconciliation per bank per day (the Plaid leg is outside the scope of this application, six legs in the deliverables): Plaid statuses, Bridge transfers and drains, Koywe orders, MoneyGram SEP-24 transactions, Stellar payments seen by the platform and by the watcher (Horizon for the last thirty days, receiving accounts included), PI-SPI settlement statements, correspondent account credits. Each break opens an exception in the Bank Console with an owner and a status. An unexplained break on a route suspends new instructions on that route until resolved.

## 12. Threat model and monitoring plan

Attacker assumption: they control every argument, the order and timing of Stellar transactions and HTTP calls, every account except those that sign at our end or at our partners', and can replay any message they have observed.

| Category | Threat | Mitigation |
|---|---|---|
| Spoofing | Forged platform callback or Bridge, Koywe or Plaid webhook | Signature checked on every callback and webhook, timestamp and event ID, replays rejected |
| Spoofing | An unapproved account obtains a SEP-10 token | Mandatory client attribution and domain allow list in the platform, contractual sender check per route in Nostro core |
| Spoofing | Asset with the right code but the wrong issuer (several "USDT0" circulate) | Pinned issuers, check 2 before any payout, verification in the portal before signing |
| Spoofing | Fake MoneyGram or Koywe flow shown to the customer | Partner domains pinned, flow URL taken from the authenticated SEP-24 response or the Koywe API, never typed |
| Tampering | Reused memo or memo collision | One memo per instruction or per deposit, unique in the database; one Stellar payment funds one payment only (check 8) |
| Tampering | Manipulation of the rate returned by `GET /rate` or of the Stellar Broker price | Firm rate signed and stored with the quote, bounds against the indicative rate and a second price source, alert on deviation |
| Tampering | USDT0 conversion executed at a degraded price (liquidity moved at transaction time) | Session slippage tolerance set so that the USDC received covers the instruction: the session stops beyond it, and no payment is sent without the USDC in the payer's account |
| Tampering | CCTP transfer to a wrong recipient, funds minted with no owner | `mintRecipient` and `destinationCaller` always the `CctpForwarder`, real recipient in the hook data, validated as a strkey; trustline checked before the burn |
| Tampering | USDT0 amount truncated to the six shared decimals | `quote_oft` before sending, `amount_received_ld` receipt compared with the expected amount |
| Tampering | Payment after `expires_at` to force a refund at today's rate | Check 6: funds received after expiry go to `EXPIRED` then refund of the amount received, never a payout at the new rate |
| Tampering | Replayed PI-SPI instruction | Unique idempotency key per payment, `PAYOUT_UNCERTAIN` queried by reference before any retry |
| Tampering | Partner settlement report that does not match the on-chain amount | Exact allocation or whole batch held, exception opened |
| Repudiation | Disagreement between the bank and Nostro on a payment | Append-only double-entry ledger, Stellar hash, PI-SPI reference and transfer reference on every payment, daily report |
| Information disclosure | Personal data exposed | Nothing on chain, KYC encrypted at rest in the Nostro database, `DELETE /customer`, row-level security per bank, MoneyGram and Koywe documents never received |
| Information disclosure | API key or secret in the code | Secrets manager, minimal permissions, scheduled rotation, `.env` excluded from the repository |
| Denial of service | Exhaustion of a bank's firm quotes | Rate limit on `POST /sep38/quote` and cap on open quotes per account, XOF reservation only on confirmed funding |
| Denial of service | Bridge, Koywe, MoneyGram, DFNS or PI-SPI outage | Payments in `AWAITING_FUNDS` or `PAYOUT_UNCERTAIN` with no automatic action, stall alerts by status, no new instruction on a route in incident; an unsigned sweep stays on the receiving account, whose policy forbids any other outflow |
| Denial of service | Watcher down for more than seven days | Horizon catch-up, watcher lag alert; no funding is confirmed meanwhile, since the counterparty's event alone never suffices |
| Elevation of privilege | A Nostro operator tries to direct a conversion or a sweep anywhere but the bank's destination | The only destination registered at Bridge is the bank's external account; the DFNS policy of a receiving account allows a single destination; a policy only changes by administrator quorum |
| Elevation of privilege | A service's DFNS credentials stolen | They only allow the requests the policy permits; any signature outside the rules is refused and alerted; human approvals are passkeys |
| Elevation of privilege | A bank's session reading another bank's data | Row-level security, `bank_id` derived from the session |
| Elevation of privilege | Compromise of the refund account | Per-transaction and daily caps in the policy, two named approvals, alert on any outflow without a refund record |

What the platform and the network rule out: a Stellar payment in a closed ledger cannot be reversed by the sender, and all customer transfers are pushed, so never recallable by Nostro or the bank. What the model does not rule out: a CCTP or USDT0 transfer whose source chain is itself in incident waits for attestation; no firm quote runs during that time.

**Monitoring plan.** Alerts on: watcher lag, held payments, Stellar payments with no matching instruction or expected deposit, residual balance on a receiving account, refused DFNS signing request, PI-SPI errors, low XOF position, Bridge transfer in `returned` or `error`, Koywe order or MoneyGram transaction in error, drain without a reconciled `deposit_tx_hash`, outflow from the refund account without a refund record, reconciliation break, deviation between the Stellar Broker price and the second source, SEP-31 status timeouts (`pending_sender` 30 minutes, `pending_receiver` 5 minutes, `pending_external` 1 hour), SEP-10 signature failure rate, volume of tokens issued. The `stellar-anchor-tests` suite runs weekly against production with a test account.

## 13. Business model

Nostro bills each bank a subscription and a per-payment fee, outside the flow: the amount converted and paid out is never reduced by Nostro's fee. On a SEP-31 route, the route fee included in the firm quote compensates the payout bank for its XOF position and the exchange; the payment business sees this fee in `fee_details` before paying. Bridge, Koywe and MoneyGram conversion fees are those of their contracts with Nostro, passed to the bank at cost or carried by the customer in the displayed price. The cost of the USDT0 to USDC conversion is in the payer's quote. Stellar network fees are paid by the sender on each payment and by Nostro on sweeps and refunds. No margin is taken on exchange: a euro route has none, a dollar route applies the bank's rate.

## 14. Legal structure and compliance roles

| Flow | Obliged entity | Data collected | Control |
|---|---|---|---|
| SEP-31 sender | The payment business, regulated in its jurisdiction, identifies its customer; Nostro checks that the partner is contracted and regulated | SEP-12 sender: name, address, date of birth, ID depending on the corridor | Sanctions screening of the sender at registration and on every payment above the threshold |
| PI-SPI beneficiary | The payout bank (BCEAO-licensed institution) under its mandate; Nostro collects on its behalf | SEP-12 receiver: name, phone, destination account or wallet | Sanctions screening of the beneficiary, the bank's rules |
| Customer by bank transfer (euro area) | DiPocket UAB, e-money institution licensed by the Bank of Lithuania, for the existing payment relationship; Bridge Building Sp. z o.o. for the virtual accounts | Originating bank's KYC, payment reference | The bank's business verification at Bridge |
| Customer by bank transfer (United Kingdom, United States) | Bridge (Bridge Building Inc. in the United States) | Payment reference | The bank's business verification at Bridge |
| Customer in Latin America | Koywe, an operator registered or authorised in its countries of operation, identifies the payer; Nostro is the verified merchant | Order and customer status, never the documents | Nostro's business verification at Koywe |
| Customer in cash | MoneyGram, a licensed money transfer company, identifies the depositor in its flow | SEP-24 transaction status, never the documents | MoneyGram Ramps access agreement |
| Custody of operational accounts | DFNS provides the signing technology; the funds on the receiving accounts belong to the bank, those on the refund account to Nostro | Log of requests and approvals | Quorum policies, the provider's certifications |
| Partner bank | CAURI SAS (Nostro), under the bank's written mandate | Business verification, signed mandate | Onboarding at Bridge, Koywe and MoneyGram in the bank's or Nostro's name depending on the partner |

The travel rule applies to SEP-31 payments between regulated counterparties, with no threshold in the European Union (the EUR 1,000 threshold only concerns the verification of self-hosted addresses): the sender and receiver data collected through SEP-12 is transmitted with the payment and kept at Nostro and at the payout bank. Sanctions screening is done by a specialised provider (for example ComplyAdvantage) on every SEP-12 record and every payment, with periodic rescreening.

**Transitory holding.** On routes where the payer pays the Bridge instruction directly (USDC, EURC, USDT0 converted inside the transaction), Nostro holds stablecoins at no point. On the Koywe and MoneyGram routes, a receiving account operated by Nostro on the bank's behalf, at DFNS, with a single destination, carries the funds during the minutes between delivery and sweep or redemption. The status of this transitory holding under the MiCA regulation and the PSAN regime is the subject of an opinion from our counsel; these routes are only activated once that opinion is given, and the direct-instruction model, which does not depend on it, is the launch model.

## 15. Evidence

End-to-end testnet run, 20 October 2026:

| Field | Value |
|---|---|
| Flow | SEP-31 funded in Circle testnet USDC, paid out by the PI-SPI sandbox |
| Amount | 0.2 testnet USDC funded, 100 virtual XOF paid out |
| Payment ID (SEP-31 transaction) | `ccb5098c-5e41-416c-b26c-b176bd29639a` |
| Stellar transaction | `bac4334fa079bc29b2df2e299b270b0fdf745c71fc71e6fa7f8c3fbcb158d5ef` |
| PI-SPI payout reference | `ESNB99920261020084255MkWRyTdaG1rJiL` |
| Completed at | 08:44:42 UTC |
| Final status | `completed` |

No real money moved. Stellar testnet is reset every quarter (next reset on 16 December 2026): the durable evidence is the sandbox itself, which anyone can replay, and the signed result (transaction XDR and `completed` response) archived in the repository after each run. USDT0 has no testnet: its journey is proven with transfers of a few cents on mainnet, hashes published.

Try it: [six-step quickstart](https://nostro.mintlify.site/quickstart) · [cURL walkthrough](https://nostro.mintlify.site/curl-walkthrough) · [sandbox scope](https://nostro.mintlify.site/about-sandbox) · [limits and errors](https://nostro.mintlify.site/limits-and-errors) · [stellar.toml](https://sandbox-api.nostro.finance/.well-known/stellar.toml)

## 16. Scope and what comes next

**In scope for this application.** Moving the anchor to production (Anchor Platform 5.0, quotes in three assets, ledger, outbox, Bank routing service, Payment watcher, `stellar-anchor-tests`); custody of the operational accounts at DFNS with the Refund service; Bridge adapter (per-payment settlement instructions, virtual accounts, drains and webhooks); Koywe adapter and MoneyGram adapter with the receiving accounts and their sweeps; Partner Portal with Stellar Wallets Kit, SEP-7 links, USDT0 conversion through Stellar Broker, payments from another chain through CCTP V2 and USDT0; Bank Console and reconciliation; threat model and monitoring plan; mainnet launch, first settlement route, collections in production, integration guide. The routes that use a receiving account (Koywe, MoneyGram) go to production once our counsel's opinion on transitory holding is given (section 14); their build and testnet rehearsal do not wait for it.

**Out of scope.** The existing SEPA collection at DiPocket and Plaid initiation, which work without Stellar; hosting; identity verification and screening in live conditions, which are regulatory prerequisites; production PI-SPI participation, a commercial prerequisite obtained under the payout bank's sponsorship; the commercial onboarding of each bank at Bridge, and of Nostro at Koywe and MoneyGram; subscriptions to the partners' services.

**Next, with no funding requested.** Activating PI-SPI institutions route by route, starting with Senegal and Côte d'Ivoire; an EURCV route (Société Générale-FORGE) for a partner bank that holds a redemption account at the issuer, at our own cost; new source chains as CCTP and USDT0 deployments grow; cash collection on the way out (the beneficiary withdraws at MoneyGram) if a bank asks for it; no Soroban contract is planned, the system relies on classic payments, the SEPs and the existing contracts of Circle and LayerZero.

**Dependencies and decision dates.** Tranches 1 and 2 depend on no counterparty: every deliverable runs on testnet, in the Anchor Platform and in the Bridge, Koywe and MoneyGram test environments, with public acceptance tests. The external dependencies sit in tranche 3, each with a decision date and a fallback. Production PI-SPI sponsorship: BIMAO is the sponsor bank and the sponsorship agreement is being finalised; if it is not live by 20 March 2027, deliverable 3.1 ships with payouts to accounts held at BIMAO, credited by the bank itself, and the PI-SPI leg to other institutions is activated when sponsorship is live. Bridge: commercial proposal received, to be concluded before 31 January 2027; tranches 1 and 2 only need the sandbox, and any change of settlement provider would be submitted to the Stellar Community Fund first. Koywe and MoneyGram: integrated in their test environments in tranche 2 regardless, with the production onboarding started in parallel; without a production account by 28 February 2027, the route leaves deliverable 3.2 with its budget share. Counsel's opinion on transitory holding (section 14): commissioned, expected before 15 February 2027; it only gates the two receiving-account routes, the direct-instruction routes being the launch model. The status of each line is reported with tranches 1 and 2.

## 17. Versions

Stellar protocol 29 (mainnet, October 2026); `stellar/anchor-platform` 5.0.0 (23 October 2026); `@stellar/stellar-sdk` 16 on Node.js 22; `@creit-tech/stellar-wallets-kit` 2 (JSR); PostgreSQL 16; Bridge API v0; DFNS API and TypeScript SDK; CCTP V2 on Stellar (domain 27, contracts `TokenMessengerMinter` `CAE2G5Z77UP7GYPYGFOWFGW7C7J6I4YP2AFGSADRKQY62SYUFLPNFTXL`, `MessageTransmitter` `CACMENFFJPJMSDAJQLX4R7K3SFZIW2LJSE3R2UMLGSWHFHS353FVXAZV`, `CctpForwarder` `CBZL2IH7F6BIDAA3WBNXYKIXSATJGMSW7K5P5MJ6STX5RXN47TZJDF5T`); USDT0 on Stellar (LayerZero V2 OFT, live since 2 September 2026); Stellar Broker API; Koywe API (quotes, deals, webhooks); MoneyGram Ramps through SEP-24; PI-SPI participant list of 30 September 2026; issuer and contract addresses verified on 7 November 2026.

## References

- [Stellar Anchor Platform](https://developers.stellar.org/platforms/anchor-platform/admin-guide) · [SEP-31](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0031.md) · [SEP-38](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0038.md) · [SEP-24](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0024.md) · [SEP-12](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0012.md) · [SEP-10](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0010.md) · [SEP-7](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0007.md)
- [Stellar Wallets Kit](https://stellarwalletskit.dev/) · [Stellar Broker](https://github.com/stellar-broker) · [DFNS](https://docs.dfns.co)
- Bridge: [transfers](https://apidocs.bridge.xyz/platform/orchestration/transfers/transfer) · [virtual accounts](https://apidocs.bridge.xyz/platform/orchestration/virtual_accounts/virtual-account) · [liquidation addresses](https://apidocs.bridge.xyz/platform/orchestration/liquidation_address/liquidation_address) · [payment routes and supported blockchains](https://apidocs.bridge.xyz/get-started/introduction/what-we-support/payment-routes)
- Cross-chain: [CCTP, Stellar contracts](https://developers.circle.com/cctp/references/stellar-contracts) · [USDT0 on Stellar](https://usdt0.to/ecosystem/stellar) · [LayerZero, 2 September 2026: endpoint on Stellar live, led by USDT0](https://layerzero.network/blog/layerzero-endpoint-on-stellar-usdt0) · [LayerZero, Stellar](https://docs.layerzero.network/v2/developers/stellar/overview)
- Collections: [Koywe documentation](https://docs.koywe.com) · [MoneyGram Ramps](https://developer.moneygram.com/)
- [Circle: USDC addresses](https://developers.circle.com/stablecoins/usdc-contract-addresses) · [Circle: EURC addresses](https://developers.circle.com/stablecoins/eurc-contract-addresses) · [Société Générale-FORGE: EURCV white paper](https://www.sgforge.com/wp-content/uploads/2025/10/EURCV-White-Paper_iXBRL_202510.html)
- [PI-SPI, BCEAO overview](https://developer.pispi.bceao.int/guides/vue-ensemble) · [BCEAO communiqué of 2 October 2026: 175 connected participants (PDF)](https://www.bceao.int/sites/default/files/2026-10/Communiqu%C3%A9%20du%202%20octobre%202026.pdf)
