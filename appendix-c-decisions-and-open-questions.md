# Appendix C: Decisions and open questions

*Companion to [Operator-Owned Telemetry for the Livepeer Network](README.md). This appendix records what the authors have already decided, so reviewers can focus their feedback on what remains open.*

*Status: proposal for discussion. Last updated 22 December 2026.*

## C.1 Decisions taken

| # | Decision | Reason |
|---|---|---|
| D1 | Identities use `did:plc` by default, with `did:web` as an option. The Ethereum-signed binding is the root of trust: it lists the operating keys that sign each record. A repository can be hosted by the participant's telemetry agent, by a community PDS, or by the participant's own PDS, and it can move between them without a new binding. | AT Protocol allows `did:web` only on port 443, and many orchestrators serve on other ports or bare IP addresses (R7). The binding limits the PLC directory to availability. Each record carries its publisher's signature, so a participant keeps its keys under every hosting mode (R2), and a host can withhold its records but not forge them. Parties without a binding that use a community PDS rely on that PDS's operator. |
| D2 | Orchestrators sign each runner record in their discovery responses, and each payment challenge, with an operating key their binding lists. The key is dedicated and holds no funds. | Makes price, capacity and hardware claims attributable. Per-record signatures survive discovery services, which merge runners from many sources. A node may hold no wallet at all, and never holds the registered key, so neither can sign offers. |
| D3 | Scores begin in a shadow phase, then filter selection, then weight it. | Scores must be shown to predict outcomes before they affect traffic. |
| D4 | Publishing is not mandated. Applications and signers may treat absent data as lower confidence. | Keeps participation voluntary while rewarding it. |
| D5 | The operator is always accountable for its runners, including remote pool members. | Operators need per-runner measurements to remove poor pool members. That is also their first reason to run the telemetry. |
| D6 | History is preserved in three tiers: participants' repositories, independent mirrors, and cold per-round exports. | Participants can delete their own records; accountability needs copies they do not control. |
| D7 | Regions are defined relative to the observing application or prober, using measured latency. | The network has no authoritative region assignment. Selection needs performance from the observer's own position. |
| D8 | Publish at the operator level, never at the end-user or customer level. | Operators are public; their customers and users are not. Public archives cannot honor deletion requests. |
| D9 | Self-dealing is flagged by labelers and down-weighted, not ignored. Participants may declare affiliations, which are kept out of independent corroboration but not penalized. | It cannot be eliminated. Diverse applications and probes mitigate it, and declaration rewards honesty. |
| D10 | The `network.livepeer.*` schemas are governed through a LIP. The pilot publishes under an experimental namespace controlled by Cloud SPE, and migrates at adoption. | Published Lexicons cannot change incompatibly, so versioning must be agreed before anything is published under the final names. |
| D11 | The pilot covers Live Runner work on livepeer-node, by applications built on Builder Core. Its participants are ChatLPT and inference-gateway, the gateways that pay for them, Cloud SPE, volunteer orchestrators, and Livepeer Inc's Livepeer Agent once the system is built. | The Network Engineering SPE is onboarding applications of this kind, and each of them curates orchestrators by hand today. |
| D12 | Phase A compares measurements from published records with each participant's own records: the Batteries ledger, Builder Core's attempts and costs, livepeer-node's metrics, and the chain. Cloud SPE's first formula, `lr-v1`, has no special standing. | Measurements should agree between honest pipelines. Formulas are policy and must be allowed to compete. No network-wide measurement of Live Runner work exists yet to compare against. |
| D13 | The clients in scope are Builder Core applications. Applications that use the Python SDK directly can read the same attested discovery view. | Builder Core is the engine the onboarded applications use, and it records the client's view. |
| D14 | Host abuse is detected and recorded, not prevented. Applications that handle sensitive data use only orchestrators they have vetted until attestation is affordable. | No published record can prove an orchestrator left an application's secrets alone. Test traffic can catch some abuse, and labels make each catch follow the orchestrator to every consumer. |
| D15 | Vetting is published as `approved` labels on an orchestrator's offering of one work key and version, not kept in private lists. | Applications can share evidence without sharing a list, and no one depends on a single party's view. |
| D16 | Host-level scanning on orchestrator machines is not proposed. | The operator controls the machine being scanned, so a scan's report is another self-report. |
| D17 | Each application publishes under its own identity. A gateway run by a different party publishes under its own. A party that plays two roles publishes both from one repository. | Each party is accountable for its own claims, and the relationship between two roles of one party stays visible. |
| D18 | A gateway is a remote signer together with the Ethereum address that holds its TicketBroker deposit and reserve. That address is its identity. | It is the only on-chain anchor a payer has, and every ticket it signs names it. |
| D19 | Publishing is optional for each application. Every publisher chooses a publication mode, `full`, `delayed` or `coarse`, and declares it in a signed policy record. | An application's volume with each orchestrator is commercial information (R8). Corroboration works in every mode. |
| D20 | Every publisher runs the same telemetry agent: one Go binary, separate from the software it reads, and outside every request path. | One artifact for every role keeps participation cheap (R7), and stopping the agent stops publication and nothing else. |
| D21 | One record per publisher per window, carrying an array of rows, under a key derived from the window. | Keeps every repository far below its size ceiling, and makes a republish replace the record instead of duplicating it. |
| D22 | Records are matched on the recipient rand hash, published as 8-byte prefixes. A row lists at most 2,000, with a Bloom filter for the rest. Each publisher chooses five-minute or per-round windows. | No single party chooses the rand hash, all three parties hold it, and redemptions reveal it on-chain. Prefixes cut its size by three quarters, and collisions are negligible. |
| D23 | Phase A is split. A0 needs no upstream change; A1 adds the changes to livepeer-node and Batteries. A0's orchestrator mode needs livepeer-node v1.0.7 or later, which ships the metrics. | Evidence can begin before upstream review, which no one in the pilot controls. |
| D24 | Scores and labels reach selection through an attested discovery view in livepeer-node's `/discovery` format, and through a Builder Core selection policy plugin. | Builder Core, the remote signer and the discovery service all accept that format already, so none of them changes. |
| D25 | Application and prober modes need Builder Core v0.4.0 or later, which ships the events feed. Gateway mode, the chain indexer and the aggregator do not read Builder Core. | The events feed is the only Builder Core interface the agent reads, so nothing else waits for Builder Core's later releases. |
| D26 | Cloud SPE is the first prober, built as an ordinary Builder Core application, and pays through a gateway that real applications also use. | It measures what an application would get, and its payments do not single out its probes. |
| D27 | From Phase B, five safety rails apply: fail open, a candidate floor, an exploration share that is never zero, a cap on how fast a score can move, and a quorum of independent scorers. | Scores must not be able to concentrate traffic, starve new orchestrators, or let one scorer control selection. |
| D28 | Labels about an orchestrator and a work key together attach to an `orch.offering` record, one per work key the orchestrator offers. | AT Protocol labels attach to a DID or a record. Approvals and capabilities concern a work key, not the whole orchestrator. |
| D29 | Cloud SPE runs a relay scoped to Livepeer participants from Phase A0. A second operator runs another by the end of Phase A. | Every further aggregator would otherwise subscribe to every repository host. |
| D30 | Every summary commits to a Merkle root over its already-redacted raw events. Serving raw batches is optional until Phase B. | Keeps audits possible without making every participant run an audit service from day one. |
| D31 | From A1, an application proves which sessions it paid for with a client tag that Batteries derives from a per-key secret. Gateways publish only a hash of each tag. | Rand hash prefixes are public, so without tags anyone could copy a gateway's sessions into an observation and misreport them. |
| D32 | Verification is per record. A record from a party with a binding counts if its `agentSig` recovers to an operating address that a binding valid at the record's time lists. A record's time is when an independent relay or mirror first saw it. | AT Protocol signs commits with the key of the server that hosts the repository, so a commit's signature shows only where a record is stored. Checking the binding at the record's window would reject a repository's whole history after a key rotation. |
| D33 | This design's mirrors keep records after their authors delete them, and the LIP says so. | Accountability is the mirrors' purpose. Network mirrors such as Hubble honor deletion, so they cannot serve it. Records hold no personal data, which makes keeping them acceptable. |
| D34 | Records identify an app registration by its app ID. Runner IDs are not published. An inventory record groups the apps that share a runner by a number that means something only within that record. | Since livepeer-node's #44, one runner can register several apps, each with its own ID. The app ID appears in every runner URL, in its path or its hostname, so the orchestrator's metrics and Builder Core's attempts both carry it, and their rows match on it. Consumers map URLs to app IDs through the inventory rather than by parsing them. Runner IDs are not in discovery, and their operators may choose them freely. |
| D35 | The signer event change (U-1) adds face value and win probability only, not a runner or app ID. | The signer receives the ticket parameters, the app name and the manifest ID, none of which names the app registration. Adding one would need an SDK change too. The orchestrator's session outbox carries the app ID, and the rand hash joins it to the gateway's records. |
| D36 | An application's latency to an orchestrator is the time to the runner's response headers, from Builder Core's call timings. Time to first byte is measured for streams only. | Builder Core already records it, and it excludes signing, so a slow signer does not count against the orchestrator. It times the same span as the orchestrator's header latency, so the difference is the network path. |
| D37 | A binding signed by a contract account, such as a Safe, is verified through ERC-1271 when an aggregator first sees it, and the result is recorded with that block. Bindings from ordinary accounts are verified with `ecrecover`. | livepeer-node's main branch requires the registered wallet to be off the working machine and recommends a hardware wallet or a Safe (#149, not yet released). A Safe signs through its contract, so its signature does not recover to an address, and its owners can change later. A binding it signed stays valid; new owners issue one with a higher nonce. |
| D38 | The orchestrator's session outbox (U-3) writes one record per payment session, keyed by manifest, listing every rand hash the session used. | livepeer-node keys payment sessions by manifest and charges per manifest, but draws a fresh rand hash for every challenge and refresh. A record per rand hash would split one session's charges across several records. |

