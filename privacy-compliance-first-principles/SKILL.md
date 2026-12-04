---
name: privacy-compliance-first-principles
description: Privacy and compliance engineering from 14 talks (Albertsson, Uber, Diaz, Privacy Kitchen, Secureframe, SISA, NDPA/GAID experts, CBN licensing). Use when a feature touches personal, payment, KYC or children's data: consent, deletion, DPIA, breach, NDPA, GDPR, PCI DSS, SOC 2, CBN.
---

# Privacy and compliance from first principles

Treat privacy as engineering, not paperwork: the strongest controls are design decisions
(collect less, compute on the device, keep card data off your servers, make deletion a key
delete). Use this whenever a product collects, stores, moves or analyses data about people, even
if nobody says "privacy": a signup form, cookie banner, analytics event, data-lake job, payment or
payout, KYC step, vendor integration, LLM prompt, support tool, or "can we use this data for X?".

**Not legal advice.** Confirm registrations, filings, fees, tiers, retention periods and licence
choices with a Nigerian data protection lawyer or a licensed DPCO (and an EU/UK privacy adviser
for GDPR) before acting. Several numbers below are a speaker's reading and change often.

**How to use it**
1. Run the privacy/compliance check (section 1) for every new feature that touches personal data.
2. Run the relevant checklists (section 4) against the design, schema, pipeline or code.
3. For depth, use `references/` (`INDEX.md` gives line numbers; or `grep -n -i "keyword"
   references/*.md`). Each talk ends with a "Relevance to Sam" note (Trameter: travel discovery
   and booking plus the Drive Button widget on travel blogs; Tereka: mobile-first money planner
   for Nigerians; Riselist: TikTok creator-marketing agency). "(note: …)" lines and Sam notes are
   helper additions, not the speaker's words. If `references/` is missing, clone the private repo
   `Biodun-ml/engineering-skills` (folder `privacy-compliance-first-principles/references/`).
4. Explain the *why*; credit the teacher for a specific pattern. Rules and fees change often
   (GAID, PCI DSS v4.0.1, CBN capital): check NDPC, CBN, ICO or PCI SSC before quoting a figure.

---

## 1. Privacy/compliance check for a new feature

