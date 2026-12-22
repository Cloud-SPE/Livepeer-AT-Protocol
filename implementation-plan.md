# Building the Livepeer Operator-Owned Telemetry Platform: Implementation Plan

*An implementation plan for the [Operator-Owned Telemetry proposal](README.md): what to build, who runs it, in what order, and how we will know it works.*

*Status: proposal for discussion. Last updated 22 December 2026.*

**Companion documents:** [Proposal](README.md) · [AT Protocol primer](at-protocol-primer.md) · [A. Record schemas](appendix-a-record-schemas.md) · [B. Change list](appendix-b-change-list.md) · [C. Decisions and open questions](appendix-c-decisions-and-open-questions.md) · [D. Sequence diagrams](appendix-d-sequence-diagrams.md)

---

## Summary

**What we build.**
- **The telemetry agent.** One Go binary that every publisher runs: orchestrators, gateways, applications and probers. It reads data its party already has, builds window summaries, signs each record, and publishes them to the party's repository. In a second mode it serves an *attested discovery view*: runner inventory filtered and ordered by the scores and labels its operator trusts, in livepeer-node's `/discovery` format.
- **An aggregation stack.** A chain indexer extracted from Batteries, a Livepeer-scoped relay, verified sync with Tap, an identity service, a warehouse, a corroboration engine and a public API, in a new repository.
- **A scorer and a labeler.** The scorer publishes `lr-v1`, with a daily recompute check. The labeler publishes capability, certificate, mismatch and host-abuse labels.
- **A prober.** An ordinary Builder Core application, so it measures what an application would get.
- **History.** Mirrors and a cold archive.

**What already exists.** Most of the data:
- livepeer-node's metrics per app registration and runner, released in v1.0.7;
- the remote signer's event for every signing, which already carries the rand hash;
- Batteries' ledger and its matching of on-chain redemptions;
- Builder Core's attempt outcomes, call timings and cost classes, and its events feed, released in v0.4.0.

The SDK already tries runners in the order discovery returns them. Builder Core, the signer and the discovery service all accept a `/discovery` source. Scores can therefore reach selection without changing any of them.