## C.2 Context the decisions rest on

- **The stack.** Live Runner work runs on:
  - livepeer-node: the orchestrator, the remote signer, the discovery service, the redeemer and the chain tool;
  - Clearinghouse Batteries;
  - the Python gateway SDK.

  Live Runners do the work on GPU servers. Orchestrators advertise them, proxy traffic to them, and get paid.
- **Builder Core and its applications.** Builder Core is the engine that enterprise applications build on. The Network Engineering SPE's sample applications, ChatLPT and inference-gateway, are the first. The SPE plans to onboard more. Builder Core runs as a work engine, a payment clearinghouse, or both (`LPB_ROLE`). A payment clearinghouse serves its tenants a runner list and a signer.
- **Curation today.**
  - ChatLPT keeps a hand-picked list of five orchestrators. It found that three of them use self-signed certificates, which Builder Core cannot verify.
  - inference-gateway ran 34 test operations on 26 October 2026 to establish which orchestrators and features work for its models, and committed the results to its repository.
- **Telemetry today.**
  - livepeer-node v1.0.7, released on 12 November 2026, ships detailed operational metrics per app registration and runner. They have no payer dimension and no per-session records.
  - The signer reports every signing to its operator's Batteries.
  - Builder Core records every attempt, its call timings and its cost in the application's database. Since v0.4.0, its events feed serves them. An auditor key reads every actor's events within one tenant, and no key reads two tenants.
