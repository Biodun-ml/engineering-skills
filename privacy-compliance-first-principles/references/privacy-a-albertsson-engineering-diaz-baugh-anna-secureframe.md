# privacy-a — cross-cutting principles

1. **Start from a precisely specified function, then minimise.** Define the exact output a feature must produce, then minimise the inputs, who must be trusted, where data sits (device vs central), copies and retention. Open-ended "we might use it later" purposes make privacy guarantees impossible. [Diaz/Gürses/Troncoso, Engineering Privacy by Design; Privacy Kitchen, purpose limitation and minimisation]
2. **Minimisation is the cheapest security control.** Data you never collected or already deleted cannot leak, needs no DSAR search and costs no storage. Deleting unneeded data is usually the first compliance win. [Privacy Kitchen; HiringHub/freeCodeCamp; Diaz]
3. **Prefer computing on the client or on sealed data over central collection.** Local computation with commitments, homomorphic sums or anonymous credentials can deliver the same function (billing, eligibility, uniqueness) without a central honeypot. Model two adversaries: the operator/insider for privacy, the user for fraud. [Diaz, road tolling and e-petitions]
4. **Abuse prevention rarely needs identity.** Deterministic per-context tags (e.g. one per petition) catch duplicates without re-identifying anyone, and random spot checks plus penalties make cheating uneconomic. [Diaz]
5. **Plan erasure before data spreads.** In immutable data lakes PII copies multiply; choose an erasure pattern on day one: ejected record (PII in one table, IDs everywhere), crypto-shredding / lost key (per-user keys; delete key = forget), or orchestrated reprocessing. [Albertsson, Privacy by design]
6. **Never use personal data as keys.** No national IDs, emails or phone numbers as join keys or in shareable URLs; use opaque internal IDs. Unsalted hashes of identifiers are not anonymisation. [Albertsson]
7. **"Anonymised" is usually pseudonymous.** Linkage (Netflix Prize via IMDb), triangulated aggregates and model inversion re-identify people. Never publish datasets assuming anonymity; treat ML models trained on personal data as personal-data-bearing. [Albertsson; Diaz on anonymity sets and network-layer leaks]
8. **Classify data and make the class visible everywhere.** Use 3–4 tiers (public / confidential / personal / highly restricted), with the tier in table, field, path and URL names. Free text is sensitive by default; combinations can raise the tier. [Albertsson; Uber Enigma]
9. **Keep a living data inventory and map, including non-production.** Cover dev laptops, staging, backups, logs, analytics, CDNs, vendors and paper; mature from database-level to column-level tags to lineage and violation detection. It powers reviews, DSARs and scoping. [Uber Enigma; HiringHub; SISA PCI 12.5.2]
10. **Consent and erasure join against the *latest* state.** Withdrawal applies to future processing of old data, so pipelines read the current consent and forget lists, not the same-date snapshot. Publish tombstones so downstream stores purge. [Albertsson]
11. **Deletion is a service, not a script.** Use a central orchestrator that calls each data custodian, retries failures, keeps an audit trail, and has a cool-off window (users changing their mind, account-takeover protection). Physical deletion in distributed stores (Cassandra tombstones, VM and block layers) needs storage expertise; fewer storage technologies means fewer places for remnants. [Uber Enigma; Albertsson]
12. **Controls must be appropriate, effective, state-of-the-art and demonstrable.** Blanket encryption alone is not compliance. Accountability means proving what you did to regulators, auditors, investors and customers. [Uber Enigma; Privacy Kitchen, accountability principle; Secureframe, auditors test that you did what you wrote]
13. **Pave the road.** Shared platform services (deletion, consent, export, a governed data CLI) plus lightweight technical privacy reviews (what, from where, stored where, who accesses, why, how long) and embedded champions scale privacy in agile, microservice teams better than checklists. [Uber Enigma; Albertsson; Diaz on checklists being ticked without design change]
14. **Retention is the hardest principle in practice.** Every dataset needs a reasoned TTL ("forever, just in case" is unacceptable), deletion or anonymisation at expiry, and statutory periods (tax, payments, AML) honoured; key escrow can reconcile long legal holds with erasure requests. [Privacy Kitchen; Albertsson]
15. **Scope is the cost driver for PCI DSS.** Classify CDE (Cat 1), connected/security-impacting (Cat 2) and out of scope (Cat 3). Shrink scope with a dedicated cloud account, isolated VPCs (peering is non-transitive), API gateways, and above all by never touching PANs (PSP-hosted fields, tokenisation). Re-confirm scope every 12 months (6 for service providers) and on significant change. [SISA PCI scoping]
16. **Shared responsibility is where compliance breaks.** A provider's attestation (get the AOC, not a badge) covers only its layer; encryption settings, key rotation, IAM, OS patching and app config remain yours. [SISA]
17. **Automate human-in-the-loop controls.** Joiner/leaver access, access reviews, background checks and PR approvals fail when one person is absent. Encode them in SSO, branch protection, CI gates and scheduled jobs so evidence produces itself. [Secureframe SOC 2; HiringHub on leavers keeping production passwords]
18. **Security certification is not privacy compliance.** ISO 27001 or SOC 2 cover one of the seven GDPR principles; privacy also needs lawful basis, purpose, minimisation, accuracy, retention and rights handling. SOC 2 is mainly a B2B sales enabler. [Privacy Kitchen; Secureframe]
19. **Build one principles-based framework, tailored per jurisdiction.** The seven Article 5 principles descend from Convention 108 (1981) and recur in NDPA 2023 (Nigeria), LGPD, CCPA and DPDP, so one control set can serve Tereka (NDPA/GAID), Trameter (GDPR/UK GDPR) and Riselist. [Privacy Kitchen]

---