**What needs upstream changes.** Five changes to livepeer-node and Batteries, each useful on its own ([Appendix B §B.11](appendix-b-change-list.md#b11-proposing-the-upstream-changes)). Phase A0 needs none of them. Phase A1 adds them as they land.

**How it is delivered.** In ten steps, each of which ships something a participant can use and ends on a test with numbers ([§12.2](#122-steps-and-exit-tests)). The phases A0, A1, B and C name what the system does; the steps are how it gets there.

**Where the risk is.** Not throughput: at ten times today's network, the whole system writes about two records per second. The risks are:
- identity: binding every record to an on-chain participant;
- correctness, shown by parity with each participant's own records;
- adoption by applications, which may choose not to publish;
- upstream review, which nobody in the pilot controls;
- concentration: of traffic, if many applications follow the same labels, and of infrastructure, while Cloud SPE runs most of it.

**Who runs infrastructure.**
- Each publisher runs one agent and owns a repository.
- Cloud SPE runs the first relay, indexer, aggregator, scorer, labeler, community repository host and mirror.
- The Network Engineering SPE runs the selection policy plugin and onboards applications.
- A second operator should run the second relay, mirror and scorer within Phase A.
- The Foundation or a contracted SPE should hold the treasury-funded cold archive.
- Whoever controls the `livepeer.network` domain must publish the Lexicons.

[§9](#9-who-runs-what) has the full table.

---

## Contents

1. [What exists today](#1-what-exists-today)
2. [What the stack means for the design](#2-what-the-stack-means-for-the-design)
3. [Target architecture](#3-target-architecture)
4. [Identity](#4-identity)
5. [Records and Lexicons](#5-records-and-lexicons)
6. [Corroboration engine](#6-corroboration-engine)
7. [Scoring and selection](#7-scoring-and-selection)
8. [Privacy and commercial confidentiality](#8-privacy-and-commercial-confidentiality)
9. [Who runs what](#9-who-runs-what)
10. [The Cloud SPE aggregator deployment](#10-the-cloud-spe-aggregator-deployment)
11. [Scale](#11-scale)
12. [Delivery plan](#12-delivery-plan)
13. [Verification and quality gates](#13-verification-and-quality-gates)
14. [Risks](#14-risks)
15. [Open decisions for the plan owner](#15-open-decisions-for-the-plan-owner)

---

## 1. What exists today

The plan builds on livepeer-node, Clearinghouse Batteries, Livepeer Builder Core and the Python gateway SDK, at the commits listed under [Sources](#sources).

### 1.1 livepeer-node

livepeer-node provides the orchestrator, the remote signer, a standalone discovery service, a redeemer, a reward caller and a chain tool. Every listener binds to loopback by default: the orchestrator's public HTTP on 127.0.0.1:8935 and its metrics on 127.0.0.1:8936, the signer on 127.0.0.1:8937, and the discovery service on 127.0.0.1:8939.

| Area | What exists | Gap for this plan |
|---|---|---|
| Orchestrator metrics | Released in v1.0.7, per app registration and runner: calls by outcome, response-header latency, call and session duration, bytes, reservations, session ends by reason, including `idle_timeout`, health checks, capacity, and payment counters. Labelled `app`, `app_id` and `runner_id`. Served on the loopback metrics listener. | No payer dimension and no per-session records, by design. Counters reset on restart. ETH values are approximate. |
| Payments | `PaymentEngine.MakeChallenge`, `RefreshChallenge`, `Receive` and `Charge`. A payment session is keyed by manifest, tied to one app registration and one payer, and charged per manifest. Every challenge, and every 480 refresh, draws a fresh seed and rand hash, so one session uses several rand hashes. A challenge requires the payer's address in `Livepeer-Payer-Address`. Its terms are authenticated with an HMAC for the node's own use (#129). Payment state is kept in a SQLite store. | Nothing is kept per session once it ends. Challenge terms carry no public signature. |
| Discovery | `/discovery` lists one runner record per ready app registration: its URL, which carries the app ID, and its app, version, mode, GPU, capacity and price. Each entry names the orchestrator's Ethereum address in `orchestrator` (#123). Standalone discovery merges sources, keeps complete runner records, including fields it does not know, and chooses each runner by its newest `observed_at`. It reads at most 3 MiB from each source (#121), about 6,000 runner records, and offers fixed-query endpoints (#124). | Unsigned. Nothing says which apps share a runner. The cache is not kept. |
| Remote signer | `/generate-live-payment`, `/discover-orchestrators`, and a `create_signed_ticket` event for every signing, written durably before payment is returned. It filters discovered runners by `orchestrator`, `app` and `gpu` (#125). | Events lack face value and win probability. The signer never learns which app registration it pays. It re-encodes discovered runners through a fixed structure, which drops fields it does not know. |
| Runner registry | Since #44, a dynamic runner sends a snapshot of all its apps with each heartbeat, so one runner can serve several apps. Static runners come from configuration. A node accepts up to 1,024 apps per runner and per node, 256 runners and 10,000 sessions. | App IDs are generated unless the runner keeps them. Credentials are kept in memory only. |
| Wallets | The registered wallet must stay off the working machine (#149, on `main`, not yet released); the documentation recommends a hardware wallet or a Safe multisig. A node can run with no wallet at all and send its winning tickets to a remote redeemer (#73, #85). The standalone redeemer and the reward caller use a delegate wallet (#111). | Anything the node or the agent signs needs a dedicated operating key that the binding lists ([§4.2](#42-the-binding-ceremony)). |
| Chain tool | Writes the protocol `ServiceRegistry` | `livepeer-onchain-discovery` reads the `AIServiceRegistry`, so an orchestrator can appear in either registry |

### 1.2 Clearinghouse Batteries

A single Go binary with SQLite storage. It provides:
- the signer's authorization webhook;
- an embedded Kafka broker (`minikafka`) that the signer publishes to, whose users can be limited to reading (`allow = ["read"]`);
- an append-only ledger of authorizations and charges;
- a TicketBroker listener with reorganization handling, which waits a configured number of confirmations and matches redemptions to signing sessions by rand hash;
- a management API with usage, session and settlement reports.

**Gap.** Usage rows do not carry the rand hash, so an application cannot join its own usage to settlements or to other parties' records.

### 1.3 Livepeer Builder Core

The engine that enterprise applications build on. This plan needs v0.4.0 or later.

- **Jobs and attempts.** Each attempt records the runner URL, the orchestrator URL, whether payment was sent, an outcome from a fixed set that includes `not_connected`, the status code and timestamps. Since #89 it also records where the call's time went: the unpaid requests until their 402s, signing, and the time until the runner's response headers.
- **Failover.** Decision D52 fixes when a job moves to another runner. A paid failover never pays the same orchestrator twice.
- **Cost.** Every paid attempt gets a cost class: `delivered`, `failed_after_payment`, `uncertain` or `pending`.
- **Events feed.** `GET /v1/events`: job and cost events, read with a cursor and the feed's epoch (Builder Core's decision D10). Each payload is a snapshot. A 410 `cursor_expired` tells a reader to resync from the paged job history and its costs. An actor reads its own events. An auditor key, a tenant admin or a clearinghouse admin reads every actor's events in its own tenant, and no credential reads two tenants. An auditor key can read and do nothing else.
- **Discovery and selection.** Builder Core reads runners from `LPB_DISCOVERY_URL`, in livepeer-node's `/discovery` format, with no size limit; it has no discovery service or on-chain directory of its own (#96). The extension points are `SelectionPolicy` and `DiscoverySource`, chosen when the application assembles its engine, and the engine's `decorate` option, which wraps the parts it is given.
- **Roles.** `LPB_ROLE` runs both halves, the work half or the clearinghouse half. A payment clearinghouse serves its tenants a runner list at `/v1/clearinghouse/discovery`, read with the tenant admin key, and a signer it publishes.
- **The signer's state.** Builder Core already decodes the state the signer returns (`adapters/signer_state.py`), and that state holds the rand hash.

**Gaps.** No time to the first byte of a stream. Attempts do not yet store the rand hash, although the signer's state already gives it to them. The discovery reader builds typed runner objects, so it drops fields it does not know, such as a runner record's signature.

### 1.4 Python gateway SDK

`call_runner`, `reserve_session` and `runner_selector` handle discovery, the 402 challenge, signer-minted payments and failover. Candidates are tried in discovery order, and each runner's raw record is kept. The SDK passes the whole `OrchestratorInfo` to the signer, and sends the signer's address as `Livepeer-Payer-Address`. An opt-in destination validator (#97) can reject runners before a call. No telemetry is exported. Builder Core uses the SDK for every runner call.

### 1.5 The applications

- **ChatLPT** is a reference chat application. It keeps a hand-picked list of five orchestrators. Three of them use self-signed certificates, which Builder Core cannot verify. It runs its own gateway.
- **inference-gateway** serves OpenAI- and Anthropic-compatible APIs over Builder Core. It keeps an allowlist and TLS trust pins. On 26 October 2026 it ran 34 test operations to establish which orchestrators and features work for its models, and committed the results to its repository.

The Network Engineering SPE plans to onboard more applications of this kind. Each would otherwise repeat the same curation.

### 1.6 The AT Protocol ecosystem

- **Tap**, Bluesky's verified-sync tool, provides backfill and collection-filtered sync from any relay.
- **Spaces**, AT Protocol's permissioned data, shipped as an alpha on 2026-08-20. It is not production-ready.
- **Hosting.**
  - The reference PDS (TypeScript) needs about 1 GB of RAM.
  - The Go PDS (`cocoon`) describes itself as experimental.
  - The Rust PDS supports `did:plc` only.

  Every record carries its publisher's own signature ([§4.2](#42-the-binding-ceremony)), so any of them can host it, and an agent can start on a community PDS. A minimal sync-only repository host, built on indigo's repository packages, is the lightest option for operators who want to host their own.
- **Relays.** Standard relays probably crawl only hosts served over HTTPS on a hostname at port 443, the same rule that keeps many orchestrators from `did:web`. Step 0 tests this ([§12.2](#122-steps-and-exit-tests)). A party that cannot serve that way publishes through a community PDS, with no loss of trust.

---

## 2. What the stack means for the design

The software the design reads from, and AT Protocol itself, shape it in twelve ways:

1. **The client's view belongs to the application.** The remote signer sees payments and Builder Core sees outcomes, so the application's records are the client's view. They are optional.
2. **Scores can reach selection without code changes.** Builder Core, the signer and the discovery service all read `/discovery`-format sources, so one attested discovery view can feed all three.
3. **The orchestrator's quality side already exists.** livepeer-node's metrics cover it. What is missing is a record per payment session, with its payer.
4. **The rand hash already flows.** The signer reports it in every event, Builder Core can read it from the signer's state, and Batteries matches redemptions with it. Only Batteries' usage rows lack it, and Batteries is where the client tag must come from.
5. **Discovery merges runners from many sources.** Signatures must therefore cover each runner record, not a whole response. The signer and Builder Core both read runners into fixed structures that drop fields they do not know, so each must keep those signatures.
6. **Histograms should use livepeer-node's buckets.** Orchestrator rows built from its metrics are then exact.
7. **Labels need a record to attach to.** Approvals and capabilities concern an orchestrator and a work key together, which is why each work key gets an `orch.offering` record.
8. **Two service registries are in use.** livepeer-node's chain tool writes the protocol `ServiceRegistry`, and `livepeer-onchain-discovery` reads the `AIServiceRegistry`. Builder Core reads neither; it takes runners from a discovery source. The identity service reads both registries.
9. **In-sandbox checks need a probe runner app.** Applications do not run their own workloads on orchestrators' hosts. Canaries still travel in requests to any orchestrator. TLS and DNS checks need a probe runner app on hosts that agree to run one.
10. **Records identify app registrations, not runners.** Since livepeer-node's #44, one runner can register several apps, each with its own ID, route, version, capacity and price. The app ID is in every runner URL: in the path, as `/apps/{id}/…`, or, for proxy apps, as `/run/{id}` or wherever the orchestrator's proxy URL template puts it: a hostname label or the final path segment. Consumers therefore map a runner URL to its app ID through the orchestrator's inventory, never by parsing a path. The orchestrator's metrics carry the app ID, and the agent maps each Builder Core attempt's runner URL to it, so rows on both sides match. Runner IDs appear only in the orchestrator's own metrics. They are not published; an inventory record only groups the apps that share a runner.
11. **The registered key stays off the machine.** livepeer-node's main branch (#149, not yet released) requires the registered wallet to be off the working machine, and recommends a hardware wallet or a Safe. A node may hold no wallet at all. The registered key therefore signs only the yearly binding, a Safe's signature is checked through ERC-1271, and everything a node or an agent signs uses an operating key that the binding lists.
12. **A repository's host holds its signing key.** AT Protocol signs commits with the hosting server's key, so a commit signature shows only where a record is stored. Each record therefore carries its own signature by an operating key ([§4.2](#42-the-binding-ceremony)). Any host can then store it, and none can forge it.

---

## 3. Target architecture

### 3.1 Principles

1. **The chain decides who counts. Records decide what was claimed. Corroboration decides what is probably true.** These are the proposal's three layers.
2. **The root of trust is an Ethereum signature, not a DID method or a host.** DID infrastructure locates data; the binding, and the operating-key signature on each record, authenticate it.
3. **Every publisher installs one artifact:** the telemetry agent.
4. **Nothing in a job's request path depends on this system.** The agent reads data after the fact, and the attested discovery view fails open.
5. **Every derived number is reproducible.** This applies to the aggregator's measurements and to scorers' scores. The aggregator ships a replay harness: replaying the same record log produces identical checksums at every layer.
6. **Pilot names are disposable.** Nothing is published under `network.livepeer.*` before the LIP.

### 3.2 System context

```mermaid
flowchart LR
  subgraph PUB["Publishers: one telemetry agent each"]
    direction TB
    O["Orchestrator<br/>livepeer-node + agent"]
    G["Gateway<br/>remote signer + Batteries + agent"]
    A["Application<br/>Builder Core + agent"]
    P["Prober<br/>Builder Core + agent"]
  end

  subgraph HOST["Repository hosting: any of three, per party"]
    direction TB
    AH[("Agent-hosted<br/>repositories")]
    CP[("Community PDS<br/>Cloud SPE first")]
    OP[("Party's own PDS")]
  end

  subgraph SHARED["Shared infrastructure: anyone, several copies"]
    direction TB
    RL["Livepeer-scoped relays"]
    MR[("Mirrors")]
    CA[("Cold archive<br/>per-round exports")]
  end

  subgraph AGG["Aggregator: Cloud SPE first"]
    direction TB
    TAP["Tap: verified sync"]
    IX["Chain indexer"]
    ID["Identity service"]
    WH[("Warehouse")]
    CE["Corroboration engine"]
    API["Public API"]
  end

  subgraph SCO["Scorers and labelers"]
    direction TB
    SC["Scorer"]
    LB["Labeler"]
  end

  subgraph CON["Consumers"]
    direction TB
    VW["Attested discovery view<br/>agent mode"]
    BC["Builder Core<br/>discovery and selection policy"]
    SG["Remote signer<br/>/discover-orchestrators"]
    EX["Explorer"]
  end

  CH[("Arbitrum")]
  PLC[("PLC directory<br/>locator only")]

  O & G & A & P --> CP
  O & G & A & P -.-> AH
  O & G & A & P -.-> OP
  AH --> RL
  CP --> RL
  OP --> RL
  RL --> TAP
  RL --> MR --> CA
  CH --> IX --> ID
  PLC -.-> ID
  TAP --> ID --> WH
  IX --> WH
  WH --> CE --> WH
  WH --> SC
  WH --> LB
  SC -->|"score records"| RL
  LB -->|"labels"| VW
  RL -->|"scores"| VW
  VW --> BC
  VW --> SG
  WH --> API --> EX
  IX -.->|"crawl list"| RL
```

### 3.3 Components

#### 3.3.1 Livepeer telemetry agent

One Go binary, with one container image and one configuration file. It is built in a new repository in the Build Track's style. Its role is set in configuration, and the same binary serves every role.

| Subsystem | Responsibility | Built on |
|---|---|---|
| Input: metrics scraper | Scrapes livepeer-node's loopback `/metrics` (127.0.0.1:8936 by default) every 15 seconds and turns counters into window deltas per app registration, handling restarts | Prometheus client libraries |
| Input: discovery reader | Reads the orchestrator's own `/discovery` for its inventory and offerings | — |
| Input: session outbox reader | Reads livepeer-node's session outbox with a stored cursor (A1): one record per payment session, keyed by manifest, with its payer, app ID, charges and every rand hash it used | — |
| Input: signer events | Reads the signer's topic from Batteries' embedded broker as a read-only Kafka user, with its own offsets | Kafka client |
| Input: Builder Core events | Reads `GET /v1/events` with a stored cursor and the feed's epoch, using an auditor key, which reads every actor's events in the application's tenant and can do nothing else. Treats each payload as a snapshot. On a 410, rebuilds from the paged `GET /v1/jobs` and each job's cost ([Appendix A §A.11](appendix-a-record-schemas.md#a11-networklivepeerclientobservation)). | — |
| Input: probes | Capability, canary and probe runner app results from the prober | — |
| Redaction | An allowlist per input. Fields are dropped at ingest, before anything is stored. | — |
| Local event store | SQLite in write-ahead-log mode, one table per input, retention per policy | — |
| Window builder | Aligned five-minute or per-round windows, a grace period (default 120 s), late events folded into a republish under the same key, histogram bound sets per schema version | — |
| Identity | Holds the agent's operating key, a dedicated Ethereum key with no funds, and signs every record with it (`agentSig`). Prints the EIP-712 binding, listing that key's address, for the operator's wallet or Safe to sign. | go-ethereum `apitypes` and `crypto` |
| Repository | PDS-client mode, the default: writes to a community PDS or to the operator's own PDS. Agent-hosted mode, optional: a minimal sync-only host, which holds the repository signing key. | indigo `atproto/repo`, `atproto/crypto` |
| Publication policy | `full`, `delayed` or `coarse`, and the signed policy record | — |
| Audit store | Redacted raw batches and their Merkle roots; an optional authenticated batch endpoint | — |
| Attested discovery view | Reads inventory, reads and verifies trusted scores and labels, applies its operator's policy and the safety rails, and serves `/discovery`. Counts jobs its filter left without candidates. | indigo |
| Operations | `/healthz`, Prometheus `/metrics`, structured logs | — |

**Resource budget (target):** under 100 MB of RAM, under 1% of a core, and under 2 GB of disk at 30 days of raw retention for a busy gateway.

#### 3.3.2 Chain indexer

It indexes Arbitrum One:
- BondingManager: activation, deactivation, bonding, reward and reward-caller events;
- both service registries: `ServiceURIUpdate`;
- TicketBroker: deposits, reserves, withdrawals, unlocks and `WinningTicketRedeemed`;
- RoundsManager: `NewRound`.

Its outputs are:
- **participant sets per round:** active orchestrators with their service URIs from either registry, and senders with a deposit and reserve;
- **redemptions**, each with its revealed rand value and the rand hash it opens.

It is built by extracting Batteries' TicketBroker listener (`internal/chain/listener.go`), which already handles reorganizations and already hashes each revealed rand value to match it, into a reusable module. It reads through two RPC providers and requires them to agree on block hashes. The listener waits a configured number of confirmations; the indexer instead counts data as final once its block is at or below Arbitrum's `finalized` block, which follows finality on Ethereum. Before that, data is provisional. Arbitrum produces a block every quarter-second or so, so a fixed confirmation count would say little about finality. The Livepeer subgraph serves as an independent daily cross-check, not as a source.

#### 3.3.3 Relay and Tap

- **Relay.** The indigo relay, run as a Livepeer-scoped instance with recent-events retention. Its crawl list holds:
  - the repository hosts of participants with a verified binding;
  - declared applications and probers;
  - the community PDS;
  - known scorer hosts.

  Unknown hosts may request a crawl, and are rate-limited. Standard relays probably crawl only hosts served over HTTPS on a hostname at port 443; Step 0 tests this. A party that cannot serve that way publishes through a community PDS, with no loss of trust, because each record carries its own signature ([§4.2](#42-the-binding-ceremony)).
- **Tap.** Subscribes to the relay, filtered to the Livepeer collections and the experimental namespace. It delivers to the ingest service by acknowledged WebSocket, so delivery is at least once.
  - Every publisher writes an `operator.policy` record. Tap uses that collection as its *signal collection*, so it follows every repository that publishes under these schemas, including applications and probers, which have no binding.
  - Tap describes itself as beta. The pilot pins its version, and the conformance tests in [§13](#13-verification-and-quality-gates) run against it.

#### 3.3.4 Identity service

Its jobs:
- resolve DIDs, with a cache and PLC replica support;
- verify bindings against chain state *at the time of each window*: by `ecrecover` for an ordinary account, or through ERC-1271 for a contract account such as a Safe, checked when the binding is first seen and pinned to that block;
- keep the history of each DID's bindings and operating keys;
- check each record's `agentSig` against the operating addresses of the binding valid at the record's time;
- map every observed address, registered or operating, to a registered address;
- map orchestrator URLs to registered addresses, from both registries, from discovery's `orchestrator` field and from bound inventory records;
- tell Tap which DIDs to follow.

A binding can be valid, expired, superseded, invalid or unresolved. Records that claim an orchestrator's or a gateway's role without a valid binding, or without a valid `agentSig`, are stored, but kept out of canonical tables. Applications and probers have no binding. Their records are accepted by DID, and earn weight only through corroboration.

#### 3.3.5 Warehouse and ingest

The aggregator lives in a new repository, `livepeer-telemetry-aggregator`.

- **Ingest** writes each verified record operation to an append-only log keyed by DID, collection, record key and revision. Each entry holds the CID, operation, commit time, record and validation result, including the `agentSig` check. Deletions are logged too.
- **Normalization** flattens `rows[]` into a table per collection. The latest revision of each row wins, and the log keeps every revision.
- **The canonical layer** is built from the records under fixed, published rules. Quantities are additive only: sums, counts and histogram buckets, never averages of averages, so rows merge across windows and publishers without error.
- **Parity tables** compare each measurement from published records with the participant's own records ([§13.3](#133-phase-a-parity)).
- **Replay harness.** Replaying the same record log produces identical checksums at every layer ([§13.2](#132-aggregator)).
- **Storage engine.** Postgres for v0: the pilot's volume is small, and the parity report needs nothing more. ClickHouse, whose materialized views make re-derivation cheap, comes only once volume calls for it ([§11](#11-scale)).

#### 3.3.6 Corroboration engine

A resolver stage, described in [§6](#6-corroboration-engine).

#### 3.3.7 Scorer

A deterministic job. For each scoring window it:
1. freezes the input set: the latest revision of each record as of the freeze time;
2. computes the formula;
3. writes an inputs manifest, the sorted CIDs, to content-addressed object storage;
4. publishes sharded `score.published` records to the scorer's repository.

The formula code is published, and a `recompute` command reproduces any shard from public data ([§7.3](#73-recomputability)).

#### 3.3.8 Labeler

A standard AT Protocol labeler service exposing `com.atproto.label.queryLabels` and `subscribeLabels`. Its DID document carries an `#atproto_label` signing key and an `#atproto_labeler` service endpoint, and every label it publishes is signed. It is a minimal Go labeler on indigo; Ozone, Bluesky's moderation stack, is heavier than needed. Each label references a method document and the evidence behind it.

Cloud SPE's labeler publishes:
- `cap-` and `nocap-` labels, and `tls-unverified`, from its probes;
- `report-mismatch` and `binding-invalid`, from the aggregator;
- `secret-misuse`, `tls-interception` and `dns-tampering`, from its integrity checks;
- `self-dealing-suspected`, `hardware-mismatch`, `location-mismatch` and `probe-special-treatment`, from Phase B.

`approved` labels are published by applications, or by parties they trust. Whether an SPE should run a shared approval labeler is open (Appendix C, question 1).

#### 3.3.9 Mirror and cold archive

- **Mirror.** A Tap instance in full-history mode for every followed DID. It writes every commit to object storage, plus a daily full export per DID. An off-the-shelf network mirror such as microcosm's Hubble will not do: it deletes records when their authors delete them, and this mirror exists to keep them.
- **Cold archive.** Once per round it writes:
  - an export of every followed repository;
  - an index mapping each DID to its revision and the export's SHA-256;
  - the index's hash.

  Storage is two independent object stores from different providers. Anchoring the index hash on-chain costs one transaction per round, and is recommended from Phase B.

#### 3.3.10 Public API

The API uses RFC 7807 errors, `{data, pagination, meta}` envelopes and cursor pagination.

| Route | Purpose |
|---|---|
| `/v1/participants` | Participants and their binding status |
| `/v1/orchestrators/{address}/measurements` | Hourly measurements, with the publishers and corroboration behind each |
| `/v1/orchestrators/{address}/offerings` | Offerings, with the labels on each |
| `/v1/orchestrators/{address}/scores` | Scores per scorer, formula, work key and vantage cluster |
| `/v1/corroboration/{address}` | Match rates, redemption anchors and labels |
| `/v1/demand` | Unmet demand per work key, across publishing applications |
| `/v1/parity` | The Phase A parity table |
| `/v1/records/{did}/{collection}/{rkey}` | A record with its verification status and revisions |

Every response carries the CIDs it was computed from, so the Explorer can show how each number was derived.

#### 3.3.11 Prober

Cloud SPE's prober is an ordinary Builder Core application with its own agent and DID. It pays through a gateway that real applications also use, and rotates across several funded deposits ([§6.4](#64-self-dealing-and-probe-gaming)).

It runs three kinds of check:
- **Calls shaped like real use**, per published test profile. For chat runner apps, it reuses the feature checks inference-gateway ran by hand: structured output, parallel tools, reasoning, image input and sampling parameters.
- **Canaries.** A canary service issues one credential per orchestrator per probe. The prober records the commitment in `probe.result` and sends the credential in a request, where a real application would carry one. The service watches for use, and when one is used it publishes signed evidence under its own DID. The prober then publishes `probe.canaryReveal`.
- **TLS and DNS checks**, run by a probe runner app on hosts where an orchestrator agrees to run one. It compares certificates with pinned fingerprints and resolves names with known answers.

The canary service is a separate deployment from the prober, so evidence of use never comes from the process that issued the canary.

### 3.4 How the pieces interact

[Appendix D](appendix-d-sequence-diagrams.md) traces each flow for the new stack, and marks every step as existing today, needing an upstream change, or new.

---

## 4. Identity

### 4.1 Participants

The participant tests and identity anchors are in proposal [§4.1](README.md#41-who-is-a-participant), and the binding record is in [Appendix A §A.4](appendix-a-record-schemas.md#a4-networklivepeeroperatorbinding). In short:
- orchestrators and gateways bind a DID to their registered address, and list the operating keys that sign for it;
- applications, probers, scorers and labelers have a DID and no binding.

### 4.2 The binding ceremony

| Role | Who signs the binding | How |
|---|---|---|
| Orchestrator | The registered address, which livepeer-node keeps off the working machine (#149, not yet released): a hardware wallet or a Safe | `agent init` creates a `did:plc` and the agent's operating key, and prints an EIP-712 payload. The operator signs it with the hardware wallet, or the Safe's owners sign it. The binding lists the agent's operating key and the key livepeer-node signs offers with. Both are dedicated keys with no funds. |
| Gateway | The sender address, which is always online, because the signer uses it for every ticket | A small CLI signs the payload with the signer's keystore file. The agent never holds that key. It holds only its own operating key, which the binding lists. |
| Application running its own gateway | The gateway's sender address | As for a gateway. The binding sits in the application's own repository, with role `gateway`. |

**Record signatures.** Every record that an orchestrator or gateway publishes, except the binding, carries `agentSig`. It is an EIP-191 signature by an operating key the binding lists, over the SHA-256 digest of the record's DAG-CBOR encoding without that field ([Appendix A §A.3](appendix-a-record-schemas.md#a3-shared-definitions)). An aggregator accepts such a record only if all of these hold:
1. It is in the repository of the DID that the binding names. The commit's signature shows only which host stored it.
2. Its `agentSig` recovers to an address in the binding's `operatingAddresses`.
3. The binding was valid at the record's time: when an independent relay or mirror first saw the record, or its commit's revision if none did.
4. The binding's own signature is valid for its registered address, and no binding with a higher nonce exists for that address in any repository.
5. The address was a participant in the round of the record's window.

**Any host will do.** Because the signature travels with the record, a repository can live with the agent, on a community PDS or on the operator's own PDS. A host can withhold or delete records, which missing windows and the mirrors reveal, but cannot forge them, because it never holds an operating key. Moving to another host keeps the `did:plc` and the operating keys, so the binding does not change. A party without a binding has no such protection: on a community PDS, it trusts the host, and its records count only as far as others corroborate them. An independent scorer is therefore hosted apart from the aggregator's operator.

**Contract accounts.** A Safe cannot produce an `ecrecover` signature. Its owners sign the binding through ERC-1271, and the identity service calls the Safe's `isValidSignature` once, when it first sees the binding, and records the block. A later change of owners does not invalidate a binding the Safe has signed; the new owners issue a binding with a higher nonce.

### 4.3 Rotation and compromise

| Event | Procedure |
|---|---|
| Planned operating key rotation | The agent creates a new operating key. The operator signs a new binding that lists it, with a higher nonce. Records signed with the old key that were first seen before the new binding's `validFrom` stay valid. |
| Operating key compromised | The operator signs a new binding that omits the key, with a higher nonce and `validFrom` set to the time of compromise. Aggregators distrust records and offers signed with that key that a relay or mirror first saw after that time, and labelers flag disputed windows. |
| Moving to another host | The operator moves the repository and updates the DID document's service endpoint with its PLC rotation key. The DID and the operating keys stay the same, so the binding does not change. |
| Host compromised or dishonest | It can withhold or delete records, which missing windows and the mirrors reveal. It cannot forge records, because it holds no operating key. The operator moves to another host. |
| Safe owners change | Bindings the Safe already signed stay valid. The new owners sign a binding with a higher nonce when they want to change it. |
| Registered key compromised | Out of scope for telemetry. It is a stake-level incident, and aggregators follow the chain. |
| Application's repository key compromised | The application rotates through its PLC rotation key. It has no binding, so readers rely on the PLC history. |
| PLC directory unavailable | Cached DID documents keep working. Bindings do not depend on PLC. |
| PLC directory misbehaves | Every `did:plc` change is an operation signed by a rotation key, so the directory cannot forge one. It can withhold changes or show readers different histories. Orchestrators and gateways are protected by their bindings. For applications, scorers and labelers, which have none, readers verify the signed operation history and alert on any key change. They can also choose `did:web`. |

---

## 5. Records and Lexicons

The schemas are in [Appendix A](appendix-a-record-schemas.md). This section covers how they are governed and kept. Three points from the schemas matter to the plan:
- every record from an orchestrator or gateway, except the binding, carries `agentSig` ([§4.2](#42-the-binding-ceremony));
- the schemas follow livepeer-node's limits, so an inventory or service report holds up to 1,024 app registrations;
- they follow the sources' outcome sets: session ends include `idleTimeout`, from livepeer-node's `idle_timeout`, and attempt outcomes include `notConnected`, from Builder Core's `not_connected`. Each new value is an optional addition, which the versioning rules allow.

### 5.1 Namespace and governance

| Stage | NSID authority | Who publishes the schemas |
|---|---|---|
| Pilot (A0 and A1) | An experimental authority on a domain Cloud SPE controls | Cloud SPE |
| After the LIP | `network.livepeer.*` | The controller of the `livepeer.network` domain, through one `_lexicon` TXT record per schema group, such as `_lexicon.orch.livepeer.network`, and schema records in the publishing account's repository |

The LIP fixes four things:
- the versioning rules: only optional fields may be added, and breaking changes need new names;
- the histogram bound sets of each schema version;
- the non-goals;
- the record-key conventions.

During migration, the aggregator reads both namespaces.

### 5.2 Histogram bounds

Version 1 adopts livepeer-node's buckets ([Appendix A §A.1](appendix-a-record-schemas.md#a1-conventions)), so orchestrator rows built from metrics are exact, and applications bucket their own header and first-byte times to match. The parity test decides whether these bounds are dense enough. If the latency row fails, version 2 can be built from the session outbox, which records each single-shot call exactly, without changing the metrics.

### 5.3 Retention, compaction and pruning

- **Compaction is optional.** Agents compact five-minute records into hourly records after 30 days, and into daily records after a year, only when the operator enables it.
- **Pruning requires evidence of mirroring.** The agent checks that at least two independent mirrors have published a mirror attestation at or after the revision being pruned. A mirror attestation is a small signed record: the DID, the revision and the export's hash.
- **Raw batches** are kept for 30 days by default. The publication policy declares the actual period, and `retainedUntil` is a commitment.

### 5.4 Clock policy

- Windows use the publisher's UTC clock. The agent refuses to publish when its NTP-reported offset exceeds 2 seconds.
- Cross-party matching uses rand hashes, not time. Each source places events by when it recorded them ([Appendix A §A.1](appendix-a-record-schemas.md#a1-conventions)), so one session can sit in different windows on each side. The aggregator matches a rand hash anywhere within the session's span, plus one window either side for clock skew.

---

## 6. Corroboration engine

### 6.1 Units of evidence

The engine works on **pair-windows**: one payer address, one orchestrator address, one work key and one hour. Five-minute rows roll up to hours for corroboration. Measurements keep five-minute resolution.

Every orchestrator and gateway row comes from a record that passed verification, which is per record: the record's own signature, checked against the binding valid at the record's time ([§4.2](#42-the-binding-ceremony)), not the commit it arrived in. Application and probe rows are accepted by DID ([§3.3.4](#334-identity-service)).

### 6.2 Signals

| # | Signal | Computation | Phase | Strength |
|---|---|---|---|---|
| S1 | Three-way match | Intersect rand hash prefixes across a gateway's digest row, an orchestrator's payer row and an application's observation row. An application's sessions count only where its client tags hash to the gateway's values. Compare sessions, value and outcomes within tolerance. | A1 | Strong when the parties are independent |
| S2 | Redemption anchor | For each redemption, hash the revealed rand value, find the published rows holding its prefix, and mark the pair-window *anchored* | A0 for gateway digests; A1 for the others | Exact proof that the business happened, in the window both sides named |
| S3 | Volume consistency | Compare expected wins, from the published tickets and expected value, with observed redemptions, using a Poisson interval over a rolling seven-round window | A0 | Statistical. Weak for small pairs, strong for whole-gateway totals. |
| S4 | Application and gateway totals | Compare an application's paid attempts with its gateway's sessions per orchestrator and window, when the application names the gateway | A0 | Medium. Becomes S1 when rand hashes arrive. |
| S5 | Client view versus orchestrator view | Compare an application's time to response headers and its failures with the orchestrator's header latency and call outcomes, for the same app registration. Both sides time the same thing, so the difference is the network path. | A0 | Medium. Detects an orchestrator whose own view hides failures. |
| S6 | Probe agreement | Compare probe results with independent applications' results for the same orchestrator and vantage cluster | A0 | Medium. Also detects special treatment of probes. |
| S7 | Declared versus measured | Compare the declared GPU with measured performance against the work key's cohort, and the declared location with latency | A0 | Labels only |

### 6.3 Reporter weighting

Each observation row gets a weight *w* between 0 and 1 before it enters scores:

```
w = identity_ok × min(1, anchored_share / 0.5) ^ α × diversity_factor × (1 − self_dealing_penalty)
```

- **`identity_ok`** is 1 for a gateway's or orchestrator's record whose `agentSig` verifies under a valid binding. For an application or prober it is 1 once the DID has corroborated history, and 0.5 before.
- **`anchored_share`** is the fraction of the reporter's recent pair-windows with S2 anchors. With α = 0.5 by default, a reporter with few anchors is down-weighted but not excluded.
- **`diversity_factor`** is 1 when another, independent reporter or prober in the same cluster corroborates the reporter's view of an orchestrator within 24 hours, and 0.5 otherwise. A party's two roles, such as an application and its own gateway, do not count as independent.
- **`self_dealing_penalty`** comes from labels the scorer has chosen to trust.

Weights are scorer policy, not aggregator facts. The aggregator publishes the signals, and each formula decides how to weigh them. `lr-v1` uses the weights above so that it is reproducible.

### 6.4 Self-dealing and probe gaming

**Self-dealing signals, cheapest first:**
1. **Concentrated revenue.** More than 80% of an orchestrator's anchored value comes from one sender for three or more consecutive rounds.
2. **Traced funding.** A sender's deposit was funded within two hops from addresses receiving the orchestrator's fees or rewards.
3. **Shared infrastructure.** The same IP address or /24, TLS certificate or repository host across a gateway, an application and an orchestrator.
4. **Irrational prices.** Paying more than twice the median price for the work key over seven days.
5. **Uncorroborated quality.** Good quality reported only by reporters whose diversity factor is 0.5.

Thresholds start conservative and are published. Operators that legitimately run several roles declare it in an `operator.affiliation` record. A declared affiliation removes the penalty for undisclosed self-dealing, but keeps the affiliated observations out of independent corroboration.

**Probe gaming:**
- Probers pay through a gateway that real applications use, and rotate across at least five deposits funded through unrelated paths.
- Probers publish in `delayed` mode, so their paying address is not visible while a probe could still be recognized.
- Probe profiles match real traffic.
- S6 runs continuously.

Deposits and test traffic are a line in the prober's budget ([§12.6](#126-funding-and-team)).

---

## 7. Scoring and selection

### 7.1 `lr-v1`

`lr-v1` is Cloud SPE's first formula for Live Runner work. It is computed hourly per orchestrator, work key and vantage cluster, from corroboration-weighted rows.

| Component | Computation | Weight |
|---|---|---|
| Reliability | Attempts that succeeded, out of attempts that reached the orchestrator. Capacity refusals are excluded when the orchestrator's published capacity was exhausted at the time, so honest reporting of a full runner is not punished. | 0.5 |
| Paid failure | One minus the share of paid attempts that ended `failed_after_payment` or `uncertain` | 0.2 |
| Latency | Time to the runner's response headers as the client measured it, which excludes signing, as a percentile rank against other runners of the same runner app in the same cluster. For streams, time to first byte, once Builder Core records it. | 0.2 |
| Session health | One minus the share of sessions that ended for a cause that lies with the orchestrator or its runner: runner stopped, unregistered, expired or unhealthy, shutdown, or billing error | 0.1 |

The score is `10000 × coverage × weighted sum`, in basis points, with shrinkage toward the cohort mean for sparse data. The confidence comes from the effective sample size after weighting. Scores are frozen at the hour plus 15 minutes.

**These weights are a starting proposal, not findings.** The shadow phase tests whether they predict outcomes.

### 7.2 Vantage clusters

Clusters are derived, not declared:
1. Each observer's rows carry an H3 cell at resolution 2, and header-time histograms per orchestrator.
2. The scorer clusters observers by their latency to orchestrators they have in common, with a stable algorithm and a published seed.

An attested discovery view maps its own position to a cluster, and uses that cluster's scores.

### 7.3 Recomputability

Each score shard names:
- the formula;
- `codeRef`, a git commit of the open-source scorer;
- `freezeTime`;
- `inputsUri`, a content-addressed list of record CIDs.

`lpscore recompute --shard <at-uri>` fetches the inputs from any mirror or relay and reproduces the shard byte for byte. CI recomputes a sample of published shards every day. A mismatch pages the scorer's operator, and the scorer applies `score-irreproducible` to its own output. The scorer is visibly accountable for its own bugs.

### 7.4 How scores reach selection

| Consumer | Path | Change needed | Phase |
|---|---|---|---|
| Builder Core applications: filter | `LPB_DISCOVERY_URL` points at the attested discovery view, or the engine wraps its discovery source through its `decorate` option | None | B |
| Builder Core applications: shadow and weight | A `SelectionPolicy` plugin reads scores from the view | A plugin package; no change to Builder Core | A (shadow), C (weight) |
| Tenants of a payment clearinghouse | The clearinghouse's own discovery source points at a view, which filters for every tenant; or each tenant's work engine filters through `decorate` | None | B |
| Remote signer | Its `Orchestrators` list points at a view, which filters and orders what it serves | None | B |
| livepeer-node discovery | Its `Nodes` list includes a view | None | B |
| Direct SDK users | Read the view; the SDK tries runners in the order given | None | B |
| Explorer | Public API | None | A |

**With a payment clearinghouse.** A Builder Core clearinghouse serves its tenants one runner list, at `/v1/clearinghouse/discovery`, and one signer. A filter at the clearinghouse's own discovery source applies to every tenant. A filter in a tenant's work engine, through `decorate`, applies to that tenant alone. A view placed in front of the clearinghouse's runner list would need the tenant admin key, so it is not the recommended path.

**Size limit.** The remote signer and livepeer-node's discovery service read at most 3 MiB from each source (`discovery/shared/inventory.go:15`), about 6,000 runner records, and fewer once records are signed. Builder Core's reader has no limit. A view that serves the whole network fits today. If the network outgrows it, a view serves only the runner apps its consumer uses, or only the candidates that pass its filter. The signer can also filter a source by `orchestrator`, `app` and `gpu`.

### 7.5 Safety rails

These apply from Phase B. The attested discovery view and the selection policy plugin both enforce them.

1. **Fail open.** If no trusted score is fresher than three hours, the filter is disabled and selection behaves as it does today. A metric and an alert record the event.
2. **Candidate floor.** If the filter would leave fewer than max(3, 20% of candidates), the threshold relaxes to keep that floor.
3. **Exploration share.** At least 10% of selections ignore scores, so new orchestrators build a record. The share is configurable but never zero.
4. **Rate of change.** An orchestrator's effective score moves by no more than 2,000 basis points per hour, which damps flapping and blunts sudden manipulation.
5. **Quorum.** In Phase B, a score applies only when at least two trusted scorers publish one for that orchestrator and cluster. In Phase C, weighting requires at least three independent scorers network-wide. "Independent" means no shared operator and no shared formula code commit, as declared in the scorers' affiliation records. Governance decides the numbers.

### 7.6 Shadow-phase evaluation

The selection policy plugin, in shadow mode, logs each selection: the time, the candidate set, the runner chosen, the scores available and the outcome. The scorer then computes:

| Criterion | Threshold to propose Phase B |
|---|---|
| Spearman correlation between score and next-hour success rate, for orchestrators with at least 30 attempts | ρ ≥ 0.4 in every pilot cluster, for four consecutive weeks |
| Calibration | Orchestrators in the top score quintile succeed more often than the bottom quintile in at least 90% of weeks |
| Coverage | At least 80% of pilot attempts went to orchestrators with a score of confidence ≥ 5,000 |
| Stability | Week-over-week rank churn below 30% for orchestrators without a measured change |
| Counterfactual regression | Replaying selection with the filter on would not have removed more than 5% of successful attempts |
| Concentration | Replaying selection with the filter on would not have sent more than 50% of any work key's attempts to one orchestrator |

These are proposed numbers for the LIP discussion, not facts.

---

## 8. Privacy and commercial confidentiality

| Data | Rule | Enforced where |
|---|---|---|
| Request and response bodies, prompts, paths and headers | Never read by the agent. livepeer-node and Builder Core do not record them. | Source systems |
| Job, request and manifest IDs | Kept only in the local raw store, never in records | Window builder |
| API keys, allocations and customers | Never published. A gateway publishes only a coarsened count of paying keys. | Ingest allowlist |
| Business volume | Publication policy: `full`, `delayed` or `coarse` | Agent |
| Orchestrator, gateway and node addresses | Public by design | — |
| App IDs, runner app names and versions | Already public in discovery | — |
| Runner IDs | Not published. Discovery does not show them, and a runner's operator may choose them freely. An inventory record only groups the apps that share a runner. | Agent |
| Rand hash prefixes | Published. They reveal the number and timing of sessions between a gateway and an orchestrator, not who the application is. | — |
| Client tags | Published by the application only. The gateway publishes hashes that cannot be linked across sessions. | Batteries and agent |

**Schema-level enforcement.** The Lexicons contain no fields that can hold private data. The agent validates every outbound record against its Lexicon, and against a second "no free text" rule: strings must be known values, addresses, hashes, timestamps or identifiers that discovery already publishes. A configuration mistake cannot smuggle private data into a free-form field.

**Legal.** A public, mirrored archive cannot honor deletion requests. The rule is therefore enforced before publication, not after, and the LIP should say so in plain terms.

---

## 9. Who runs what

### 9.1 Every party and its footprint

| Party | Runs | Required? | Approximate footprint | Cost to them |
|---|---|---|---|---|
| **Orchestrator operators** | livepeer-node (existing); agent in orchestrator mode; a repository | Voluntary | One container beside livepeer-node | Close to zero; a binding signed once a year |
| **Gateway operators** | Remote signer and Batteries (existing); agent in gateway mode | Voluntary | One container | Close to zero |
| **Applications** (ChatLPT, inference-gateway, then each new application) | Builder Core (existing); agent in application mode; attested discovery view; selection policy plugin | Publishing optional; reading recommended | One container | Close to zero |
| **Livepeer Inc's Livepeer Agent** | As an application, once the system is built | Expected | One container | Close to zero |
| **Probers** (Cloud SPE first) | A Builder Core prober; agent in prober mode; a canary service; rotating deposits | Needed for coverage of every orchestrator | Small VM, plus deposits | Deposit float and test-traffic fees |
| **Relay operators** (Cloud SPE first, a second party by the end of Phase A) | Livepeer-scoped indigo relay | At least one; two for resilience | Small VM | Tens of dollars per month |
| **Aggregators** (Cloud SPE first; later others) | Tap, chain indexer, identity service, warehouse, corroboration, API | At least one | [§10](#10-the-cloud-spe-aggregator-deployment) | Moderate |
| **Scorers** (Cloud SPE with `lr-v1`, then others) | Scorer job and repository | Two for Phase B, three for Phase C | Small | Small |
| **Labelers** (Cloud SPE first; applications for their own approvals) | Labeler service | Recommended | Small | Small |
| **Community PDS host** (Cloud SPE first) | A standard PDS for participants who do not host their own | Needed for R7 | Small VM plus backups | Small, plus availability responsibility |
| **Mirror operators** (Cloud SPE, the Foundation, at least one other) | Tap in full-history mode, and object storage | At least two independent ones before any pruning | Small VM plus storage | Small |
| **Cold archive** (treasury-funded; the Foundation or a contracted SPE) | Per-round exports, two object stores, an optional anchor transaction | Recommended before Phase B | Storage, plus one transaction per round | A treasury line item |
| **Lexicon publisher** (controller of `livepeer.network`) | `_lexicon` DNS record and a repository of schema records | Required at LIP adoption | DNS and a repository | None |
| **PLC directory** (external) | DID resolution | Locator only | — | None |
| **Arbitrum RPC providers** (external) | Chain reads | Required by indexers | — | Paid plans |
| **livepeer-node and Batteries maintainers** | Review the A1 changes | Required for A1 | — | Review time |
| **Governance** (LIP authors, the Foundation, token holders) | The LIP for Lexicons, non-goals and Phase C defaults | Required | — | — |

### 9.2 What Cloud SPE runs

Cloud SPE carries most of the first-operator load. That is why the second relay, second mirror and second scorer are deliverables of Phase A rather than hopes.

| Service | Purpose |
|---|---|
| Prober, canary service and their agent | Coverage of every orchestrator |
| Livepeer-scoped relay #1 | Sync backbone |
| Community PDS | R7 for participants who do not host their own repository |
| Aggregator: chain indexer, identity, Tap, warehouse, corroboration, API | First aggregator |
| Scorer (`lr-v1`) and labeler | First scorer and labeler |
| Mirror #1 | History |
| Cold archive, until a treasury-funded operator takes over | History |

### 9.3 What the Network Engineering SPE runs

| Item | Purpose |
|---|---|
| The selection policy plugin | Shadow logging, then weighting, for every Builder Core application |
| Agents for ChatLPT and inference-gateway | The first application publishers |
| Builder Core's first-byte time on streams, and the rand hash on attempts | Inputs for application records |
| Onboarding for new applications | Agent, view and plugin set up as part of joining |
| Possibly a shared approval labeler | Open (Appendix C, question 1) |

---

## 10. The Cloud SPE aggregator deployment

### 10.1 Topology

```mermaid
flowchart TB
  subgraph EDGE["Edge"]
    TR["Traefik<br/>TLS, rate limits"]
  end
  subgraph APPHOSTS["App hosts x2, active-active where stateless"]
    RLY["relay"]
    TAPS["tap"]
    ING["ingest"]
    IDS["identity"]
    IDX["chain indexer<br/>leader-elected"]
    RES["resolver and corroboration<br/>leader-elected"]
    SCR["scorer and labeler<br/>leader-elected"]
    APIS["public API"]
    PDS["community PDS and scorer repository"]
    PRB["prober and canary service"]
  end
  subgraph DATA["Data tier"]
    PG[("Postgres 16<br/>warehouse, Tap state, identity<br/>primary and standby")]
    OBJ[("Object storage<br/>2 providers")]
  end
  subgraph OBS["Observability"]
    PROM["Prometheus and Alertmanager"]
    GRAF["Grafana"]
    LOKI["Log aggregation"]
  end
  TR --> RLY
  TR --> APIS
  TR --> PDS
  RLY --> TAPS --> ING --> PG
  IDS --> PG
  IDX --> PG
  RES --> PG
  SCR --> PG
  SCR --> PDS
  SCR --> OBJ
  TAPS --> PG
  PDS --> OBJ
  APIS --> PG
```

The warehouse starts on Postgres. ClickHouse takes over the warehouse tables only once volume calls for it ([§11](#11-scale)).

**Rules for this deployment**
- **Leader election.** Postgres advisory locks for every job with a single writer: the indexer, the resolver, the scorer and the labeler.
- **Deployment.** Compose stacks per role, managed through Portainer. Images are tagged by commit, migrations only move forward, and secrets live in stack environments, never in repositories.
- **Key custody.** The scorer's and labeler's signing keys live in a hardware- or KMS-backed signing service. The PLC rotation keys for Cloud SPE's identities are held offline.
- **Separation.** The canary service runs with its own credentials and DID, apart from the prober.

### 10.2 Sizing (initial, with headroom for ten times growth)

| Tier | Initial | Notes |
|---|---|---|
| App hosts | 2 × (8 vCPU, 32 GB RAM, 200 GB NVMe) | The relay, Tap and ingest are light; the resolver and scorer are bursty |
| Postgres | 2 × (8 vCPU, 32 GB RAM, 500 GB NVMe), primary and standby | The warehouse, Tap state, the identity cache and job locks. Record data is under 4 GB a day even at ten times today's network ([§11](#11-scale)). |
| Object storage | 1 TB per provider in the first year | Mirror exports, cold exports, score input manifests |
| Arbitrum RPC | 2 paid providers | Agreement on block hashes; a self-hosted node only if provider costs exceed it |

**Order-of-magnitude cost:** low thousands of US dollars per month, dominated by the database hosts and RPC. These are estimates, to be replaced by quotes in Step 0.

### 10.3 Service levels

| Objective | Target |
|---|---|
| Ingest lag, from record commit to canonical table | p99 under 2 minutes |
| Score publication | Each hour's shards published by the hour plus 20 minutes, in 99% of hours |
| Public API availability | 99.9% monthly |
| Score availability | Served by the scorer's repository, the relays and the mirrors. Attested discovery views cache the last good scores. |
| Chain indexer finality lag | Under 5 minutes for provisional data, under 30 minutes for final |
| Recompute success | 100% of sampled shards each day |

### 10.4 Disaster recovery

- **The warehouse can be rebuilt.** Everything canonical can be re-derived from the record log, the mirror and the chain indexer. Backups exist to shorten recovery, not to preserve truth. The recovery time objective is 8 hours to a full re-derivation.
- **Postgres** has point-in-time recovery and a standby promoted by hand. Recovery point 5 minutes, recovery time 1 hour.
- **Scorer and labeler keys** have a documented rotation procedure.
- **The community PDS** exports every repository to object storage daily. Participants hold their rotation keys, so they can move elsewhere if it is lost. Bound participants also hold their operating keys, so a move needs no new binding.

### 10.5 Security

- **Public surfaces:** the relay and API, read-only and rate-limited; the PDS, with reads plus authenticated writes for hosted accounts. Labeler and scorer writes are internal only.
- **Abuse controls:** the relay crawls only participants, declared applications and probers, plus rate-limited crawl requests. The PDS limits account creation to verified bindings and declared applications.
- **Supply chain:** pinned images, SBOMs, reproducible builds of the agent, and signed releases. Operators run the agent next to their keys.
- **The agent holds no funded or registered key.** Bindings are signed by the operator's wallet, Safe or keystore CLI. The agent holds only its operating key, which has no funds, and, in agent-hosted mode, its repository key.
- **The community PDS cannot forge what it hosts** for orchestrators and gateways: it holds their repository keys, but not their operating keys. Applications, probers and scorers that it hosts do trust it, which is why independent scorers are hosted elsewhere.

### 10.6 Observability

- Prometheus metrics for every component.
- Alert rules with promtool unit tests, for:
  - ingest lag;
  - binding failures;
  - drops in match rates;
  - recompute failures;
  - relay crawl errors;
  - late score publication;
  - fail-open events reported by attested discovery views whose operators consent.
- Grafana dashboards kept in the repository.
- Log aggregation.

---

## 11. Scale

| Quantity | Today (approx.) | 10× | 100× |
|---|---|---|---|
| Publishing orchestrators | 50 | 500 | 5,000 |
| Publishing gateways | 5 | 50 | 500 |
| Publishing applications | 2 | 50 | 500 |
| Probers and scorers | 2 | 10 | 50 |
| Window records per day | about 19,000 | about 190,000 | about 1.9 million |
| Average write rate | about 0.2 per second | about 2 per second | about 22 per second |
| Record bytes per day, at about 20 KB each | about 0.4 GB | about 4 GB | about 40 GB |
| Rows per day after flattening | about 0.2 million | about 2 million | about 20 million |

Each publisher writes about 300 records a day: 288 five-minute summaries, plus inventory records. Applications write two summary collections.

- **The warehouse** starts on Postgres, which handles today's volume and ten times it. ClickHouse takes over once volume calls for it, before the 100× row count.
- **Relays and Tap** are designed for Bluesky's network, which is several orders of magnitude larger.
- **The scorer** at 100× shards by work key and cluster, which the record keys already allow.
- **Attested discovery views** that feed the remote signer or livepeer-node's discovery service reach those components' 3 MiB limit per source at about 6,000 runner records ([§7.4](#74-how-scores-reach-selection)). Past that, they serve narrower inventories.

The parts that do not scale by adding hardware are:
- **Adoption,** by applications and orchestrators. The agent's simplicity, and the first benefit to each publisher, are the levers.
- **Upstream review.** Small, standalone changes are the lever.
- **Governance.** Proposing the LIP early is the lever.
- **Trust in scorers.** Recomputability and at least three independent scorers are the levers.

---

## 12. Delivery plan

### 12.1 Workstreams

| WS | Workstream | Main repositories | Lead skills |
|---|---|---|---|
| WS1 | Telemetry agent: inputs, windows, record signing, PDS client, attested discovery view; the optional repository host | New: `livepeer-telemetry-agent` (Go) | Go, AT Protocol |
| WS2 | Identity and Lexicons: binding, ceremony tools, experimental Lexicons, LIP draft | The agent, a Lexicon repository, the LIP | Protocol design |
| WS3 | Chain indexer, extracted from Batteries | Batteries, a new indexer module | Go, Ethereum |
| WS4 | Aggregator: relay, Tap, ingest, identity, warehouse, corroboration, API | New: `livepeer-telemetry-aggregator`, and deployment stacks | Go, Postgres |
| WS5 | Scorer, labeler and recompute tool | New: `livepeer-scorer` | Go or Python, statistics |
| WS6 | Upstream changes to livepeer-node and Batteries, including a session outbox with one record per payment session, keyed by manifest, and the signer change that keeps runner-record signatures | Upstream pull requests | Go |
| WS7 | Builder Core additions, including keeping and verifying signed runner records and challenges; the selection policy plugin; SDK verification | Builder Core, a new plugin package, the SDK | Python |
| WS8 | Prober, probe runner app and canary service | New: a prober application | Python, security |
| WS9 | Operations: deployment, service levels, alerts, PDS, mirror, archive | Deployment repository | SRE |
| WS10 | Adoption: onboarding applications and volunteer orchestrators, operator documentation, the Explorer | Documentation, Explorer | Developer relations |

### 12.2 Steps and exit tests

The work is delivered in ten steps. Each step ships something a participant can use, and ends on a test with numbers. The phases name what the system does; the steps are how it gets there:
- Steps 0–7 deliver Phase A0 and the shadow evaluation in Phase A.
- Track U, the upstream changes, delivers A1.
- Step 8 is Phase B, and Step 9 ends in Phase C.

Sizes are rough estimates, in engineer-weeks.

| Step | What ships | Exit test | Size |
|---|---|---|---|
| **0. Spikes** | Tests of identity, hosting and the data sources, and the chores that let the work start (below) | The hosting mode and the identity scheme are chosen | 3 weeks, timeboxed |
| **1. Gateway slice** | The agent's core and its gateway mode, publishing the binding, the publication policy and `gateway.ledgerDigest`; a binding tool; a command-line verifier that checks each link: record signature, binding, on-chain deposit, and totals against Batteries | A week of exact parity with Batteries | 8–10 |
| **2. Chain anchors** | The chain indexer, extracted from Batteries' listener and switched to Arbitrum's `finalized` block | Every pilot redemption anchors a published prefix | 4–6 |
| **3. Application slice** | The agent's application mode, reading `/v1/events` with an auditor key that each pilot application issues; Builder Core records first-byte time and the rand hash on each attempt (BC-1, BC-2) | Exact parity with Builder Core, and the application's prefixes match the gateway's | 5–7 |
| **4. Orchestrator slice** | The agent's orchestrator mode, reading `/metrics` and `/discovery` from livepeer-node v1.0.7 or later, and publishing inventory, offerings and service reports | Three volunteer orchestrators publish, within tolerance of their own metrics | 4–6 |
| **5. Aggregator v0** | `livepeer-telemetry-aggregator`: relay, Tap, ingest into Postgres, the identity service, the parity report and a read API | The parity of Steps 1–4 is reproduced from relay data alone | 8–12 |
| **6. Prober and labeler v0** | Capability and TLS checks, published as `cap-`, `nocap-`, `tls-unverified` and `binding-invalid` labels | The labels replace the test results inference-gateway keeps by hand | 6–8 |
| **7. Shadow scoring** | `lr-v1` with its `recompute` tool, and the selection policy plugin in shadow mode | The criteria in [§7.6](#76-shadow-phase-evaluation) hold for four weeks | 6–8, then at least 4 weeks of evaluation |
| **8. Phase B** | The attested discovery view filters candidates, with the safety rails, through `decorate` or over HTTP; three-way matching once U-2 and U-3 have shipped; signed runner records and challenges verified by the signer, Builder Core and the SDK once U-4 and U-5 have shipped (BC-4, S-1) | Eight weeks with no drop in applications' own success rates | 6–8, then 8 weeks of observation |
| **9. Decentralize and govern** | A third scorer; the cold archive; canaries and self-dealing labels; LIP acceptance for the `network.livepeer.*` schemas; then Phase C | At least three independent scorers, and weighting defaults approved through governance | Ongoing |

**Step 0 in detail.**
- Sign bindings with an ordinary key, a hardware wallet and a Safe, through ERC-1271, and verify them through a key rotation.
- Sign records with an operating key, and verify them through a move from one host to another.
- Sync a repository through the indigo relay and Tap, once from an IP address and port and once from a hostname on port 443.
- Take a census of service URIs across both registries, and count how many orchestrators serve from a hostname on port 443.
- Read the three data sources on the development stack: the signer's topic, livepeer-node's `/metrics` and `/discovery`, and Builder Core's events feed.
- Register the experimental NSID authority, write Lexicon v0 from Appendix A, request Cloud SPE's hosting approval in scope and budget, open the upstream issues, and get quotes for hosting and RPC.

**Which steps overlap.** Step 2 runs alongside Step 1, and Steps 3 and 4 run side by side once the agent's core exists. Step 5 can start once Step 1 publishes, though its exit test needs Steps 3 and 4. Step 6's prober needs the application mode from Step 3, and its labeler needs the identity service from Step 5.

**Hosting from the start.** Every record carries its own signature ([§4.2](#42-the-binding-ceremony)), so any party can publish through the community PDS from Step 1. The agent's own repository host is optional, and is built when operators want it.

**When the shadow evaluation starts.** Step 7's four weeks count only once:
- ChatLPT, inference-gateway and their gateways have published for two weeks, with at least 99% of expected windows present;
- the parity report's payment rows match exactly, and its quality rows are within tolerance or have a known cause;
- the prober is publishing;
- at least five volunteer orchestrators publish runner rows;
- redemption anchoring works for gateway digests.

**Track U** runs alongside from Step 1, in the order of [Appendix B §B.11](appendix-b-change-list.md#b11-proposing-the-upstream-changes):
1. U-1, the signer's face value and win probability;
2. U-2, the rand hash and client tag on Batteries' usage rows;
3. U-3, the session outbox, with one record per payment session, keyed by manifest;
4. U-4, signed runner records, with the signer change that keeps the signatures;
5. U-5, signed payment challenges.

Each merges independently, and the agent adopts each as it ships. Builder Core and the SDK keep and verify the signatures from U-4 and U-5 in their own changes (BC-4, S-1). Track U is about 12–17 engineer-weeks of the team's work; the review time belongs to the maintainers. Nothing before Step 8 waits on it. A1 is complete when the session outbox, the signer fields and the Batteries usage field have shipped in releases that volunteer orchestrators run, and at least 30% of pilot sessions match three ways, or two ways where the application runs its own gateway.

**Adoption runs alongside.** Volunteer orchestrators are recruited by Step 4, and a second operator for a scorer, a relay and a mirror by Step 8.

**Phase B prerequisites.** Step 8 starts only when:
- the criteria in [§7.6](#76-shadow-phase-evaluation) have held for four weeks;
- a second operator runs an independent scorer, relay and mirror;
- the LIP has been accepted for the Lexicons, or the experimental names are formally adopted as interim;
- the safety rails are implemented in the attested discovery view and the plugin.

### 12.3 Rough calendar

The calendar counts weeks from the start of Step 0, not dates. It assumes three engineers, for Go and AT Protocol, data, and integration, with part-time SRE and security engineers ([§12.6](#126-funding-and-team)).

| Weeks | Work | Milestone |
|---|---|---|
| 1–3 | Step 0 | The hosting mode and the identity scheme are chosen |
| 4–9 | Step 1, with Step 2 alongside | Gateway records at exact parity |
| 9–14 | Steps 3 and 4, side by side | All three party types publish by about week 14 |
| 10–18 | Step 5 | The aggregator reproduces the parity of Steps 1–4 by about week 18 |
| 15–20 | Step 6 | Labels replace hand-kept test results |
| 18–22 | Step 7 | Shadow scoring runs from about week 22 |
| 22–28 | At least four weeks of shadow criteria | The Phase B proposal, at about six to seven months |
| After | Step 8, then eight weeks of observation | The case for Phase C |

The estimates are rough, and engineering is not the main uncertainty. Upstream review, which nobody in the pilot controls, sets A1's timeline. Recruiting volunteer orchestrators sets Step 4, and recruiting a second operator for a scorer, a relay and a mirror sets Step 8.

### 12.4 Upstream changes

The changes, their order and their standalone value are in [Appendix B](appendix-b-change-list.md). Two points of strategy:

- **Upstream first, with a time limit.** livepeer-node's maintainers are actively adding the operational data this plan builds on, so changes should go upstream rather than into a fork. If a change has not shipped within 12 weeks of its pull request, the plan owner decides whether volunteer orchestrators run a branch build in the meantime. That decision is open ([§15](#15-open-decisions-for-the-plan-owner)).
- **Operator value first.** Each issue describes what the change gives an operator before what it gives this proposal.

| # | Change | Owner | Phase |
|---|---|---|---|
| U-1 | Signer event fields: face value, win probability | livepeer-node | A1 |
| U-2 | Rand hash and client tag on Batteries usage rows | Batteries | A1 |
| U-3 | Orchestrator session outbox: one record per payment session, keyed by manifest | livepeer-node | A1 |
| U-4 | Signed runner records in discovery, including the signer change that keeps the signatures | livepeer-node | A1 |
| U-5 | Signed payment challenges, verified by the signer | livepeer-node | A1 |
| U-6 | Stable runner and app identity | livepeer-node | B |
| BC-1 | First-byte time on streams. Time to response headers already exists (#89). | Builder Core | A0 |
| BC-2 | Rand hash on attempt sessions | Builder Core | A0: rand hash from the signer's state; client tag after U-2 |
| BC-3 | Selection policy plugin | Builder Core plugin | A0 (shadow) |
| BC-4 | Keep and verify signed runner records and challenges: its discovery reader drops unknown fields today | Builder Core | A1, after U-4 and U-5 |
| S-1 | Verify signed runner records and challenges | SDK | A1, after U-4 and U-5 |

### 12.5 Repositories

| Repository | Status | Owner |
|---|---|---|
| `livepeer-telemetry-agent` | New | Cloud SPE |
| Chain indexer module | Extracted from Batteries | Cloud SPE, offered upstream |
| `livepeer-scorer`: scorer, labeler and recompute | New | Cloud SPE |
| `livepeer-telemetry-lexicons` | New; becomes the LIP's reference | Cloud SPE, then governance |
| Selection policy plugin | New package | Network Engineering SPE |
| Prober application and probe runner app | New | Cloud SPE |
| `livepeer-telemetry-aggregator` | New | Cloud SPE |
| livepeer-node, Batteries, SDK | Upstream pull requests | Their maintainers |

All new repositories follow the Build Track conventions:
- Beads for work tracking;
- change requests for other repositories;
- agent-readable `AGENTS.md` and `ARCHITECTURE.md`;
- forward-only migrations;
- fakes for every external system;
- CI gates for lint, types, coverage and determinism.

### 12.6 Funding and team

**Track alignment**
- **Build:** the agent, the selection policy plugin and the Builder Core additions.
- **Validate:** recomputable scores, self-dealing detection and network data as public evidence. This is the natural home for the scorer and the labeler.
- **Operate:** per-runner and per-payer telemetry for orchestrator operators.
- **Delegate:** orchestrator comparison in the Explorer.

A single treasury proposal for the aggregator's hosting and the cold archive is cleaner than spreading costs across tracks. Cloud SPE's hosting needs explicit approval either way.

**Team, through the Phase B proposal, about six to seven months ([§12.3](#123-rough-calendar)):**

| Role | Allocation |
|---|---|
| Go and AT Protocol engineer: agent, identity, relay and Tap | 1 FTE |
| Data engineer: aggregator store, parity report, scorer | 1 FTE |
| Integration engineer: livepeer-node and Batteries changes, Builder Core changes and plugin | 0.5–1 FTE |
| Security engineer: prober, canary service, probe runner app | 0.5 FTE |
| SRE: deployment, service levels, PDS, mirrors | 0.5 FTE |
| Protocol and governance lead: LIP, application and operator onboarding | 0.25 FTE |

**Running costs:**
- the aggregator ([§10.2](#102-sizing-initial-with-headroom-for-ten-times-growth));
- prober deposits and test traffic;
- a cold-archive storage line;
- bounties for volunteer orchestrators, for example a fixed bounty per orchestrator that publishes with a valid binding for four weeks.

---

## 13. Verification and quality gates

Every component is built test-first. The lists below give the behaviors each one must show, in the order we would drive them. The first item in each list is its starter test.

Two rules apply throughout:
- **Expected values come from the inputs, worked out by hand.** Small fixtures make that possible. A golden file copied from a component's own output proves only that the component is consistent with itself.
- **Invariants get property-based tests,** run over many random inputs, in addition to the examples.

### 13.1 Agent

1. **Starter test:** an empty window produces a valid record with a policy stamp, no rows and a commitment to an empty batch.
2. **Window placement:** an event recorded at 14:04:59.999 falls in the 14:00 window, and one at 14:05:00 in the 14:05 window. A call is placed by its completion time, a session by its end.
3. **Counter deltas:** deltas across consecutive windows add up to the counter's total increase. The scrape that closes one window opens the next. A restart produces a reset count and no negative values.
4. **Additivity**, property-based: merging two rows and then reading the totals gives the same result as summarizing the combined events.
5. **Republish:** rebuilding a window from the local store after a crash produces the same record, under the same key.
6. **Payment references:** prefixes are sorted and cut to the lowest 2,000. The Bloom filter contains every prefix, and client tags stay aligned with their prefixes.
7. **Redaction**, fuzzed: a field the allowlist does not name, added to any source event, never reaches the store or a record.
8. **No free text**, fuzzed: arbitrary strings injected into identifier fields are rejected, not published.
9. **Paging:** a record that would exceed 800 KB is split into pages whose rows add up to the unsplit record.
10. **Schema compatibility:** every record validates against the current schema and against the previous published version.
11. **Attested discovery view:** its output parses in Builder Core's discovery client, the signer and the SDK, and an output for the signer stays under 3 MiB. Each safety rail has its own test: stale scores fail open, the candidate floor holds, the exploration share stays within bounds under a seeded random source, and the rate-of-change cap holds.
12. **App registrations:** two apps registered by one runner produce two runner rows and one `runnerGroup` in the inventory. A client row and an orchestrator row for the same app ID match, and no runner ID appears in any record.
13. **Events feed resync:** applying the same event twice changes nothing. A 410 from the feed triggers a rebuild from the job history, and the rebuilt windows equal the ones built from the uninterrupted feed.
14. **Record signatures:** every record except the binding carries an `agentSig` that recovers to the agent's operating address. Changing any field of the record breaks it.

Three further suites run outside the inner loop:
- **Contract tests.** Each input adapter is tested against the real upstream at a pinned version: livepeer-node's metrics and discovery from v1.0.7 or later, the signer's events through Batteries' broker, and Builder Core's events feed from v0.4.0 or later. The same tests run against the fakes used in unit tests, so a fake that drifts from the real system fails.
- **Repository conformance.** Nightly, an indigo relay and Tap sync from the community PDS and, once it exists, from the agent's optional repository host. The suite checks backfill, live sync, a resync after a gap, a move between hosts, and an operating key rotation.
- **Soak.** Seven days at ten times a busy gateway's event rate, under 100 MB of RAM.

### 13.2 Aggregator

1. **Starter test:** one valid binding and one record produce one accepted row, attributed to the binding's address.
2. **Binding verification:** a record is accepted when its `agentSig` recovers to an operating address that a binding valid at the record's time lists. It is rejected when the signature recovers to any other address, or once a binding with a higher nonce for the same address appears in any repository. A binding signed by a Safe is accepted through ERC-1271, checked once and pinned to its block.
3. **Rotation and moves:** after an operating key rotation, or a move to another host, a full-repository backfill still verifies every historical record.
4. **Compromise:** records signed with a compromised operating key that were first seen after the compromise are rejected; earlier ones stay accepted. A record that a host wrote without the operating key is rejected.
5. **Address mapping:** node accounts and both service registries resolve to one registered address. An address with no binding stays unresolved and is never merged.
6. **Matching:** each of one payment session's rand hashes matches across a gateway's several windows and the orchestrator's single record for that session. A prefix copied from a public digest, without a valid client tag, is not counted for the copier.
7. **Redemption anchoring:** a redemption's revealed secret anchors exactly the rows that hold its prefix.
8. **Amendments:** a record changed after it became final is flagged as an amendment, and scorers use the version current at their freeze time.
9. **Determinism:** replaying the same record log produces identical checksums at every layer, using the aggregator's replay harness.
10. **Corroboration under attack:** synthetic worlds with known truth, injected misreporting and injected self-dealing are detected at the published thresholds.

### 13.3 Phase A parity

Parity is the outer acceptance test for the whole pipeline. The inner tests show that each part behaves as specified; parity shows that the parts together count what the participants' own records count.

The proposal's [§7.3](README.md#73-proving-the-new-pipeline-counts-correctly) table is computed per hour and orchestrator for every pilot participant. It compares published records with:
- Batteries' ledger, for payments;
- Builder Core's attempts and cost classes, for outcomes;
- livepeer-node's metrics, for orchestrator quality;
- the chain, for redemptions.

Payment rows must match exactly. Quality rows have the tolerances the proposal gives. A failure stops Step 7's shadow evaluation from starting until it is explained ([§12.2](#122-steps-and-exit-tests)).

### 13.4 Scorer

1. **Starter test:** one orchestrator with hand-built inputs produces the score worked out by hand from the formula.
2. **Recompute:** a daily recompute of a random 5% of shards, from public mirrors, reproduces them byte for byte.
3. **Versioning:** a formula change ships as a new formula version, never in place.
4. **Reporting:** a shadow-evaluation report is generated and published weekly.

---

## 14. Risks

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| K1 | Upstream changes to livepeer-node or Batteries stall | Medium | High | A0 needs none of the changes, and the metrics it reads are in v1.0.7; each change is small and standalone; issues framed by operator value; a time-limited decision on branch builds |
| K2 | Applications decline to publish | Medium | High | Publication modes (R8); probers cover every orchestrator; applications get shared scores and labels whether or not they publish |
| K3 | Few orchestrators publish | Medium | Medium | Application and probe records score orchestrators without them; bounties; per-payer accounting as the operator's own benefit |
| K4 | Builder Core's events feed changes incompatibly during the pilot | Low | Medium | Contract tests pin the feed's version; the agent treats payloads as snapshots and resyncs on a 410; as a fallback, it polls the paged job history (`GET /v1/jobs`) and each job's cost with an auditor key, rather than reading Builder Core's tables |
| K5 | The optional repository host is harder than expected | Medium | Low | Nothing waits for it: every party can publish through a community PDS, because each record carries its own signature |
| K6 | AT Protocol changes: sync, Lexicon resolution, PLC governance; Tap is still in beta | Medium | Medium | Pinned indigo and Tap versions; conformance CI; Ethereum-rooted trust makes PLC replaceable |
| K7 | Scores are gamed | Medium | High | Redemption anchoring, weighting, labels, quorum, rate-of-change caps, the exploration share |
| K8 | Scores harm selection | Low–medium | High | The shadow phase, counterfactual replay, fail-open, the candidate floor |
| K9 | Traffic concentrates because many applications follow the same labels | Medium | Medium | The exploration share and the candidate floor; the concentration criterion in §7.6; labeler diversity |
| K10 | Cloud SPE runs too much | High at first | Medium | A second operator's relay, mirror and scorer are prerequisites for Phase B (Step 8); everything is recomputable |
| K11 | A privacy incident from misconfiguration | Low | High | Allowlist redaction, the no-free-text rule, no schema fields for private data |
| K12 | Governance delays the LIP | Medium | Medium | The experimental namespace; formal interim adoption; the LIP started during A0 |
| K13 | Readers treat telemetry, or an absent `secret-misuse` label, as proof that an orchestrator protects workload confidentiality | Medium | High | The explicit non-goal (proposal §12); label documentation states that absence is not evidence; sensitive applications use `approved` orchestrators until attestation exists |
| K14 | Probes become recognizable, so integrity checks see only honest behavior | Medium | Medium | Canaries shaped like real secrets, a shared gateway, rotating deposits, `probe-special-treatment` comparisons |
| K15 | The two service registries disagree about an orchestrator | Medium | Low | The identity service reads both and records conflicts; inventory records are tied to bindings |
| K16 | livepeer-node changes how it identifies runners or apps again, as #44 did, before the Lexicons are adopted | Medium | Low | The agent's input adapters isolate the source models; contract tests pin releases; the pilot publishes under experimental names, so a schema change before the LIP costs a migration, not a breaking change |
| K17 | Standard relays refuse repository hosts on an IP address or a port other than 443 | Medium | Low | Step 0 tests it; such parties publish through a community PDS with no loss of trust; the Livepeer-scoped relay can crawl them where needed |
| K18 | A community PDS operator alters the records of the applications, probers or scorers it hosts, which have no binding | Low | Medium | Their records count only as far as others corroborate them; independent scorers are hosted apart from the aggregator's operator; a second community PDS (Appendix C, question 30) |

---

## 15. Open decisions for the plan owner

The design's decisions are recorded in [Appendix C](appendix-c-decisions-and-open-questions.md). These decisions about the work itself remain open before Step 0 closes:

1. **Who owns the work?** Is the agent a Build Track deliverable, a Validate Track deliverable, or a separate treasury proposal? The answer decides the approval route for Cloud SPE's hosting.
2. **Is there a contact for the `livepeer.network` domain,** so the Lexicon publication path can be confirmed early?
3. **Which publication mode will ChatLPT and inference-gateway use** for their first records: `full` or `delayed`?
4. **Upstream only, or branch builds as a fallback?** If an A1 change has not shipped within its time limit, should volunteer orchestrators run a branch build?
5. **Which gateway will the prober pay through,** so that its traffic does not stand out?

---

## Sources

- AT Protocol DID specification, on `did:web` restrictions and key types: <https://atproto.com/specs/did>
- AT Protocol labels: <https://atproto.com/specs/label>
- Introducing Tap: <https://docs.bsky.app/blog/introducing-tap>
- Tap command reference: <https://pkg.go.dev/github.com/bluesky-social/indigo/cmd/tap>
- AT Protocol Spaces alpha: <https://atproto.com/blog/atproto-spaces-alpha>
- Cocoon (Go PDS): <https://github.com/haileyok/cocoon>
- rsky-pds `did:plc`-only issue: <https://github.com/blacksky-algorithms/rsky/issues/296>
- Code and documents checked on 21 and 22 December 2026:
  - livepeer/node at `cadae5c` on `main` (release v1.0.13 plus #146, #147 and #149), including `docs/metrics.md`, `docs/discovery.md`, `docs/http-api.md` and `docs/orchestrator.md`;
  - Clearinghouse Batteries at `c2a5aaa` (v0.0.4);
  - livepeer-builder-core (Builder Core) at tag `v0.4.2`, including its engine, payments, discovery and events contracts (`docs/contracts/events.md`) and `ARCHITECTURE.md`;
  - livepeer-python-gateway at `cd0fdd9` (upstream main);
  - inference-gateway and ChatLPT, including inference-gateway's capability probe results of 2026-10-26.