- **Gateways.** An application may run its own gateway, as ChatLPT does, or pay through someone else's.
- **Probers.** Cloud SPE, funded by the treasury, sends test jobs. Livepeer Inc's Livepeer Agent is expected to join once the system is built.
- **Registries.** livepeer-node's chain tool writes the protocol `ServiceRegistry`. `livepeer-onchain-discovery` reads the `AIServiceRegistry`. Builder Core reads no registry: it takes runners from the discovery source that `LPB_DISCOVERY_URL` names.
- **Discovery.** One source's response may be up to 3 MiB, about 6,000 runner records. Each entry names its orchestrator's Ethereum address, and the signer can filter on it.
- **Keys.** livepeer-node's main branch (#149, not yet released) requires an orchestrator's registered wallet to be off the working machine, and recommends a hardware wallet or a Safe. A node can run with no wallet at all, sending its winning tickets to a remote redeemer.
- **Runner identity.** Since #44, a runner can register several apps with one orchestrator, each with its own ID, route, version, capacity and price. livepeer-node generates app IDs unless the runner keeps them, and keeps runner credentials in memory only.

## C.3 Open questions

### Scope and participation

1. Should an SPE that onboards applications run a shared approval labeler, or should each application publish only its own approvals? A shared labeler saves duplicated vetting. It also makes the SPE a likely default gatekeeper.
2. What would persuade an application to publish its observations, and in which mode?
3. What role will the Livepeer Agent play: application, prober, or both?