## Lars Albertsson (Jfokus) — Privacy by design (https://www.youtube.com/watch?v=UsF-E_QgBUU)
**Core idea in one line: modern immutable, event-oriented data lakes copy personal data everywhere, so erasure, retention and access control must be designed in from day one with patterns like ejected records, crypto-shredding (lost key) and tombstones.**

- **Mental models / first principles**
  - The old LAMP world had one mutable database: erasure meant deleting rows. Modern data platforms store every raw event forever in a "cold/raw zone", then build derived datasets with immutable, functional-style jobs (a dataset is written once; jobs are pure functions producing new datasets). This gives reproducibility, safe experimentation and speed, and it is why data-driven firms (Spotify, Netflix, Zalando) win share. The price: personal data gets copied into hundreds or thousands of derived datasets, so the right to be forgotten becomes the hardest GDPR requirement and gets more expensive the longer you postpone it ("privacy debt").
  - Hiding data where "it is hard to find" protects users from curious employees, not from a breach. If data you should have deleted leaks, you are liable.
  - Every processing of personal data needs a lawful basis; consent is only one. Regulation-driven processing (e.g., a bank's anti-money-laundering checks) cannot be opted out of.
- **Mechanisms**
  - *Data lake layout:* ingress -> raw/cold store -> refinement pipelines -> egress to serving stores (SQL/NoSQL). A **workflow orchestrator** (Luigi, Airflow) is the "make" of data: it walks the dependency graph, builds missing datasets, looks back N days and retries failures. Not using one is called the most common data-engineering mistake; reprocessing-based deletion is impossible without one.
  - *Classification:* tag every dataset/field with ~3 levels: non-sensitive (aggregates), personal (name, username, national ID), sensitive (messages, health, finances, politics). Free-text messages must be assumed sensitive. Combining: sensitive+anything = sensitive; aggregates are usually safe, but many non-sensitive aggregates can be triangulated back to an individual (map-based "average income by area" queries revealed individuals' incomes), and ML models can leak training data. Put the colour/level into table names, file paths, field names and internal URLs.
  - *Consent in pipelines:* normally you join events with the user snapshot *from the same date*. Consent is the exception: always join the **latest** consent, because withdrawal applies to all future processing, including of old data, but does not require undoing past processing.
  - *Discarding:* best option is not keeping personal data. Join demographics (age band, region) then drop the user ID: anonymous data falls outside GDPR. Pseudonymisation replaces the ID with a hash: stable unsalted hash keeps long-term profiles (recommendations) but less privacy; salted/rotated hash gives more privacy, less value.
  - *Erasure strategies:*
    1. **Reprocess everything** from corrected raw data via the orchestrator. Powerful but needs centralised, tightly coordinated engineering; poor fit for autonomous-team cultures. Egress stores still need separate cleanup.
    2. **Ejected record:** split PII from events at ingestion into a PII table keyed by a technical ID; pipelines copy only the ID and join when they truly need PII. Forget = delete the PII row. Result is pseudonymisation (ID remains); full anonymisation would need per-event IDs, much more data.
    3. **Functional delete:** never mutate files; produce a new dataset version with forgotten users filtered out, daily, depending on the *latest* forget list. Keep old versions only weeks for rollback (GDPR gives about one month to respond).
    4. **Lost key / crypto-shredding:** encrypt PII per user, store keys in a key table, copy ciphertext freely; forget = delete the key. Breach of either keys or data alone yields nothing. Cost: every job must decrypt (easy in Spark/Flink/MapReduce, harder in SQL without UDFs). Extensions: separate keys per data category (forget GPS, keep watch history); encrypt join keys to forget the *link* between datasets; escrow the key (vault, authority, or hand it to the user) to satisfy long legal retention in banks/insurers while honouring erasure.
  - Worked pipeline: new users -> generate keys -> encrypt PII -> append to ever-growing user dataset; user-keys dataset = previous keys + new keys - forgotten users; raw page views encrypted into a pseudonymous dataset; DAU computed without decrypting; only the job needing emails joins keys and decrypts, writing to a clear-text egress DB with retention.
  - **Tombstones:** publish the forget list as a feed that egress services subscribe to so they delete their own copies.
  - Physical deletion is hard: Cassandra writes tombstones and only compacts later; disconnected nodes may not see them; some configs never purge. Every layer (block storage, VMs, containers) can keep remnants that a breach could dump. Use few storage/virtualisation technologies; cycling nodes is one practical purge strategy.
  - **Retention** is easier than erasure: drop whole datasets by age; "freeze" derived datasets into the cold store so orchestration doesn't rebuild them.
  - **Streaming:** same patterns; most send handles (ejected record) rather than PII through streams; lost-key also works; retention mostly natural.
  - **Rectification:** humans are terrible pipeline stages; instead emit partial results, provide a curation service, and feed curation overrides back as a dataset that takes precedence.
- **Decisions & trade-offs**
  - Anonymise-at-ingestion: simple, but limits value and is often re-identifiable. Preferred: full data inside a controlled lake, privacy filtering at **egress** into locked-down stores. Requires stricter operational control inside the lake.
  - Ejected record vs lost key: ejected is simpler (plain joins, SQL-friendly) but the PII table is a juicy breach target; lost key gives better breach resistance at the cost of decrypt everywhere.
  - Reprocess-all only suits centralised cultures.
- **Rules of thumb**
  - Never use personal data (national IDs, emails, phone numbers) as keys in data models.
  - Never publish "anonymised" data: it is probably only pseudonymous (Netflix Prize data re-identified via IMDb ratings).
  - Never put usernames or personal data in shareable URLs.
  - Build a single platform CLI/gateway with baked-in config and policies (e.g., experiment data auto-deleted) — governance that enables rather than restricts; it also gave visibility and later cost controls (cluster cap of 100 nodes).
  - Plan erasure before data spreads; the cleanup debt grows rapidly.
- **Failure modes** — PII sprayed across thousands of copies of the user table; "deleted" data surviving in distributed stores; re-identification of published datasets; triangulation of aggregates; model inversion.
- **(note:** the talk is ~2018. GDPR's response window is one month, extendable by two more for complex requests. Netflix Prize de-anonymisation was Narayanan & Shmatikov 2008. Unsalted hashes of emails/phone numbers are trivially reversible by brute force and should be treated as personal data, not anonymous; use keyed HMAC with a secret key.)
- **Relevance to Sam**
  - *Tereka:* financial data is "sensitive" tier. Use crypto-shredding per user from day one (per-user data keys in a KMS, envelope encryption) so account deletion under NDPA/GAID and GDPR is a key delete, including in backups and analytics copies. Never key anything on BVN/NIN/phone; use internal UUIDs. Analytics should run on pseudonymous IDs (HMAC with secret, rotated per purpose).
  - *Trameter:* booking events with passenger names/passport numbers should be split at ingestion (ejected record): events carry booking_id/user_id, PII lives in one locked store. Publish a tombstone feed so supplier-sync caches, email tools and search indexes purge on erasure. Statutory retention (tax, payments, chargebacks) can be honoured with key escrow while still answering erasure requests.
  - *Riselist:* creator payout details and brand contracts: keep payout data in a separate restricted store; shareable creator profile links must use opaque slugs.
  - Use an orchestrator (Airflow/Dagster) from the start for GeoNames/GTFS and user pipelines; it is also the enabler for reprocessing-based compliance.

## Uber privacy engineering (USENIX Enigma 2020) — Privacy at Speed: Privacy by Design for Agile Development at Uber (https://www.youtube.com/watch?v=zLVGHw346E0)
**Core idea in one line: GDPR's privacy-by-design asks for controls that are appropriate, effective and demonstrable, and at microservice/agile scale you get there with data classification, an automated data inventory, lightweight technical privacy reviews, champions, and shared platform services (deletion, consent, export) that engineers can adopt with little effort.**
(Speaker's name is not stated in the transcript; an Uber privacy engineer.)

- **Mental models / first principles**
  - Privacy by design dates from 1995 (Cavoukian's principles: user-centric, transparent, private by default, positive-sum rather than privacy-vs-security). It stayed niche because it was high-level and unenforced; GDPR Art. 25 made it law but deliberately lists no specific controls.
  - GDPR's tests for a control: **appropriate** (actually reduces risk to the individual; a blanket "we encrypt everything" is not compliance), **effective** (you can demonstrate it works, by metrics, expert checks or audits), **state of the art** (current best practice, not experimental tech), **cost** (never an excuse to skip, but you may pick the cheaper equally effective control, e.g. periodic batch removal instead of a vendor's pricey automated deletion), and **context/purpose/risk** (health data needs stronger controls than name+address; even emailing sleep-apnoea product info implies a diagnosis).
  - Controls must span the whole SDLC: tech-stack and vendor choices, prototypes, launch, and after launch (effectiveness checks, breach handling, deletion when no longer needed, vendor review). NIST Privacy Framework (Jan 2020) says the same.
  - Regulator guidance implicitly assumes waterfall plus a monolith. Uber has 30+ apps and 3,000+ microservices, agile requirements that change, mixed structured/unstructured data, and stale architecture docs whose original authors have left. Off-the-shelf discovery tools often don't scale.
- **Mechanisms**
  - **Classification tiers** from highly restricted (driver's licence: highly linkable, high impact) through confidential (car make/model/colour: linkable in combination) to public (brochure content). Built iteratively: privacy legal drafts categories from laws; privacy engineering + infosec propose controls; both are refined through real reviews.
  - **Data inventory** with automated tagging, then owner verification. Maturity path: database-level tags -> column-level -> full lineage of an individual's data -> monitoring that detects policy violations (e.g. restricted data copied to an unsuitable repository). The inventory feeds privacy reviews and data-subject-rights processes.
  - **Where to place controls in a service graph:** risk flows downstream; reviewing one service leaves residual risk in consumers. Put shared controls (e.g. retention) at the hub service many others read from, rather than per project; that requires knowing the graph.
  - **Technical privacy reviews** as an engineering service: what personal data, from where, stored where, who has access, why needed, how long. Output: prioritised mitigations (pre-launch vs. later), plus input to legal's compliance assessment. Findings feed back into platform improvements and standards.
  - **Privacy champions** in each org: point of contact, training and awareness, later spotting issues, triggering reviews and validating fixes, because central experts lack low-level system knowledge.
  - **Deletion service:** triggers are user account deletion, inactivity, and retention expiry. Scale: ~70M monthly users, ~7M drivers. Requirements: *reliable* (detect failed deletes and retry), *adaptable* (legal rules change), *demonstrable* (audit trail). A central orchestrator calls each data-custodian service and tracks completion; it enforces a **cool-off period** (user changes mind, or account takeover where an attacker requests deletion). Services must be consciously onboarded, with legal deciding what/when, and onboarding must be frictionless.
- **Decisions & trade-offs**
  - Privacy reviews are slow (legal, infosec, product all weigh in; legacy systems carry privacy debt; few experts). Trade depth for speed: fix what you can in the project now, discover systemic issues, fix them in platforms, iterate.
  - Central platform services vs. per-team implementations: central wins on consistency and evidence, but needs onboarding effort and data-owner cooperation.
- **Rules of thumb**
  - Ask the six questions (what, source, storage, access, purpose, duration) for every new feature.
  - Every control must be demonstrable: log deletions, keep evidence.
  - Make the compliant path the easiest path: paved-road services for deletion, consent, export (DSAR).
- **Failure modes** — documentation drifts from implementation; controls applied to one service while downstream consumers keep copies; deletion attempts silently failing; malicious deletion via account takeover.
- **(note:** "700 countries" in the talk is a slip, likely 700+ cities. Uber itself was fined for its 2016 breach cover-up, a reminder that breach handling is part of the lifecycle.)
- **Relevance to Sam**
  - Build a tiny version early: a data inventory (even a YAML/dbt-meta catalogue with tier tags per column) for Tereka, Trameter and Riselist; NDPA 2023 and GAID 2025 expect records of processing and DPIAs for high-risk processing (financial data qualifies).
  - One **deletion orchestrator** with a cool-off (e.g. 14–30 days) and per-store handlers (Postgres, object storage, analytics warehouse, email/CRM vendor, payment provider token vault), with retries and an audit log. For Tereka the cool-off doubles as account-takeover protection.
  - Same pattern gives a DSAR/export service for GDPR Art. 15/20 (Trameter EU/UK travellers) and NDPA access/portability rights.
  - Use the six review questions as a PR template checklist for any feature touching personal data.

## Claudia Diaz (Oxford Internet Institute; paper with Seda Gürses & Carmela Troncoso, CPDP 2011) — Engineering Privacy by Design (https://www.youtube.com/watch?v=AEjWsxZkjD0)
**Core idea in one line: privacy by design only means something if it starts from a precisely specified function and uses state-of-the-art privacy technology to minimise disclosure, trust, centralisation and retention. It is not policy labels and checklists bolted onto mass collection.**
(Speaker inferred from the paper co-authors named in the talk: Gürses, Troncoso, Diaz.)

- **Mental models / first principles**
  - Privacy cannot be added later "like salt and pepper": privacy requirements reshape the whole architecture, so they must be in the first design.
  - Cavoukian's seven principles (proactive, default, embedded, positive-sum, end-to-end security, transparency, user-centric) are too vague and partly circular to guide an engineer.
  - Data-protection law only implies minimisation (purpose specification + "adequate, relevant, not excessive"), and purposes can be written broadly enough to justify anything. Consent is hollow where there is no real alternative (mobile networks, mandatory smart meters). Access rights cover only "personal data", so profiles that were aggregated or "anonymised" escape user control.
  - Policy-flavoured privacy by design often means "collect everything, add a privacy label". Transparency and control do not remove the security risk of a big central database: a single point of failure that attracts outside attackers and malicious insiders.
  - Two distinct risks: **public disclosure** (data leaks or is published) and **stealthy abuse by the authorised holder** (profiling that silently affects access to services). Designs must address both.
  - Digital is not paper. Copying, linking and statistical inference are almost free, so paper-era risk assumptions do not transfer. Computation also lets you deliver the same function with far less data, which few people outside security research understand.
  - **Data minimisation, broadly understood**, is the cornerstone. It covers minimising disclosure, minimising **trust** (a trusted party is one whose misbehaviour breaks your security), minimising **centralisation** (data stays on user devices), minimising **replication and retention**, and minimising the incentive and impact of breaches.
  - "Privacy is security": anonymity is confidentiality of identity rather than of content. Formalise what privacy means for the system (e.g., location traces never leave the car; a signature cannot be linked to an identity) and prove it with security analysis.
- **Two technology families**
  1. **Anonymity:** the provider sees the transaction, not the identity. Fragile: it must hold at every layer. Removing names is not anonymity; think anonymity sets. Network-level identifiers (IP) can defeat application-level anonymity, so pair with anonymous communication (e.g., Tor/mixnets).
  2. **Hiding transaction details:** the provider knows who you are but not what you did (private information retrieval, oblivious transfer, commitments, homomorphic computation, zero-knowledge proofs). The two families can be combined.
- **Case study 1 — e-petitions with anonymous credentials**
  - Naive design: sign with a national eID (Belgium). The PKI public key works as a global pseudonym, linking every petition signature to every other eID transaction. Petitions are often controversial, so signatures reveal political/religious views. Risks: social pressure (people won't sign), and state profiling.
  - Required functions only: signer is a real, eligible person; attribute checks (age >= 18, resident of town); **uniqueness** (one signature per person per petition); correctness (all counted). Knowing *who* signed is not required.
  - **Anonymous credentials** (issuer, prover, verifier): selective disclosure of attributes or even predicates over them (postcode within Oxford, age over 18), and unlinkability across verifiers even if issuer and verifier collude. Double-signing detection: a deterministic serial derived from the credential secret plus petition ID repeats if the same person signs twice, so duplicates are dropped **without** de-anonymising anyone. Abuse prevention often does not require re-identification.
  - Bootstrapping: the existing eID was used once as root of trust to obtain the anonymous credential, then never again.
- **Case study 2 — privacy-preserving electronic road tolling (PrETP)**
  - Naive industry design: on-board unit (OBU) streams GPS points over GSM to the provider, which map-matches, prices and bills. That builds a fine-grained location trace of every driver, revealing lifestyle, religion and associations.
  - Function is only: the driver pays the correct fee. The location database is a side effect that gets repurposed (law enforcement, other services). If you want a surveillance system, say so openly.
  - Design: the OBU holds the map and a provider-signed tariff policy (road class x time of day -> price per km). It prices locally and sends **commitments** per km segment (sealed, binding; it cannot change them later). Commitments are **homomorphic**, so the provider verifies that the sum of committed prices equals the declared monthly fee without opening them. The user can audit their own trace with key material if they dispute the bill.
  - Dual adversary model: for privacy the provider is the adversary; for integrity the user is (spoofed GPS, unplugged OBU, wrong prices). Tamper resistance alone is not enough. **Random spot checks** (cameras photograph a car at a time and place) challenge the OBU to open the commitment for that segment; a missing or underpriced segment is caught. Set check frequency and fines so cheating doesn't pay (like metro ticket inspection). The same pattern applies to smart meters billing without fine-grained consumption data.
- **Methodology (iterative)**
  1. Define the functionality precisely; open-ended "we may extend it later" functions make privacy guarantees impossible.
  2. Identify the minimal output, then minimise inputs and their disclosure, accounting for where data lives (device vs central), for how long, and who must be trusted.
  3. Survey state-of-the-art protocols or design one.
  4. Threat-model and do **multilateral** security analysis covering user privacy and provider integrity (fraud detection).
  5. Iterate. Legitimacy of the function and non-technical harms (discrimination) sit outside pure engineering but must be considered. "Privacy-by-design surveillance" is a contradiction and amounts to privacy-washing.
- **Decisions & trade-offs (from Q&A)**
  - Decentralisation costs: policy/tariff updates must be distributed to devices (roll out over about a month before activation), and costs shift onto operators while benefits go to users. Adoption therefore usually needs regulation; the Dutch smart-meter rejection by the regulator pushed vendors toward privacy-preserving meters.
  - Many user devices vs one central DB: do a risk analysis; endpoints have bugs, but a central DB of everyone has far higher attacker incentive.
  - Checklists get ticked without changing design; distrust checklist-only compliance.
  - Developers need ready-made libraries for these primitives; you cannot expect every engineer to know homomorphic crypto. Simpler wins like storing hashed biometric templates also count.
  - Marketing incentives drive over-collection (a tyre shop demanding phone and email for a cash sale). Privacy-preserving defaults do not prevent users from choosing to share.
- **(note:** the talk dates from about 2012. Tech has matured: anonymous credentials are now in IETF/W3C work (BBS signatures, SD-JWT, verifiable credentials) and the EU Digital Identity Wallet (eIDAS 2.0) mandates selective disclosure and unlinkability. Privacy Pass, Apple Private Relay, and ZK proofs are deployed at scale. The EU eCall/EETS frameworks and GDPR Art. 25 now make "data protection by default" a legal duty.)
- **Relevance to Sam**
  - *Tereka:* the strongest privacy-by-design move is **client-side computation**: keep budgets and transaction categorisation on the device (encrypted local DB), sync only end-to-end-encrypted blobs, and send the server just what its function needs (e.g., aggregate counts for product analytics). A breach then exposes ciphertext, not Nigerians' financial lives. Define each feature's function narrowly before choosing data.
  - *Tereka KYC:* if a feature needs "user is over 18" or "BVN verified", store the verification result plus provider reference, not the raw BVN/NIN or ID image (selective disclosure in spirit). Follow CBN/NIBSS rules where you must retain more.
  - *Trameter:* "where can I go?" passport-based discovery could run client-side (rules shipped to the browser), so nationality never reaches the server unless a booking happens. Bookings necessarily identify the traveller; minimise retention and replication instead.
  - *Riselist:* fraud checks (fake views, duplicate creators) can often use deterministic per-campaign pseudonyms rather than full identity, mirroring the double-signing tag.
  - Always model two adversaries: the company/insider (privacy) and the user (fraud). Payment and payout systems need both.

## Robert Baugh (Keepabl / Privacy Kitchen) — What are the 7 principles of GDPR? (https://www.youtube.com/watch?v=NcHSD3fWJiQ)
**Core idea in one line: GDPR Article 5's seven principles are the backbone of every compliance programme. Breaching them draws the top fine tier, and they are portable enough to anchor a multi-jurisdiction privacy framework.**

- **Mental models / first principles**
  - The principles carry the **highest fine tier**: up to 4% of global annual turnover or EUR 20M (UK: GBP 17.5M), whichever is higher. Principles, not just specific articles, are enforceable.
  - Most of GDPR existed in the 1995 Directive. The genuinely new principle is **accountability**, along with data protection by design and by default (Art. 25) and record-keeping duties.
  - All seven come from Council of Europe **Convention 108 (1981)**, the first binding international data-protection instrument. GDPR-style laws in California, India, Brazil, China and the Caribbean copy them to varying degrees, so a principles-based framework travels.
  - Security is only one principle of seven. An ISO 27001 certification does not equal GDPR compliance.
- **The seven principles, with engineering consequences**
  1. **Lawfulness, fairness, transparency:** pick a correct lawful basis per processing activity (consent, contract, legal obligation, legitimate interests, etc.); fines have been issued both for none and for the *wrong* one. Transparency = give data subjects all the Art. 13/14 information. Fairness (UK ICO) = nothing unduly detrimental, unexpected or misleading relative to reasonable expectations.
  2. **Purpose limitation:** collect only for specified, explicit, legitimate purposes; no incompatible reuse (collect for software service, then sell insurance = breach). List all purposes up front in the privacy notice, since adding a new purpose later is hard. Research/statistics get some exemptions.
  3. **Data minimisation:** adequate, relevant, limited to what's necessary for the purpose. Less data = less to secure, less breach impact, less to search in a DSAR.
  4. **Accuracy:** keep data accurate and current; erase or rectify inaccurate data without delay. Ties to rectification and erasure rights. Rarely the hard part.
  5. **Storage limitation:** keep data in identifiable form no longer than necessary. Some periods are fixed by law (tax, parental-leave records); most are a reasoned business decision. "Forever, in case we need it" is not acceptable. At end of retention, delete or anonymise. The presenter calls retention **the hardest part of most compliance programmes**.
  6. **Integrity and confidentiality (security):** appropriate technical and organisational measures against unauthorised/unlawful processing, accidental loss, destruction or damage.
  7. **Accountability:** the controller must comply *and be able to demonstrate* compliance to regulators, board, auditors, investors, customers and partners. Requires governance from the start, not at the end.
- **Rules of thumb**
  - Map every processing activity to: purpose, lawful basis, data categories, retention period, security measures, evidence. That is essentially the Art. 30 Record of Processing Activities (RoPA).
  - Write purposes generously but honestly at design time; unplanned new purposes are costly.
  - For multi-country products, build one principles-based framework, then tailor per jurisdiction.
- **Failure modes** — wrong lawful basis (e.g. relying on consent where it can't be freely given, or on legitimate interests where consent is required); indefinite retention; treating security certification as privacy compliance; inability to evidence what you did.
- **(note:** this is a vendor video with product plugs (skipped). UK GDPR has since diverged slightly via the Data (Use and Access) Act 2025, which loosens some rules (e.g. recognised legitimate interests, research reuse, some automated decision-making and cookie exemptions) but keeps the seven principles.)
- **Relevance to Sam**
  - Nigeria's NDPA 2023 s.24 lists essentially the same principles (lawfulness/fairness/transparency, purpose limitation, minimisation, storage limitation, accuracy, integrity/confidentiality, plus accountability via the controller's duty of care), and the GAID 2025 requires documented compliance (audits, DPIAs, records, and filing with the NDPC for "data controllers/processors of major importance"). One principles-based framework can serve NDPA (Tereka, Riselist) and GDPR/UK GDPR (Trameter's EU/UK travellers).
  - Concrete schema habit: every table gets an owner, purpose, lawful basis and retention TTL in its metadata, enforced by a scheduled purge job. This answers storage limitation and accountability together.
  - Tereka lawful bases: contract for core budgeting; consent for marketing and optional bank-linking; legal obligation for any KYC/AML retention. Trameter: contract for bookings, legal obligation for tax/payment records, consent for marketing cookies.

## Anna (CTO, HiringHub; freeCodeCamp) — GDPR: What it means and compliance (https://www.youtube.com/watch?v=zcCYuF9lQUM)
**Core idea in one line: a tiny startup with no compliance budget can reach a credible GDPR baseline by self-education, a borrowed policy pack, a gap analysis, a ruthless data-location hunt, deleting what isn't needed, tightening access, then encrypting and automating what remains.**

- **Mental models / first principles**
  - GDPR largely continues the UK Data Protection Act 1998; six of seven principles already existed. What's new is accountability and liability (fines plus reputational damage), which caused the panic of May 2018.
  - Personal data = anything that can reasonably identify a person, including B2B data like a work email held by a supplier. B2B products are not exempt.
  - **Controller vs processor** depends on who decides purpose. HiringHub (a recruitment marketplace linking agencies to employers) was *controller* for its own customer/supplier users and employees (email, phone, address, National Insurance number, bank details, held under employment or terms of business), and *processor* for candidate CVs that agencies uploaded. As processor it must ensure the controller has a lawful basis for that data.
  - Startups must prove viability before maturing security, so compliance must be cheap and prioritised by risk.
- **Mechanisms / the process they followed**
  1. **Educate cheaply:** consultants quoted ~GBP 1,200/day; instead free events, blogs, borrowed resources.
  2. **Benchmark with a policy pack** (secure coding, patch management, encryption, passwords, data retention, asset management) as the target state, then **gap analysis** and risk-based prioritisation with the business.
  3. **Find all data:** spreadsheets, laptops, live/test/staging servers, *local DB copies on developer machines*, CDN and S3, backups, printouts, and **logs and analytics** (PII leaking into logs is common).
  4. **Engage third parties:** hosting, email service, outsourced devops. Asking how vendors were preparing taught the team too. Vendors are part of your data map.
  5. **Delete or anonymise** whatever had no purpose. Lacking a retention policy had produced a pile of old customer data. Deleting it also cut storage cost and management effort.
  6. **Access control:** stronger password policy; end shared and written-down passwords; screen locking; a **joiner/leaver process**, since ad-hoc access meant ex-staff could keep production passwords for weeks.
  7. **Secure what's left:** application-level encryption of data, full-disk encryption on laptops.
  8. **Continuous assurance:** vulnerability scanning, regular pen tests, Brakeman (Rails static analysis) in the release pipeline, documentation for newcomers, and privacy by design for new features (do we need it, where stored, who accesses).
  9. **Next:** automate the manual processes; compliance is ongoing, not a 25 May 2018 finish line.
- **Decisions & trade-offs**
  - Consultant vs DIY: DIY with templates works for small teams but carries interpretation risk; reserve paid advice for genuinely ambiguous legal points.
  - Process-driven "best endeavours" now vs tools later: small companies can't afford all-in-one platforms initially, so automate progressively.
- **Rules of thumb / checklist**
  - Data map must include non-production: test/staging, dev laptops, backups, logs, analytics, CDNs, paper.
  - Never copy production PII into dev/test; use synthetic or masked data.
  - Offboarding = revoke all credentials same day; no shared passwords (use a password manager with per-person accounts and SSO).
  - Every vendor holding your data is a processor needing a data processing agreement (DPA).
- **Failure modes** — data sprawl into spreadsheets and local DB dumps; stale access for leavers; no retention policy causing hoarding; PII in logs.
- **(note:** talk is from May 2018; today small teams can use open-source or low-cost tooling for data discovery (e.g., PII scanners), secrets scanning and SAST in CI; consent and DPA templates are widely available. The UK Data Protection Act 2018 replaced the 1998 Act alongside UK GDPR.)
- **Relevance to Sam**
  - This is the realistic starting playbook for Tereka, Riselist and Trameter's newer services: write a one-page data map per product, including Colab notebooks, laptop CSV exports of user data, Supabase/Postgres backups, logging (Sentry, Vercel logs), analytics (PostHog/GA) and email tools.
  - Riselist is controller for brand/creator account data but may be processor for data brands supply about campaigns; decide and document roles in contracts. Under NDPA the controller/processor split and processor contracts are also required.
  - Add a PII-in-logs check and a SAST step (Semgrep/Bandit for Python) to CI. Enforce no production PII on the laptop: the 16GB-laptop data workflows should use pseudonymised extracts.

## Secureframe — SOC 2 Compliance: Everything You Need to Know (https://www.youtube.com/watch?v=mpxaZIUSOmc)
**Core idea in one line: SOC 2 is an auditor's attestation that your documented security controls exist (Type 1) and actually operated consistently over time (Type 2). For a B2B startup it is mainly a sales enabler, and it succeeds or fails on whether human-run processes keep running.**

- **Mental models / first principles**
  - SOC 2 (AICPA) reviews controls protecting customer data against five **Trust Services Criteria**: security (mandatory, and largest), availability, confidentiality, processing integrity, privacy. Most firms pick the "big three": security, availability, confidentiality.
  - It is a **flexible, self-defined framework**. You pick controls ("points of focus") that fit your company, write them as policies and procedures, and the auditor tests that **you did what you said you would**. Promise only what you will reliably do.
  - It is **horizontal**: HR, finance, engineering, product, management and board all have controls.
  - SOC 2 is not a full security programme; it is the minimum proof customers ask for. US enterprise buyers rarely sign without it.
- **Mechanisms**
  - Readiness: choose criteria -> design controls -> write policies/procedures (the baseline every new hire follows) -> operate them and keep evidence -> audit.
  - **Type 1:** point-in-time snapshot, "controls in place as of date X".
  - **Type 2:** operating effectiveness over a period, typically 12 months (minimum ~3). Fieldwork itself takes ~2–6 weeks, mostly driven by responsiveness. Auditors **sample**: e.g., list all PRs for 12 months, test 10–20 for template use, independent approval and passing tests. Shorter first windows are possible, but repeated short audits cost more, so most move to 12-month cycles.
  - Key early controls:
    - **Least privilege** to customer data; periodic (e.g., annual) access reviews of AWS etc., with evidence.
    - **MFA/SSO** (Okta, Duo, Google Workspace) on sensitive systems.
    - **Encryption at rest and in transit** where data is sensitive.
    - **Change management:** PR/MR templates, branch protection with at least one independent approver (author is not approver), required CI with integration tests and SAST before merge; protects both security and availability.
  - **Human-in-the-loop controls** are the usual Type 2 failure: onboarding (background checks), offboarding, board meetings, performance reviews, role/responsibility acknowledgements. If the one HR person is off sick and a check is skipped, operating effectiveness fails. Automate reminders and evidence capture (vendor pitch, but the point is valid).
- **Decisions & trade-offs**
  - Type 1 first gives a quick report for sales; Type 2 is what mature buyers want.
  - More criteria = broader scope and more cost; add processing integrity/privacy only when customers require them.
  - Writing ambitious policies you don't follow creates audit exceptions; write what you actually do.
- **Rules of thumb**
  - Start early: security culture set at founding persists. Think about compliance right after incorporation, because sales will ask.
  - Encode controls in tooling (branch protection, CI gates, SSO enforcement, automated offboarding) so evidence is generated automatically rather than via people.
- **(note:** vendor video; plugs skipped. SOC 2 is a US attestation, not a certification. ISO/IEC 27001:2022 is the more internationally recognised certification and is often preferred by EU, UK and African enterprise buyers; ISO 27701 extends it to privacy. Neither equals GDPR/NDPA compliance. Compliance-automation platforms (Vanta, Drata, Secureframe) are now standard for startups.)
- **Relevance to Sam**
  - *Trameter:* selling B2B (API, Drive Button to travel publishers, supplier partnerships) to larger or US/EU partners will raise security questionnaires; build SOC 2-shaped controls from day one (SSO+MFA, branch protection, CI with SAST, access reviews, encrypted stores, audit logs) even before an audit. Payment partners will separately want PCI DSS attestation (typically SAQ A if card data never touches Trameter).
  - *Tereka:* consumer-facing, so SOC 2 matters less than NDPA compliance audits and (if it touches money movement) CBN expectations; partner banks/fintechs will still send questionnaires, so the same controls pay off.
  - *Riselist:* brand clients may ask for basic security posture; a lightweight trust page listing these controls helps.
  - The "auditor samples 10–20 PRs" mechanic means: always use PR templates and protected branches in Biodun-ml repos now; it costs nothing and creates evidence.

## Manoj Sharma (SISA) — PCI DSS Scoping and Segmentation on Cloud: How to Reduce Your PCI Compliance Scope (https://www.youtube.com/watch?v=muOutXS9YkA)
**Core idea in one line: PCI DSS cost and risk are set by scope, so map every cardholder-data flow, classify systems into CDE/connected/out-of-scope, and use cloud account, network and API-level segmentation (plus a PCI-attested provider configured correctly under shared responsibility) to shrink what must be audited.**

- **Mental models / first principles**
  - PCI DSS (PCI SSC; v1.0 in 2004, now v4.0/4.0.1) is a baseline of technical and operational controls for **any entity that stores, processes or transmits cardholder data**. Every party in a transaction must meet the same baseline so there is no weak link.
  - Protected **account data** = **cardholder data** (PAN, name, expiry, service code) + **sensitive authentication data** (full track/magstripe data, CVV2/CVC2, PIN/PIN block). SAD must never be stored after authorisation.
  - **Scoping is make-or-break.** Without it, the whole estate is in scope: more controls, more people, more cost, and still likely failure.
  - Cloud is neither automatically easier nor harder. Challenges: less visibility and control over physical disks, unknown provider physical controls, outages, weak due diligence on providers, **misunderstood shared responsibility** (the most common issue), and data residency/localisation laws. Understood well, cloud makes compliance smoother and partly automatable.
- **Mechanisms**
  - **Req. 12.5.2 (v4.0):** formally confirm scope at least every **12 months** for merchants and every **6 months** for service providers (12.5.2.1), *and* after any significant change. Document all locations of account data, all data flows, all in-scope systems, segmentation controls, and all third-party connections (including inbound API integrations), with a third-party inventory. Automate change detection to know when re-scoping is triggered.
  - **Categories:**
    - *Cat 1 (CDE):* systems that store, process or transmit CHD.
    - *Cat 2 (connected-to / security-impacting):* systems that connect to the CDE or can affect its security (identity providers, logging, patch servers, jump hosts, an API-connected system an attacker could pivot from). Both Cat 1 and 2 are in scope.
    - *Cat 3 (out of scope):* doesn't touch CHD, isn't connected to the CDE, and can't impact its security; it must satisfy all three conditions.
  - **Provider due diligence:** a "PCI compliant" badge on a trust page is not enough. Get the provider's **Attestation of Compliance (AOC)** and check that every service you use is listed. Then configure correctly: an S3 bucket is on the compliant list but you must enable encryption; AWS KMS is compliant but rotation, key policies and who can use keys are yours.
  - **Shared responsibility:** provider owns regions/AZs, edge, physical, hypervisor; customer owns guest OS patching (in IaaS), configuration at the top of the stack, client/server-side encryption, data and IAM. Some controls are shared (patching, config, awareness training). Map each PCI requirement to an owner, often via the provider's responsibility matrix.
  - **Scoping decision tree:**
    1. Identify **ingestion points** (POS, e-commerce, apps, call centres).
    2. Trace **CHD flow across the lifecycle**: collection -> storage -> use/processing -> retention -> destruction.
    3. Identify cloud resources in the flow. For abstracted/serverless (Lambda, Cloud Functions) you control only data flow; for IaaS identify instances in the CDE.
    4. Identify connected and security-impacting systems.
    5. Define segmentation controls.
  - **Segmentation at three levels:**
    - *Account/organisation level:* a **dedicated cloud account (or subscription/project) for the CDE**, separate from security tooling, shared services, logging and out-of-scope workloads. Accounts are isolated by design, so less extra segmentation is needed.
    - *Network level (L3/L4):* dedicated VPC/VNet; security groups and NACLs; virtual firewalls, IDS/IPS appliances; host firewalls (iptables/Windows Firewall) for defence in depth; keep network diagrams current; test segmentation regularly. **VPC peering is non-transitive**: if account 3 peers with account 2 and account 2 peers with the CDE account 1, account 3 does not reach account 1, which helps keep systems out of scope.
    - *Application level (L7):* APIs are where cloud data mingles. Put an **API gateway** in front so only the Lambda + RDS path that handles CHD is in scope while other callers of the gateway remain out.
  - **Hybrid** (CDE in cloud with on-prem touchpoints, or vice versa, or both): same rules. Anything directly connected to the CDE is in scope. Systems connected only to Cat 2 systems can be out of scope (non-transitive connectivity), subject to the assessor.
  - **Cloud-native helpers:** AWS Security Hub (PCI DSS standard checks), Azure Blueprints/Policy PCI initiative, AWS Config for config drift, Amazon Macie/Rekognition/Comprehend to discover PANs in text and images, then consolidate stray CHD into one place.
- **Decisions & trade-offs**
  - Separate CDE account costs some duplication (logging, networking) but cuts segmentation effort and audit scope dramatically.
  - Serverless reduces your OS-level responsibilities, but you must still control data flows, IAM and logging.
- **Rules of thumb**
  - Know where every PAN goes; discover stray card data in logs, tickets, screenshots and spreadsheets.
  - Re-scope on every significant change; wire change management to a scope check.
  - Never store SAD; tokenise PAN as early as possible.
- **Timeline:** v3.2.1 retired 31 Mar 2024; v4.0's 51 future-dated requirements (of 64 new) became mandatory 31 Mar 2025.
- **(note:** v4.0.1 (June 2024) is the current revision as of late 2026. The talk misses the biggest scope reducer for startups: **never touch card data at all** by using a PCI Level 1 processor's hosted fields, iframes or redirect checkout (Stripe Elements/Checkout, Paystack, Flutterwave, Adyen). That typically drops a merchant to **SAQ A**. Since v4.0, SAQ A also requires managing and monitoring payment-page scripts (6.4.3, 11.6.1), though the 2025 SAQ A update relaxed this where the merchant confirms its site is not susceptible to script attacks. The last third of the webinar is a training sales pitch, skipped.)
- **Relevance to Sam**
  - *Trameter:* design the checkout so card data never touches Trameter servers: hosted payment page or iframe fields from a PCI Level 1 PSP, with tokens stored instead of PANs. Supplier APIs (RateHawk, Viator) that accept card details for virtual-card or guest payments are the danger: if Trameter relays PANs to a supplier, it becomes Cat 1. Prefer supplier-side payment links, merchant-of-record suppliers, or a vault (e.g., a PCI token vault with a forwarding proxy) so the relay stays out of Trameter's scope. Keep any CDE in its own cloud account if one ever exists.
  - *Tereka:* if it ever links cards or initiates payments, use Paystack/Flutterwave/Mono-style tokenisation; never store PAN/CVV; keep payment features in a separate service and account. CBN payment licensing applies only if Tereka itself moves money; partnering with a licensed PSP avoids that initially.
  - *Riselist:* payouts to creators via a payout API (bank transfer) avoid card scope entirely; protect bank account numbers as sensitive financial data under NDPA.
  - Run a PAN-detection scan (regex + Luhn) over logs and data-lake exports in CI and on storage, cheap insurance against accidental scope creep.