1. **Specify the function precisely.** Write the exact output the feature must produce ("the
   user sees which countries they can visit visa-free"), not an open-ended purpose. "We might use
   it later" makes privacy guarantees impossible. *(Claudia Diaz — Engineering Privacy by Design)*
2. **Minimise against that function.** Minimise the inputs, who must be trusted, where data sits
   (device vs server), copies and retention. Ask whether the same function can be computed on
   the client or on sealed data. *(Diaz)*
3. **Answer the six review questions:** what personal data, from where, stored where, who has
   access, why it is needed, how long it is kept. Put them in the PR template. *(Uber — Privacy
   at Speed)*
4. **Classify every new field** into a tier (public / confidential / personal / highly
   restricted) and put the tier in the table, column, path or URL name. Free text is sensitive
   by default; combinations can raise the tier. *(Albertsson; Uber)*
5. **Pick a lawful basis per purpose** and record it: contract, legal obligation, consent,
   legitimate interest (with a written LIA), vital interest, public interest. Using the wrong
   basis is fined as surely as having none. *(Robert Baugh — Privacy Kitchen; Bola — GAID)*
6. **Check the consent triggers.** Direct marketing (SMS and email), children's data, sensitive
   data and further processing for a new purpose need explicit consent. *(Bola; Yava)*
7. **Reasonable-expectation test:** would this user expect this use? If not, it fails legitimate
   interest and needs consent or a redesign. *(HumAngle; Bola)*
8. **Decide the DPIA question.** New technology, sensitive or financial data, children, or a
   change of platform (desktop to mobile) means a DPIA (GAID Schedule 4) *before* building. If
   high risk remains after mitigation, consult the NDPC first and do not go live without its
   go-ahead. *(Bola; Pavestones — clinic-to-mobile example)*
9. **Plan erasure and retention now**: a TTL per dataset, the erasure pattern (section 3),
   statutory holds, and how backups and vendors are purged. *(Albertsson; Baugh)*
10. **List every processor** the data reaches (cloud, email, SMS, analytics, KYC, PSP, supplier
    APIs) and confirm each has a GAID/GDPR-compliant data processing agreement, not an NDA, and
    a cross-border transfer mechanism. *(Bola; Anna — HiringHub)*
11. **Check money and card scope**: does the feature touch card numbers (PCI DSS), hold or move
    customer funds (CBN licensing, KYC/AML), or pay people out (payee KYC)? *(SISA; Isaac Lanre;
    Professor Puppet)*
12. **Make it demonstrable:** consent ledger, access logs, deletion audit trail, DPIA and LIA
    filed with the PR. Accountability means you can prove it. *(Baugh; Uber)*

---

## 2. Principles that recur across the teachers

### Design
- **Privacy cannot be added later "like salt and pepper".** It reshapes the architecture, so it
  belongs in the first design. Policy labels on mass collection are privacy-washing. *(Diaz)*
- **Minimisation is the cheapest security control.** Data you never collected or already
  deleted cannot leak, needs no DSAR search and costs no storage. Deleting unneeded data is
  usually the first compliance win. *(Baugh; Anna; Diaz)*
- **Two harms, not one:** public disclosure (leak) and quiet abuse by the authorised holder
  (profiling that changes someone's access to services). Policy and transparency address
  neither; architecture does. *(Diaz)*
- **Minimise trust and centralisation, not just fields.** A central database of everyone is a
  single point of failure that attracts attackers and insiders. Prefer client-side computation,
  commitments, homomorphic sums or anonymous credentials when they deliver the same function.
  *(Diaz — road tolling: the device prices trips locally and sends sealed, summable commitments)*
- **Model two adversaries:** the operator or insider (privacy) and the user (fraud). Abuse
  prevention rarely needs identity: deterministic per-context tags catch duplicates without
  re-identifying anyone, and random spot checks plus penalties make cheating uneconomic.
  *(Diaz — e-petitions and tolling)*
- **Never use personal data as keys.** No NIN, BVN, email or phone numbers as join keys or in
  shareable URLs; use opaque internal IDs. Unsalted hashes of identifiers are personal data, not
  anonymous; use a keyed HMAC with a secret. *(Albertsson, with note)*
- **"Anonymised" is usually pseudonymous.** Linkage (Netflix Prize via IMDb), triangulated
  aggregates (average income by area revealed individuals) and model inversion re-identify
  people. Never publish "anonymised" datasets; treat models trained on personal data as carrying
  personal data. Network identifiers (IP) can defeat app-level anonymity. *(Albertsson; Diaz)*
- **Pave the road.** Shared deletion, consent and export services make the compliant path the
  easiest path, and scale better than per-team checklists. *(Uber; Albertsson)*

### Lawfulness, consent and transparency
- **Terms and conditions are not consent.** Consent is freely given, specific per purpose,
  informed and an affirmative act (an unticked box the user ticks). Silence, pre-ticked boxes and
  "continuing means you agree" fail. The controller must prove consent, so keep a ledger, and
  re-collect it for marketing lists that lack it. *(Bola; Pavestones)*
- **Consent withdrawal applies to future processing of old data.** Pipelines join the *latest*
  consent and forget lists, not the same-date snapshot; past processing need not be undone.
  *(Albertsson)*
- **Legitimate interest needs a written three-part test** (GAID Schedule 8): purpose (a real
  interest), necessity (a less intrusive way?), balancing (ties go to the data subject). Fraud
  prevention usually passes; marketing usually fails. *(Bola; HumAngle)*
- **The privacy notice covers every data-subject category** (customers, staff, vendors,
  applicants): data, purpose, lawful basis, recipients including group companies, retention,
  security, how to complain. Adapt it for vulnerable readers (Schedule 6). *(Bola; Pavestones)*
- **Group sharing is not free.** Related companies still need disclosure and a lawful basis per
  recipient and purpose. *(Pavestones)*

### Security, access and operations
- **The NDPC's top findings are your first controls:** insiders viewing records without need,
  cookies set without consent, missing DPIAs. Build least privilege, access logs with review, and
  a reject-all cookie banner (no non-essential cookies before consent) from day one. *(HumAngle)*
- **The organisation is liable for its staff.** Offboarding revokes every credential the same
  day; no shared passwords; prevent bulk exports. *(Pavestones; Anna — ex-staff kept production
  passwords for weeks)*
- **Automate human-in-the-loop controls.** Joiner/leaver, access reviews and PR approvals fail
  when one person is absent; encode them in SSO, branch protection, CI gates and scheduled jobs
  so evidence produces itself. *(Secureframe; Anna)*
- **Controls must be appropriate, effective, state of the art and demonstrable.** "We encrypt
  everything" is not compliance. Cost is never an excuse to skip a control, but you may pick the
  cheaper equally effective one. *(Uber)*
- **The controller stays accountable after handing data on.** A DPA must give you monitoring,
  sub-processor notice and the right to stop processing and force deletion. *(Bola)*
- **Shared responsibility is where compliance breaks.** A provider's attestation covers only its
  layer; encryption settings, key rotation, IAM, patching and app config are yours. Get the AOC,
  not a badge. *(SISA)*

---

## 3. Mechanisms and numbers

### Deletion and retention in pipelines and data lakes *(Albertsson; Uber)*
Immutable data lakes copy PII into hundreds of derived datasets, so the right to be forgotten
gets more expensive the longer you postpone it ("privacy debt"). Choose a pattern on day one:
- **Ejected record:** split PII at ingestion into one table keyed by an internal ID; events carry
  only the ID. Forget = delete the row. Simple and SQL-friendly, but the PII table is a juicy
  target, and the result is pseudonymisation.
- **Crypto-shredding (lost key):** encrypt PII per user, keep keys in a key table, copy
  ciphertext freely; forget = delete the key, including in backups. Breach of keys or data alone
  yields nothing. Cost: every job that needs PII must decrypt. Use separate keys per data
  category to forget one kind of data; escrow keys to honour long legal holds.
- **Functional delete:** produce a new dataset version daily with forgotten users filtered out,
  using the latest forget list; keep old versions only weeks for rollback.
- **Reprocess everything** via an orchestrator (Airflow, Luigi); suits centralised teams only.
- **Tombstones:** publish the forget list as a feed that caches, indexes and vendors consume.
- **Deletion is a service:** a central orchestrator calls each data custodian, retries failures,
  keeps an audit trail and enforces a cool-off window (user changes mind; attacker who took over
  the account requests deletion). Triggers: account deletion, inactivity, retention expiry.
- **Retention:** every dataset gets a reasoned TTL; "forever, just in case" is unacceptable;
  delete or anonymise at expiry. Baugh calls retention the hardest part of most compliance
  programmes. Statutory periods (tax, CBN, NCC, AML, payments) override erasure requests
  *(Pavestones cited ~7 years telcos, ~10 years banks; reviewer: Nigeria's AML record-keeping
  floor is at least 5 years after the relationship ends under the MLPPA 2022; verify per sector)*.
- **Physical deletion is harder than logical:** Cassandra tombstones compact late, offline nodes
  miss them, and VM/block layers keep remnants. Use few storage technologies. *(Albertsson)*
- **Rectification:** humans are poor pipeline stages; feed a curation service's overrides back
  as a dataset that takes precedence. *(Albertsson)*
- GDPR gives one month to answer rights requests, extendable by two for complex ones *(note)*.

### Inventory and classification *(Uber; Anna; Albertsson)*
- Maturity path: database-level tags → column-level tags → lineage of one person's data →
  detection of violations (restricted data copied to the wrong store).
- Risk flows downstream: put shared controls (retention, masking) at the hub service many others
  read from, not per project; embed a privacy champion per team. *(Uber)*
- The map must include non-production: staging, developer laptops and local DB dumps, notebooks,
  backups, logs and error trackers, analytics, CDNs and object storage, email/CRM vendors, paper.
  PII in logs is common.
- Every table carries owner, purpose, lawful basis and retention TTL in metadata, enforced by a
  scheduled purge job. That is essentially the record of processing activities (RoPA). *(Baugh,
  Sam note)*

### Nigeria: NDPA 2023 and GAID 2025 *(Bola; HumAngle; Yava; Ibe Chido; Pavestones)*
- **Scope is extraterritorial:** anyone in Nigeria processing anyone's data, and foreign firms
  processing or targeting people in Nigeria. The GAID says NDPA takes priority on conflicts. The
  NDPR 2019 is retired. Exemption from registration is never exemption from the principles.
- **GAID:** issued March 2025, enforceable from September 2025; 52 articles, 10 schedules. Use
  Schedule 4 (DPIA), 5 (cross-border), 8 (LIA) and 9 (SNAG grievance) as ready-made design-review
  artefacts.
- **DCPMI tiers (speaker's reading; confirm):** UHL = banks, fintechs, telcos, or more than 5,000
  data subjects in 6 months; EHL = more than 1,000; OHL = more than 200. Sector also decides:
  a fintech can be UHL below the count. Register on the NDPC portal; check your processors and
  DPCO on its public registers. *(Bola; Ibe Chido)*
- **Calendar:** CAR due **31 March** yearly; UHL and EHL file through an NDPC-licensed DPCO; late
  filing adds a 50% penalty on the fee. The speakers' "15 months" is the window for the *first
  compliance audit* after starting business; *registration* is read by practitioners as within
  6 months (reviewer check of law-firm GAID summaries; confirm on the portal). CAR fees run about
  NGN 100k–1m by data volume (speaker cited UHL NGN 1m / 750k / 500k; verify Schedule 10).
  Whether OHL files a CAR at all is read differently; confirm.
- **DPO:** formally appointed by letter, certified, ~40 CPD credits a year, reports to top
  management twice a year, contact published, no conflict with security or storage ownership.
  Outsourcing is allowed.
- **Breach:** notify the NDPC within **72 hours**; tell data subjects immediately when risk is
  high. If the NDPC flags a third party misusing your platform, stop that processing at once or
  you are treated as the breacher. *(Bola; HumAngle)*
- **Fines (NDPA s.48):** higher of **NGN 10m or 2%** of annual gross revenue for DCPMIs; higher of
  **NGN 2m or 2%** for others. The test is DCPMI designation, not company size. *(notes correct
  HumAngle and Ibe Chido)* Enforcement is real: the NDPC fined Fidelity Bank NGN 555.8m (2024)
  for processing without informed consent and using non-compliant processors *(Pavestones note,
  reviewer-verified)*.
- **Grievances:** publish a channel that accepts SNAG (Schedule 9) complaints, with an SLA and
  tracking; the NDPC aims to answer complaints in about 7 days. *(Yava; Bola)*
- **Children:** under **18** under the NDPA (not 13): guardian consent plus age verification, and
  notices both child and guardian can understand. *(HumAngle, with note)*
- **Cross-border transfers** need a Schedule 5 mechanism (adequacy or other) plus a lawful basis.
  Government and bank buyers may demand Nigerian hosting. *(Bola; Pavestones)*

### GDPR and UK GDPR *(Baugh; Anna; Albertsson)*
- Seven Article 5 principles: lawfulness/fairness/transparency, purpose limitation,
  minimisation, accuracy, storage limitation, integrity/confidentiality, accountability. They
  descend from Convention 108 (1981) and recur in NDPA s.24, LGPD, CCPA and DPDP, so build one
  principles-based control set and tailor per jurisdiction.
- Breaching the principles draws the top tier: up to 4% of global turnover or EUR 20M (UK GBP
  17.5M), whichever is higher.
- Controller vs processor depends on who decides purpose; work emails are personal data too.
- UK GDPR diverged slightly (Data (Use and Access) Act 2025) but keeps the principles; check Art 27
  representative and ICO fee duties for EU/UK users *(notes)*.

### PCI DSS *(SISA — Manoj Sharma, with note)*
- Account data = PAN, name, expiry, service code + sensitive authentication data (CVV2, PIN,
  track data). Never store SAD after authorisation; tokenise PAN as early as possible.
- **Best move: never touch card data.** Hosted fields, iframes or redirect checkout from a PCI
  Level 1 processor (Stripe, Paystack, Flutterwave, Adyen) typically drop you to **SAQ A**. Since
  v4.0, SAQ A also expects payment-page script management (6.4.3, 11.6.1), relaxed by the 2025
  SAQ A update if you confirm the site is not susceptible. *(note)*
- If you must handle CHD: classify Cat 1 (CDE), Cat 2 (connected or security-impacting: IdP,
  logging, jump hosts) and Cat 3 (out of scope only if it meets all three conditions). Trace
  ingestion → storage → use → retention → destruction.
- Segment at three levels: a dedicated cloud account for the CDE; dedicated VPC with security
  groups (VPC peering is non-transitive, which keeps systems out of scope); an API gateway so
  only the CHD path is in scope.
- Re-confirm scope every **12 months** (merchants), **6** (service providers) and on every
  significant change (Req. 12.5.2, v4.0.1).
- Run a PAN scan (regex + Luhn) over logs and lake exports in CI. *(Sam note)*

### SOC 2 and ISO 27001 *(Secureframe, with note)*
- SOC 2 is a US attestation and mainly a B2B sales enabler. The auditor tests that you did what
  you wrote, so promise only what you reliably do. Type 1 = point in time; Type 2 = operating
  over typically 12 months (minimum ~3), with sampling such as 10–20 PRs checked for template,
  independent approval and passing tests.
- Early controls: least privilege with access reviews, MFA/SSO, encryption at rest and in
  transit, branch protection (author is not approver), CI with tests and SAST.
- ISO 27001:2022 is often preferred by EU, UK and African buyers; ISO 27701 adds privacy.
  Neither equals GDPR/NDPA compliance. *(note)*

### KYC/AML and CBN licensing *(Professor Puppet; Isaac Lanre, with notes)*
- AML/KYC applies the moment you touch other people's money (holding, moving, paying out,
  wallets, crypto); "we're a tech company" is no defence. KYC = verify the customer, beneficial
  owners and source of funds, and screen; AML = ongoing monitoring and reporting.
- **Holding customer funds is the licensing threshold.** Draw the money-flow diagram: if your
  ledger is the source of truth for customer funds, you are in MMO or bank territory.
- Licence menu cited (CBN 2020 framework; capital under review 2025–26, verify): PSSP (gateways,
  no holding funds) ~NGN 100m capital; PTSP (POS) same; Switching ~NGN 2bn; Mobile Money
  Operator (wallets, holding funds) ~NGN 2bn; Payment Service Bank ~NGN 5bn, no lending;
  super-agent ~NGN 50m+; sandbox, no capital deposit, ~45–60 business days. Escrow may be the same
  capital, and PSSP/PTSP are now often grouped as Payment Solution Services (~NGN 250m) *(notes)*.
- Approval takes 12–18 months, plus NGN 2–10m for advisers and NGN 5–50m for systems.
- Default: partner with a licensed firm (Banking-as-a-Service) and ship in weeks; use the
  sandbox when the product fits no category. Never commingle user funds in your own accounts.
- Consumer lending also needs FCCPC digital-lending registration, which bans contact harassment
  *(note)*.

---

## 4. Checklists

**Data hygiene and consent**
- [ ] No PII as keys, in URLs, logs, error trackers or analytics events.
- [ ] No production PII in dev, notebooks or laptops; synthetic or masked data instead.
- [ ] Unticked boxes per purpose, equal accept/decline; ledger (purpose, time, UI version, channel).
- [ ] Reject-all on the cookie banner's first layer; no non-essential cookies before consent.
- [ ] Separate toggles for SMS, email, WhatsApp; SMS STOP and in-app opt-out.

**Access, operations and breach readiness**
- [ ] Least privilege; masked fields in support views; just-in-time access; access logs reviewed.
- [ ] SSO + MFA; same-day offboarding; per-person password-manager accounts.
- [ ] Branch protection, PR template, CI with SAST and a PII/PAN scan; backups test-restored.
- [ ] Breach runbook with owner: NDPC (and EU/UK regulator, GDPR Art 33) within 72 hours; user notice.
- [ ] Support staff never post user data publicly; reply by DM only.

**Nigerian compliance calendar (per legal entity)**
- [ ] DCPMI tier assessed; NDPC registration; CAR by 31 March via a licensed DPCO.
- [ ] DPO appointed by letter, contact published; twice-yearly DPO report; yearly staff
      training; processor reviews; processors checked on the NDPC register.

---

## 5. Failure modes to hunt for in reviews

- Collecting "just in case"; indefinite retention; old customer data nobody owns.
- PII copied into every derived table; no forget list; "deleted" data alive in backups, caches,
  search indexes or vendor tools.
- Support staff browsing financial records, or posting a customer's details while answering a
  public complaint on X *(Bola's fintech example)*.
- Loan-app style contact scraping or promotions used to harvest contacts *(Pavestones)*.
- Pooling user lists across sister companies.
- Relaying card numbers to a supplier API, pulling the whole stack into PCI scope.
- A DPO with conflicting roles or no mandate; a breach hidden to protect reputation.
- Policies written to sound good but not followed (an audit exception waiting to happen).

---

## 6. Where teachers disagree, and how to resolve it

- **Centralise vs not.** Albertsson keeps full data in a controlled lake and filters at egress;
  Diaz avoids central collection. Use Diaz for the most sensitive data (money, KYC, location
  traces) and Albertsson's egress filtering plus crypto-shredding for data you must hold.
- **Ejected record vs crypto-shredding.** Ejected record is simpler; lost key resists breaches and
  reaches backups. Crypto-shred financial and sensitive tiers; eject ordinary personal data.
- **Checklists.** Diaz distrusts checklist-only compliance (ticked without design change); Uber,
  Bola and Secureframe rely on reviews, gap analyses and control lists. Use checklists as
  triggers for design reviews, never as the review.
- **Explicit vs implied consent.** The GAID accepts implied consent in some contexts (Yava);
  Bola and Pavestones demand an affirmative act. Use explicit, recorded consent for what matters.
- **DIY vs advisers.** Anna's startup did it with templates and free resources (consultants were
  quoted ~GBP 1,200/day); Ibe Chido notes UHL/EHL filings must go through a licensed DPCO anyway.
  Build controls yourself; buy a DPCO for filings and genuinely ambiguous legal points.
- **Privacy vs KYC.** Minimisation says collect less; AML says traceability wins where money
  moves. Collect what KYC law requires, store verification results and provider references
  rather than raw IDs where allowed, encrypt and restrict them, keep them the statutory period.
- **Build vs partner for licences.** Building costs NGN 200m–4bn+ and 12–18 months; partnering
  ships in weeks but adds dependence and revenue share. Partner first unless custody is the core.
- **Conflicting numbers** (fine tiers, child age, sub-tiers, deadlines): use section 3's fixes.

---

## 7. Applying this to Sam's work (from the notes' Sam sections)

**Tereka (money data)**
- Keep it a planner with **no custody**, so no CBN licence and no AML/KYC licensing. If "cups"
  ever hold money, wallets sit with a licensed MMO, PSB or bank partner using its tiered KYC;
  consider the sandbox for novel features like automated sweeps.
- Compute budgets and categorisation on the device (encrypted local DB), sync only end-to-end
  encrypted blobs, and send the server aggregates for analytics. A breach then leaks ciphertext.
- Per-user keys (envelope encryption in a KMS) so account deletion is a key delete, backups
  included; deletion orchestrator with a cool-off that doubles as takeover protection.
- **Never read phone contacts**; request minimal mobile permissions and justify each.
- Lawful bases: contract for core budgeting; consent for marketing and optional bank-linking;
  legal obligation for any KYC retention. Using spending data for recommendations is further
  processing and needs fresh consent.

**Trameter bookings (GDPR + NDPA, payments)**
- Card data never touches Trameter: PSP hosted fields or redirect checkout, tokens only, SAQ A.
  Do not relay PANs to supplier APIs (RateHawk, Viator); prefer supplier payment links,
  merchant-of-record suppliers, or a PCI vault with a forwarding proxy.
- Split passenger names and passport numbers at ingestion; events carry booking_id. Publish a
  tombstone feed to supplier caches, email tools and search indexes. Escrow keys to honour
  tax and chargeback retention alongside erasure.
- Run passport-based "where can I go?" logic client-side so nationality never reaches the server
  unless a booking happens.
- Contract for bookings, legal obligation for tax/payment records, consent for marketing cookies;
  reject-all banner on Trameter sites (Drive Button: see reviewer note on joint control).
  Schedule 5 basis for Nigeria-EU flows and suppliers; DSAR/export service for GDPR Art 15/20.
- B2B partners will send security questionnaires: build SOC 2-shaped controls now.

**Riselist (creator payouts, KYC, minors)**
- Pay creators through a licensed payout API; holding brand money before payout can look like
  holding funds, so use escrow-style flows via the partner. Payee KYC (name, BVN/bank match, TIN
  where needed) lives in a separate, encrypted, access-logged store.
- Creators under 18 need guardian consent plus age checks under the NDPA; simpler to exclude them.
- Decide controller vs processor per data flow in brand contracts. Use opaque slugs in creator
  profile links; deterministic per-campaign pseudonyms for fraud checks.

**Across ventures:** Tereka (financial data) and Riselist (likely >5,000 data subjects in 6
months) will probably be UHL: plan registration, CAR, DPO and DPIAs. Each legal entity registers
separately; never pool user lists across ventures without separate consent. NDPC registration is
a B2B and grant selling point.

---

## Not covered by the sources, but know this (reviewer additions, late 2026)

None of this comes from the 14 talks; verify specifics before quoting them as fact.

- **Embedded widgets are joint control (Drive Button).** The CJEU's *Fashion ID* ruling (2019)
  made a site embedding a third-party plugin a joint controller for the data it triggers. The
  widget loads nothing that sets non-essential cookies or sends reader data to Trameter until the
  host's CMP signals consent (read IAB TCF / Google Consent Mode); ship a cookieless contextual
  mode by default; give publishers a joint-controller clause and a one-page data sheet.
- **LLM features (chat agents, the Drive Button pipeline).** Prompts, transcripts, embeddings and
  eval sets are personal data: inventory them, give them TTLs, and make deletion reach vector
  stores and log sinks. Use provider API terms with no training on inputs, a signed DPA and
  zero-retention where offered; redact PII before prompts (e.g. Microsoft Presidio). EU AI Act:
  chatbots must disclose they are AI (Art. 50, from August 2026); the high-risk timetable was being
  delayed by the 2025 "Digital Omnibus" proposal, so check status. Automated decisions with legal
  or similar effect carry human-review rights (GDPR Art. 22; NDPA s.37).
- **Transfers in practice.** EU to US: the EU-US Data Privacy Framework (2023) covers certified US
  vendors and survived a first General Court challenge in 2025; keep 2021 SCCs plus a transfer
  impact assessment as fallback. UK: IDTA or the UK Addendum. Nigeria: Schedule 5, documented.
- **Rights requests are an attack surface.** Verify identity before an access or export (step-up
  auth in-app, never email-only for financial data); track each request against its deadline.
- **Tooling that makes checklists real.** PII/secret scanning in CI (Presidio, gitleaks or
  TruffleHog, Semgrep); envelope encryption (cloud KMS plus Google Tink); card/ID vaults with
  forwarding proxies (VGS, Basis Theory, Skyflow); compliance automation (Vanta, Drata); analytics
  on pseudonymous IDs with a minimum group size (k >= 10) on published aggregates, or
  differential privacy (OpenDP) for public stats.
- **Payments beyond PCI scope.** EU/UK cards need SCA via 3-D Secure 2 (PSD2), run by the PSP;
  prefer network tokens and PSP vaults; confirm payee names (NIBSS name enquiry) before payouts.
- **Bulk email:** Gmail and Yahoo require one-click unsubscribe (RFC 8058), SPF, DKIM and DMARC
  since 2024. Honour Global Privacy Control for California users.
- **Children:** TikTok's own creator monetisation requires 18+; Riselist should mirror that rather
  than build guardian consent. COPPA was amended in 2025; the UK Children's Code also applies.
- **Other African markets:** Kenya (DPA 2019, ODPC), South Africa (POPIA) and Ghana (DPA 2012)
  each need a registration check before expansion; the principles-based control set carries over.

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Spotify — Padlock, crypto-shredding as a platform (2018).** With over a thousand microservices,
per-service delete endpoints could not be verified and immutable datasets could not be rewritten.
Padlock keeps a keychain per user (a key per data category, e.g. targeted ads) and hands each
service a derived key; deleting the keychain makes that user's data unreadable everywhere, with
no full inventory needed. Targets: p99 under 15 ms, 99.95% availability, fail fast. **Lesson:**
crypto-shredding plus a central key service is the paved road for Tereka's account deletion and
per-purpose opt-outs. Source: [Scalable User Privacy](https://engineering.atspotify.com/2018/9/scalable-user-privacy)

**British Airways — payment-page skimming (2018, fined 2020).** Attackers used a supplier's
stolen login (no MFA), escalated, then redirected checkout traffic for about 10 weeks; 429,612
people affected, 244,000 with card number and CVV. A forgotten debug script had also logged card
data in plaintext, and nobody monitored website code changes. Proposed fine GBP 183.39m, final
GBP 20m. **Lesson:** Trameter's checkout needs PSP-hosted fields, MFA on every vendor login,
a PAN scan in CI and payment-page script monitoring. Source: [Bird & Bird on the ICO decision](https://www.twobirds.com/en/insights/2020/global/information-commissioner-fines-british-airways-plc-20-million-in-relation-to-its-2018-data-breach)

**Twitter — security phone numbers used for ads (FTC, 2022).** Phone numbers and emails
collected "for account security" (2FA, resets) from over 140 million users were also used for ad
targeting. Penalty USD 150m, plus orders to offer non-phone MFA and run a privacy programme that
reviews new products. **Lesson:** tag each field with its purpose and block reuse at the data
layer; a Tereka phone number for login is not a marketing list. Source: [FTC press release](https://www.ftc.gov/news-events/news/press-releases/2022/05/ftc-charges-twitter-deceptively-using-account-security-data-sell-targeted-ads)

**Uber — the breach cover-up (2016, conviction 2022).** Hackers took about 57 million user
records and 600,000 driver licence numbers; Uber paid them USD 100,000 in bitcoin under NDAs
falsely stating no data was taken, while answering an FTC inquiry. New management disclosed it
in November 2017; the former CSO was convicted in October 2022 of obstruction and misprision.
**Lesson:** the breach runbook decides disclosure by rule (NDPC in 72 hours), never by reputation.
Source: [US DOJ press release](https://www.justice.gov/usao-ndca/pr/former-chief-security-officer-uber-convicted-federal-charges-covering-data-breach)

**Meta — EUR 1.2bn for EU-US transfers (2023).** Meta relied on the 2021 SCCs plus supplementary
measures; the Irish DPC found they did not answer the Schrems II risks, fined it and ordered
transfers suspended within five months. **Lesson:** a transfer mechanism is an architecture
decision; for Trameter's EU travellers pick region-pinned storage or DPF-certified vendors and
keep a transfer assessment on file. Source: [Irish DPC announcement](https://www.dataprotection.ie/news-media/press-releases/Data-Protection-Commission-announces-conclusion-of-inquiry-into-Meta-Ireland)

**Fidelity Bank — NDPC fine of NGN 555.8m (2024).** After an investigation begun in April 2023,
the NDPC found processing without informed consent in critical cases and use of non-compliant
third-party processors; the fine was 0.1% of 2023 revenue. **Lesson:** Nigeria now enforces
consent ledgers and processor DPAs; check every Tereka and Riselist vendor against the NDPC
register. Source: [TechCabal](https://techcabal.com/2024/08/21/fidelity-bank-fine/)

**Meta/WhatsApp — FCCPC and NDPC, USD 220m (2024, upheld 2025).** A 38-month joint investigation
found Meta's privacy policy and data practices offended Nigerian law; the final order came on
19 July 2024 and the tribunal upheld it on 25 April 2025. **Lesson:** in Nigeria a privacy failure
is also a consumer-protection case, so a vague or one-size global policy is a liability.
Source: [FCCPC press release](https://fccpc.gov.ng/violations-tribunal-upholds-fccpcs-220-million-fine-against-meta-whatsapp/)

---

## 8. Where to look in `references/`

| File | What it covers |
|---|---|
| `privacy-a-albertsson-engineering-diaz-baugh-anna-secureframe.md` | Albertsson data-lake erasure patterns (ejected record, crypto-shredding, tombstones); Uber privacy at speed (classification, inventory, reviews, deletion service); Diaz engineering privacy by design (minimisation, anonymous credentials, road tolling); Baugh's seven GDPR principles; HiringHub startup GDPR playbook; Secureframe SOC 2; SISA PCI DSS scoping and segmentation |
| `privacy-b-assurance-humangle-yava-alexadedipe-puppet-chido.md` | NDPA + GAID explained (Bola; HumAngle; Yava): tiers, DPO, DPIA, LIA, breach, fines, children; Pavestones startup compliance (lawful bases, consent, DPIA example, retention, hosting); AML/KYC in fintech; Ibe Chido NDPC registration and CAR runbook; Isaac Lanre CBN licence guide |
| `INDEX.md` | Line numbers for each of the 14 video sections |