### Identity and inventory

4. Is the rotation and compromise procedure in the implementation plan ([§4.3](implementation-plan.md#43-rotation-and-compromise)) sufficient, particularly when an operating key is compromised but the registered key is not?
5. Which service registry should be authoritative for an orchestrator's service URI, given that livepeer-node's chain tool writes `ServiceRegistry` and `livepeer-onchain-discovery` reads `AIServiceRegistry`?
6. Should the inventory record eventually be referenced from a contract, and if so, through what governance path?
7. Do standard relays crawl repository hosts on a bare IP address or a port other than 443? Parties that cannot serve a hostname on port 443 can use a community PDS instead. Separately, does the agent's optional repository host pass conformance tests against the indigo relay and Tap?

### Data

8. Are livepeer-node's histogram buckets, adopted as `latency-ms-v1`, dense enough between 250 ms and 2.5 s? If not, should the session outbox carry each single-shot call's header latency, so that a denser bound set can be built without changing the metrics?
9. How long must participants retain raw events for audit?
10. Is the clock policy proposed in the implementation plan ([§5.4](implementation-plan.md#54-clock-policy)) acceptable: refuse to publish beyond a two-second clock offset, and match a rand hash anywhere within its session's span?
11. Is a gateway's coarsened count of paying API keys safe to publish, or should it be dropped?

### Trust

12. What thresholds should the self-dealing signals use, given that some legitimate operators run several roles?
13. How should consumers weigh the observations of an application that runs its own gateway, whose observations and ledger digests are not independent?
14. How many independent scorers must exist before Phase C, and who decides that the number has been reached?
15. If many applications follow the same labels, are the proposed exploration share and candidate floor enough to prevent traffic from concentrating?

### Operations and funding

16. Who operates mirrors and the cold archive, and how are they funded?
17. Should cold exports be anchored on-chain each round?
18. Which shared gateway should probers pay through, and how should their deposits be funded and rotated?
19. Who controls the `livepeer.network` domain, through which Lexicon resolution runs?

### Upstream

20. Will livepeer-node's maintainers accept the session outbox, signed runner records (with the signer change that keeps their signatures) and signed challenges, and in what form?
21. Will Batteries' maintainers accept the rand hash and client tag on usage rows? The agent's Kafka credential needs no change, because Batteries already supports read-only users (`allow = ["read"]`).

### Workload integrity

22. Who runs canary monitoring, and in what form should evidence of use be published so that others can check it?
23. How can canary secrets be made indistinguishable from real application secrets, given that an operator who recognizes them can leave them alone?
24. Which TLS and DNS checks can a probe run without being recognizable as a probe?
25. Should a runner's version be an image digest, a signed release, or both?
26. Which attestation technologies are affordable enough to support, and when should `attested` labels begin to affect selection?
27. How should an application or SPE that trusts several labelers combine their approval and exclusion labels into one decision?
28. TLS and DNS checks need a probe runner app on the orchestrator's hosts. Will orchestrators host one, and is a check that the orchestrator knows about worth running?

### Hosting, keys and clearinghouses

29. Should bindings support contract wallets other than a Safe? Should an aggregator re-check a Safe's binding when the Safe's owners change, or only when a new binding appears?
30. Who besides Cloud SPE will run a community PDS? Applications, probers and scorers have no binding and must trust their host, so an independent scorer needs a host that is independent of the aggregator.
31. A payment clearinghouse serves many tenants from one runner list and one signer. Should scores filter that list for every tenant, in the clearinghouse's discovery source, or only inside each tenant's work engine?
