# privacy-b — cross-cutting principles

1. **The data subject comes before the business.** The NDPA hands control of data from organisations to individuals. When you weigh legitimate interest, ties go to the user. (Bola/Cybertech; HumAngle)
2. **Terms and conditions are not consent.** Consent has to be given freely, be specific to each purpose, be informed, and be an affirmative act, such as an unticked box the user ticks. Silence and pre-ticked boxes don't count. The controller must be able to prove consent, so keep a consent ledger recording purpose, timestamp, UI version and channel. (Bola; Aderonke/Pavestones)
3. **Some purposes always need consent:** direct marketing (SMS and email), children's data, sensitive data, and further processing for a new purpose. Make opt-out easy, including for SMS. (Bola; Yava/CyberadNation)
4. **Legitimate interest needs a written assessment (GAID Schedule 8)** covering purpose, necessity and balancing. Ask whether the user would reasonably expect this use. Fraud prevention passes; marketing usually fails. (Bola; HumAngle)
5. **The controller stays accountable after handing data on.** An NDA doesn't cover it. You need a GAID-compliant data processing agreement, ongoing monitoring of the processor, notice of sub-processors, and the right to stop processing and force deletion. The organisation is liable for what its employees do, so access control and offboarding are compliance controls. (Bola; Pavestones)
6. **Run a DPIA before changing anything risky**: new technology, sensitive data, or a change of platform (e.g. desktop to mobile). If high risk remains after mitigation, consult the NDPC first and don't go live without its approval. (Bola; HumAngle; Pavestones)
7. **Breach clock**: notify the NDPC within 72 hours and tell data subjects immediately when the risk is high. If the NDPC flags a third party misusing your platform, stop that processing at once or you are treated as the one in breach. (Bola; HumAngle)
8. **The NDPC's top findings** are insiders viewing data without need, cookies set without consent, and missing DPIAs. Build least privilege, access logs and a reject-all cookie banner from day one. (HumAngle)
9. **Know your tier and calendar.** Data controllers/processors of major importance (DCPMI) are tiered UHL/EHL/OHL, with thresholds of roughly 5,000 / 1,000 / 200 data subjects in 6 months. File the Compliance Audit Return by 31 March through a licensed DPCO. The DPO reports twice a year. Fines reach the higher of NGN 10m or 2% of revenue for DCPMIs, and late filing adds 50% of the fee. (Bola; Yava; Ibe Chido)
10. **Formalise the DPO role.** That means an appointment letter, a certified person, a reporting line to top management, published contact details, and no conflict with security or storage ownership. (Bola; Ibe Chido)
11. **The privacy notice must cover every kind of data subject** (customers, staff, vendors, applicants). For each, list the data, purpose, lawful basis, recipients including group companies, retention, security and how to complain. (Bola; Pavestones)
12. **Retention follows purpose, but statutory retention wins.** CBN, NCC and tax rules override erasure requests. Design deletion into backups too. (Pavestones; Bola Q&A)
13. **Cross-border transfer needs a mechanism** (GAID Schedule 5, adequacy and others) as well as a lawful basis. Government and bank buyers may insist on hosting in Nigeria. (Bola; Pavestones)
14. **Never reuse data in a way users wouldn't expect.** Examples of what goes wrong: a support team posting a customer's transactions on X, loan apps scraping phone contacts, sharing data across a corporate group, and promotions used to harvest contacts. (Bola; Pavestones)
15. **AML and KYC are legal duties, not marketing.** Identify the customer, the beneficial owner and the source of funds, then monitor and report. Not knowing the rules is no defence. Traceability beats anonymity wherever money moves. (Professor Puppet)
16. **Holding customer funds is the key licensing threshold.** Infrastructure-only licences (PSSP/PTSP, about NGN 100m–250m) sit far below wallet, MMO and payment-service-bank licences (NGN 2bn–5bn), and approval takes 12–18 months. Start with a licensed partner (Banking-as-a-Service) or the CBN sandbox, and keep Tereka custody-free for as long as possible. (Isaac Lanre)
17. **Compliance is an operating rhythm with owners.** The calendar covers registration, the CAR, DPO reports, yearly staff training, processor reviews and fast replies to regulator queries. Doing it proactively costs less than penalties and builds trust with B2B partners. (Ibe Chido; Bola)

---

## Bola (GRC consultant, CDPO/CISA) via Cybertech Assurance & Advisory Group — Nigeria Data Protection Act, GAID Explained: Stay Compliant, Avoid Fines (https://www.youtube.com/watch?v=vFhHP4o6aqw)
**The GAID (General Application and Implementation Directive, issued March 2025, enforceable from September 2025) turns the NDPA 2023 from vague law into a concrete checklist; the burden of proof is on the controller, and the data subject comes before the business.**

- **Mental models / first principles**
  - Data protection law moves control from the organisation to the individual. Ask "what does the data subject expect?" before "what does the business want?"
  - The NDPA is extraterritorial. It covers (a) anyone based in Nigeria processing anyone's data, whatever their nationality or immigration status, and (b) foreign organisations that process data of, or target, people in Nigeria. A multinational therefore runs NDPA alongside GDPR. Where laws conflict on privacy, the GAID says the NDPA takes priority.
  - Exempt bodies (faith-based organisations, some judicial and government bodies) are still bound by the core principles and data-subject rights. An exemption does not mean anything goes.
  - The NDPR (2019 regulation) is repealed. Older NDPR compliance evidence still counts, but notices and processes must be rewritten against NDPA + GAID.
- **Mechanisms (GAID structure)**: 52 articles and 10 schedules.
  - Art 1–4: scope, priority, cooperation. The NDPC can review and challenge other agencies' guidance that conflicts with the NDPA.
  - Art 5–10: exemptions and "Data Controllers/Processors of Major Importance" (DCPMI), in three tiers:
    - Ultra-High Level (UHL): banks, fintechs, telcos and similar, OR more than 5,000 data subjects in 6 months.
    - Extra-High Level (EHL): mostly government bodies, OR more than 1,000 data subjects in 6 months.
    - Ordinary-High Level (OHL): schools and similar, OR 200–999 data subjects in 6 months.
    - UHL/EHL register once and file a Compliance Audit Return (CAR) every year. OHL register every year but file no CAR (as the speaker described it).
    - CAR filing fees scale with how many data subjects you process. The speaker said they can reach about NGN 1m from 2026. (note: check the current NDPC fee schedule; the tier and fee details are the speaker's reading and have been revised before.)
  - Art 11–14, DPO:
    - Must have real expertise in local law and global practice, and must be given resources.
    - Must not be coerced or punished for doing the job, and reports to top management.
    - Can be in-house or outsourced. Extra duties are allowed only if they don't conflict with the DPO role.
    - Must hold an internationally recognised certification. The NDPC runs a yearly credential assessment and expects about 40 CPD credits a year (Schedule 3).
    - Must produce a twice-yearly report to management that feeds the RoPA (Record of Processing Activities) and is checked in the annual audit.
  - Art 15–26: principles, the six lawful bases, consent, cookies, and Legitimate Interest Assessment (LIA, Schedule 8).
  - Art 27–33: risk and security.
    - A DPIA (Schedule 4) is required for high-risk processing, new technology, or sensitive data.
    - If high risk remains after mitigation, consult the NDPC **before** processing. Without a go-ahead, do not process. If you can't mitigate the risk, drop that approach.
    - Keep a monitoring/evaluation schedule for security controls.
    - Train all staff at least once a year.
    - Breach: notify the NDPC within 72 hours, and notify data subjects **immediately** when the risk is high.
    - If the NDPC tells you a third party is misusing your platform, you must stop that processing at once. Otherwise you are treated as the one committing the breach.
  - Art 34–44:
    - Data Processing Agreement (DPA) contents are now prescribed.
    - Data-subject rights.
    - A Standard Notice to Address Grievance (SNAG, Schedule 9) template. A complaints portal is promised; the NDPC aims to respond in about 7 days.
    - DPIAs for emerging technology.
  - Final provisions: cross-border transfer (Schedule 5: adequacy list plus other mechanisms, and a lawful basis is still needed). Schedule 6 is a "data subject vulnerability index" (e.g. adapting notices for people who can't read).
- **Decisions & trade-offs**
  - Consent vs legitimate interest:
    - The GAID requires consent for six areas, including direct marketing (SMS and email), children, and sensitive data.
    - You can no longer claim LI just by saying so. You need a written LIA with three tests: **purpose** (is there a real interest?), **necessity** (is there a less intrusive way? The speaker's example was GTBank making its *737# USSD code famous without spam), and **balancing** (when in doubt, the data subject wins).
  - Under Art 20, consent is void if the processing furthers crime, hate speech or child-rights violations.
  - NDA vs DPA: an NDA only limits your financial exposure. Penalties and reputational damage still land on the controller. You need a DPA with the GAID clauses, plus ongoing monitoring of the processor, notice of any sub-processors, and the right to stop processing and force deletion.
- **Rules of thumb / checklist**
  1. Terms and conditions are **not** consent. Consent must be freely given, specific, informed, and given per purpose, with an unticked box the user ticks themselves. Silence or inactivity is never consent. The controller must be able to prove consent.
  2. Make opting out of marketing easy, including SMS. SMS has no standard unsubscribe, so build one (reply STOP, in-app toggle). Re-collect consent for existing marketing lists that lack it.
  3. The privacy notice must cover **every** category of data subject (employees, vendors, applicants, not just customers). For each category, list the data, purpose, lawful basis and how to complain. Ambiguity creates liability.
  4. Formally appoint the DPO with an appointment letter they acknowledge. Naming them on the NDPC registration form is not an appointment. Check for conflicts: someone who owns security or storage can't judge a breach in their own area.
  5. Run a gap analysis that maps NDPA + GAID requirements into a control universe, then test each control.
- **Failure modes / incidents**
  - A Nigerian fintech's support team, answering a customer's public complaint on X, posted her full name, transaction summary and timeline. That is unlawful further processing without consent, and the post stayed up.
  - Spam SMS from telcos and from brands the person never dealt with: consent can't be traced.
  - DPOs are often given a one-hour course and no mandate. Many bank DPOs hold conflicting roles.
  - Offsite backup archives make the right to delete hard to honour (raised in Q&A but not answered). Design deletion into backups, e.g. crypto-shredding or expiring backups.
- **Relevance to Sam**
  - Tereka holds financial data and Riselist will easily pass 5,000 data subjects in 6 months, so both will likely be UHL/EHL DCPMIs. Budget for NDPC registration, a yearly CAR, a certified DPO (outsourcing is fine early on), and a twice-yearly DPO report.
  - Build a consent ledger (purpose, timestamp, UI version, channel) and separate marketing toggles for SMS, email and WhatsApp.
  - Train support staff never to post user financial details publicly, and use DMs only.
  - Trameter's EU/UK travellers bring GDPR obligations as well. Draft notices that satisfy both, plus a Schedule 5 transfer basis for Nigeria-to-EU data flows and for suppliers (Viator, RateHawk).
  - Every supplier and processor (KYC vendor, SMS gateway, cloud provider) needs a GAID-compliant DPA, not just an NDA.

## HumAngle — Understanding the Nigeria Data Protection Act (https://www.youtube.com/watch?v=LfnlK-4viSo)
**A short explainer: the NDPA 2023 created the NDPC (Nigeria Data Protection Commission) as an enforcer with real fines. The biggest gaps the NDPC sees are unauthorised internal access, cookie tracking without consent, and missing DPIAs.**

- **Mental models**
  - The threat is real and measurable. The video cites about 19m Nigerian accounts breached in 2024 (4th worst in Africa, roughly 9 in 100 people) and about $500m lost to cybercrime in 2022.
  - Using someone's identity without consent is a privacy violation under both the Constitution (s.37) and the NDPA. Example: Femi Falana sued Meta for $5m over a fake health ad that used his name and image. (note: in 2025 a Lagos court reportedly awarded Falana damages against Meta; confirm before citing.)
  - How the law evolved: NDPR 2019, then the Data Protection Bureau 2022, then the NDPA June 2023. The NDPA has 12 parts covering the NDPC, controller duties, registration, enforcement and penalties.
- **Mechanisms**
  - Scope: anyone processing personal data in Nigeria, and foreign businesses collecting data from people in Nigeria.
  - Lawful basis is always required. Legitimate interest (LI) fits cases like fraud prevention. LI fails when it overrides people's rights, breaks another law, or when the person **wouldn't reasonably expect** that use. That reasonable-expectation test is the useful one.
  - A DPIA is required for high-risk processing (s.28). If risk remains after mitigation, consult the NDPC before processing.
  - Children:
    - Notices must be understandable by both the child and the guardian.
    - The video says the NDPR defined a child as under 13. (note: the NDPA treats a child as **under 18**, and parental consent plus age verification apply up to 18. Design for under-18, not under-13.)
  - Security duties:
    - Protect against leaks, theft and damage.
    - Have the ability to recover lost data (backups/DR).
    - Run regular risk assessments and test controls.
  - Breach: notify the NDPC within 72 hours.
  - Remedies: the NDPC investigates, and individuals can sue for compensation.
  - Fines:
    - Data controllers/processors of major importance pay the higher of **NGN 10m or 2% of annual gross revenue**.
    - Others pay the higher of **NGN 2m or 2%**.
    - (note: the video says "large/small companies", but the legal test is the DCPMI designation, not company size.)
    - The video also says serious cases can bring up to 1 year in prison. (note: verify which offence that refers to before relying on it.)
- **Decisions & trade-offs**
  - Many firms hide breaches to protect their reputation. That conflicts with the 72-hour duty and hurts national threat intelligence. Hiding a breach is a regulatory risk in itself.
- **Failure modes the NDPC flagged (2024 annual report)**
  1. Unauthorised access. Staff browse sensitive records without need, plus external attacks. Fix with least privilege, access logging and reviews.
  2. Cookies tracking users without clear consent.
  3. Large processors not doing DPIAs.
  - Nigeria was ranked 6th among the 10 least-prepared countries for data-security threats (2024).
- **Rules of thumb**
  - Run the reasonable-expectation test before any new use of data.
  - Restore from backups regularly to prove you can recover.
  - Log and review internal access to sensitive tables.
  - Load no non-essential cookies before consent.
- **Relevance to Sam**
  - Tereka: biggest risk is insiders and support agents viewing users' financial details. Build role-based views with masked fields, just-in-time access and audit logs from day one.
  - Fraud-prevention processing can rest on LI. Marketing cannot.
  - Use 2% of revenue in the risk model when sizing security spend.
  - Trameter and Riselist sites: a cookie banner with reject-all on the first layer. It is needed under both NDPA and GDPR/PECR.
  - Riselist creators may be minors (TikTok). Under the NDPA, under-18 means guardian consent and age checks, so either exclude minors or build a guardian-consent flow.

## Yava (CyberadNation) — NDPA GAID 2025 Explained: Nigeria's Data Protection Overview (https://www.youtube.com/watch?v=FFnYFrfKnj4)
**The GAID (20 March 2025; 117 pages, 52 articles, 10 schedules) is guidance on how to implement the NDPA, not an amendment. It retires the NDPR, sets the filing calendar and fee tiers, and supplies ready-made templates.**

- **Mental models**
  - The GAID is the operating manual for the Act.
  - Art 3(3): the NDPC stops applying the NDPR 2019 as a legal instrument. Cite the NDPA and GAID only.
  - Exemptions are narrow. Bodies exempt from registration and annual filing (community and faith-based groups, embassies and high commissions, judicial or adjudicatory bodies, multilateral organisations) must still follow the principles: lawfulness, fairness, transparency, and so on.
- **Mechanisms / numbers**
  - Annual Compliance Audit Return deadline is now **31 March** each year (previously 15 March).
  - New organisations must register as a DCPMI within **15 months of starting operations**. (note: the speaker says 15 months. Several practitioners read the GAID as requiring registration within 6 months of crossing the threshold. Check the current NDPC portal guidance.)
  - DCPMI tiers. Only UHL and EHL file audit returns; OHL does not. The GAID sub-tiers them, roughly by number of data subjects:
    - UHL: A more than 50,000; B 25,000–49,999; C under 25,000.
    - EHL: speaker said A more than 10,000; B 2,500–5,000; C under 2,500. (note: the speaker garbled these figures. Use the Schedule 10 fee table as the source.)
  - CAR filing fees cited for UHL: A NGN 1,000,000; B NGN 750,000; C NGN 500,000.
  - Consent is now explicitly required for at least: direct marketing, processing children's data, and **further processing for a purpose other than the original one**. The GAID also accepts *implied* consent in some contexts. (note: implied consent is risky in practice. Use explicit, recorded consent for anything that matters.)
  - DPOs of DCPMIs must be qualified, and the NDPC itself checks credentials every year (Schedule 3).
  - Data subjects can now send a grievance directly to the controller or processor using the SNAG template (Schedule 9), as well as complaining to the NDPC.
  - Schedules:
    1. Principles
    2. Compliance Audit Return (CAR)
    3. DPO assessment
    4. DPIA
    5. Cross-border transfer
    6. Data-subject vulnerability index
    7. DCPMI registration notice
    8. Legitimate Interest Assessment (LIA) template
    9. SNAG (grievance notice)
    10. Audit filing fees
- **Decisions & trade-offs**
  - Critics say a single 117-page, non-sectoral document is heavy going. The speaker's view is that having a directive beats having none.
  - For an engineer, the schedules work as ready-made specs. Use the DPIA and LIA templates directly as design-review artefacts.
- **Rules of thumb**
  - Put 31 March (yearly CAR) on the compliance calendar.
  - Tag every purpose in the system. A new purpose means checking consent again.
  - Accept SNAG grievances through a published channel, with an SLA and tracking.
- **Relevance to Sam**
  - Tereka/Trameter/Riselist: make registration and annual filings a tracked task, budgeting roughly NGN 0.5–1m a year per entity once in UHL.
  - Build a purpose registry (data field to purposes to lawful basis) in the schema. Any new purpose, e.g. using Tereka spending data for product recommendations, is "further processing" and needs fresh consent.
  - Give users an in-app "raise a privacy grievance" form that maps to SNAG fields.

## Aderonke Alex-Adedipe & Chinzi (Pavestones Legal, a licensed DPCO) via Eko Innovation Centre — Data Protection Compliance for Tech Startups (https://www.youtube.com/watch?v=YwJbToemwQk)
**A startup-focused walk through the principles, lawful bases, consent, DPO/DPIA/audit roles and data-subject rights. Recorded in the NDPR/NITDA era (about 2020), so the regulator and numbers are out of date, but the engineering lessons still hold.** (note: the regulator is now the NDPC, not NITDA. The NDPR has been replaced by the NDPA 2023 + GAID 2025. Fines are now the higher of NGN 10m or 2% (DCPMI) and NGN 2m or 2% (others), no longer the NDPR's 1%/2%. DPCOs are now licensed by the NDPC.)

- **Mental models / first principles**
  - Customers expect personalised service (Pine & Gilmore's "experience economy"), so every startup ends up holding personal data. Personalise, but only within the stated purpose.
  - "Data is gold": misuse enables identity theft, fraud calls that sound real because the caller has your details, and manipulation (Cambridge Analytica).
  - Data protection is not the same thing as cybersecurity. Security is one of the principles inside it.
  - The law protects **data subjects**, not the organisation. A processor that gets hacked has no protection under the law. Its duty is to have security matched to how sensitive the data is.
  - The organisation is liable for what its staff do. If an employee walks out with data, the company carries the breach and must report it. The law regulates organisations, not individual staff.
  - Roles: the **controller** decides the purpose (Amazon/Konga). The **processor** acts for the controller (a third-party merchant or delivery partner). The **data subject** is the person. The controller stays accountable even after handing data to a processor.
- **Mechanisms**
  - Principles: lawfulness, fairness and transparency; accuracy (right to correct); storage limitation; security (encryption, restricted access by level); accountability; confidentiality.
  - Lawful bases with Nigerian examples:
    - Consent.
    - Public interest: LIRS collecting employee BVN and bank details for tax.
    - Contract: a bank using a tech vendor to deliver the service the customer signed up for. Fine as long as it stays within the original purpose.
    - Legal obligation: a subpoena for MTN call logs.
    - Vital interest: an unconscious accident victim's ID used to reach next of kin or check blood type.
    - (Legitimate interest was added later by the NDPA.)
  - Consent needs a clear, unambiguous, **affirmative act**. A pre-ticked "I consent" box, or a form saying "continuing means you agree", is not consent.
  - DPO duties: answers data subjects, reports breaches to the regulator (some see a conflict of interest, but the law requires it), keeps processing records, trains staff (HR handles employee next-of-kin data too), and runs DPIAs.
  - **DPIA worked example**: a clinic moves patient records from office desktops to a mobile app. Phones leave the building and can be lost or jailbroken, so leak risk goes up. For HIV patients the harm is psychological and reputational. Do the DPIA *before* the change and specify mitigations (MDM, encryption, remote wipe).
  - DPCO audit asks: why is data collected, how is it collected and processed, who is it shared with, how long is it kept, where and how is it stored, and are controls proportionate? The DPCO then delivers gap reports, remediation and training.
  - Retention:
    - No general statutory period. Keep data only as long as is reasonable for the purpose, and be able to justify it to the regulator.
    - Sector rules override this: the speakers cited roughly 7 years for telcos (NCC) and roughly 10 years for banks. (note: check the current CBN/NCC retention rules for your sector.)
  - Cross-border storage and backup:
    - Allowed if the destination has protection at least equal to Nigeria's.
    - Government clients often insist on hosting in Nigeria. Local providers named: MainOne, BCX. Old NITDA content guidelines pushed localisation.
    - (note: under the NDPA, transfers need adequacy or another s.41–43 mechanism. Sector rules can require local primary hosting: CBN for payments data, NITDA for government data.)
  - Rights: access, rectification (e.g. a name change), erasure (unless legally required to keep), restriction or objection to unlawful use (telco promo SMS), and objection to cookie profiling.
- **Decisions & trade-offs**
  - Sharing data within a corporate group: being related companies is no excuse. Each recipient and purpose must be disclosed and consented to, or have another lawful basis. Opt-out silence doesn't count.
  - Running a promo to harvest contacts and then marketing something else to them is unlawful repurposing.
  - Local vs offshore hosting: local hosting satisfies government buyers. Offshore backup is fine where adequacy exists.
- **Failure modes / incidents**
  - Someone casually offered the speaker his company's 50–100k consumer records for her mailing list.
  - The LIRS portal exposed employees' names and incomes to the public, and the case went to court.
  - A challenge was raised against the CBN directive requiring banks to share customer data with fintechs.
  - A digital lender's loan app scraped a borrower's phone contacts and messaged non-customers to pressure repayment. No lawful basis. (note: since then the FCCPC's 2022 digital lending rules and 2025 DEON regulations explicitly ban contact-harassment and set fines, and the NDPC fined loan apps.)
  - Facebook was fined $5bn by the FTC after Cambridge Analytica.
  - Regulators were "educating before punishing" back then. (note: enforcement has since become real. The NDPC fined Fidelity Bank NGN 555.8m in 2024 the FCCPC fined Meta $220m in 2024, and regulators have acted against loan apps. Verify the figures before citing.)
- **Rules of thumb**
  - Never pre-tick consent boxes. Keep "I consent" and "I do not consent" as genuinely equal choices.
  - The privacy policy is the backbone of compliance. It lists data types, purposes, storage, retention, recipients (affiliates included), security and how to complain.
  - Run a DPIA for any change of processing platform, not only for new products.
  - Offboarding must revoke access and prevent exfiltration (DLP, no local exports).
  - Set and justify retention per data class. Statutory retention beats erasure requests.
- **Relevance to Sam**
  - Tereka must **never** read phone contacts. It's the exact loan-app anti-pattern and also a FCCPC issue. Request minimal mobile permissions and justify each one.
  - Sharing data among Sam's ventures (Trameter, Tereka, Riselist) is "group sharing" and needs explicit, separate consent per venture. Never pool user lists across them.
  - Retention matrix: booking and financial records follow statutory periods (tax, CBN, PCI). Marketing and profile data get purged after inactivity, e.g. 24 months.
  - Offshore cloud (AWS/GCP in the EU) is acceptable with an adequacy or SCC-style mechanism. Keep a Nigerian-hosted option ready for government or bank B2B deals.

## Professor Puppet (fintech security & regulation course) — AML and KYC in Fintech (https://www.youtube.com/watch?v=R6hEfuom49s)
**AML and KYC are government-imposed duties. They let the state trace illicit money and collect tax. A fintech that ignores them can be fined or shut down, and not knowing the rules is no defence.**

- **Mental models / first principles**
  - **AML (anti-money laundering)**: stop criminal proceeds (drugs, fraud, ransom, blackmail) being disguised as legitimate funds. Governments also treat tax evasion as a form of laundering.
  - **KYC (know your customer)** is *not* marketing's "understand your customer". It is a legal duty to identify who is putting money in. For companies, that means who ultimately owns them (beneficial ownership) and where the funds come from. Then you can detect and report.
  - Identity is the join key. Once you hold a verified national ID or tax number (SSN/passport/NIN/BVN), transactions can be reported to tax authorities and investigators.
  - Financial records are how the state catches people it can't otherwise convict: Al Capone was jailed for tax evasion, proved through his accountant's evidence.
  - Jurisdiction follows your footprint. An office, customers or attachable assets in a country let its regulator reach you, even as an "offshore" crypto exchange.
  - Crypto's built-in anonymity clashes directly with KYC/AML. Regulators are steadily pulling crypto inside the perimeter.
- **Mechanisms**
  - KYC: identify and verify the customer, identify beneficial owners, establish source of funds, and judge whether they are a bad actor (fraud, sanctions, shell companies used to dodge tax or campaign-finance law).
  - AML: ongoing transaction monitoring and reporting to authorities.
  - The speaker's US example: citizens must file yearly foreign-account reports (FBAR), and he said being even a day late costs about $10k automatically. (note: overstated. The non-wilful FBAR penalty is *up to* about $10k (inflation-adjusted, roughly $16k), it is not automatic, and since *Bittner v US* (2023) it applies per report, not per account.)
- **Decisions & trade-offs**
  - Privacy and anonymity vs regulatory traceability. In regulated money flows, traceability wins. Design privacy *around* KYC (minimise, encrypt, restrict access), not *instead of* it.
  - Compliance cost vs existential risk. Fines can reach hundreds of millions of dollars, or a court can shut you down. Early, cheap compliance is a far better bet.
- **Rules of thumb**
  - Assume AML/KYC applies the moment you touch other people's money: holding it, moving it, paying out, or offering wallets or crypto.
  - Ignorance and "we're a tech company" are not defences. The speaker said regulators can apply duties retroactively. (note: the speaker says "ex post facto". The accurate point is that regulators can enforce existing laws for past conduct you didn't realise was covered. New laws generally can't be applied retroactively.)
  - Every jurisdiction where you have users, staff or assets is one whose AML rules you must map.
- **Failure modes**
  - Founders building payments or crypto products without realising they are a regulated "financial institution", then facing enforcement that wipes out the business overnight.
- **Relevance to Sam**
  - **Tereka**: if it only plans and organises money (no custody, no transfers), it stays outside AML/KYC licensing. The moment it holds funds, sweeps savings or moves money, it needs a CBN-licensed partner. Use a Banking-as-a-Service or PSSP partner's KYC (BVN/NIN verification, tiered KYC limits) and avoid becoming the regulated entity early.
  - **Riselist payouts**: paying creators triggers KYC of payees (name, BVN/bank match, TIN where needed) and screening. Use a licensed payout provider. Keep verification artefacts in a separate, encrypted, access-logged store, and keep only what the law requires.
  - **Trameter**: card payments go through a PSP. Merchant-of-record suppliers handle most AML, but watch for refunds to different cards and for high-value bookings (a fraud/AML signal).
  - KYC data is the most sensitive data Sam will hold. The NDPA treats it as high risk, so a DPIA is needed. Keep it in line with CBN retention rules, which run longer than privacy minimisation would suggest: the legal obligation wins over erasure requests.
  - Links to Sam's Jev sanctions-screening project: screening is one KYC/AML control.

## Ibe Chido & Associates — Data Protection and Compliance Registration in Nigeria (https://www.youtube.com/watch?v=oeUSe6b3Q64)
**A practical runbook for NDPC registration: work out whether you are a DCPMI, register on the NDPC portal, file a Compliance Audit Return (CAR) every year through a licensed DPCO, keep a DPO, and budget the fees. Compliance is ongoing, not a one-off certificate.**

- **Mental models**
  - Compliance is about trust. Businesses and NGOs handle emails, phones, medical and financial data, and being labelled non-compliant damages partnerships, especially with international clients who check this during due diligence.
  - Obligations scale with risk: the bigger the data impact, the heavier the duties (UHL > EHL > OHL).
  - Exempt from **registration** is not exempt from **principles**. Community or faith groups and embassies still have to process lawfully, fairly and transparently.
- **Mechanisms (step by step)**
  1. Work out whether you are a DCPMI. Banks, telcos, large hospitals and international NGOs clearly are, and most medium or large entities qualify.
  2. Engage a licensed DPCO (Data Protection Compliance Organisation). The speaker says the NDPC won't accept filings from unlicensed consultants.
  3. Create an account on the **NDPC information management portal**.
  4. Upload incorporation documents and the privacy policy.
  5. Pay the fees.
  6. The NDPC reviews, may ask for clarification, and then issues a registration certificate.
  - The portal also hosts public registers of licensed DPCOs and of registered DCPMIs. Use it to check vendors and partners.
  - Compliance Audit Return: due yearly by **31 March**. New companies are given a 15-month window (as the speaker states it). UHL and EHL file through a licensed DPCO. Late filing costs **a penalty of 50% of the CAR fee**.
  - DPO: required for DCPMIs. Must be independent, with contact details **published** for data subjects. Writes twice-yearly internal reports that the NDPC may review alongside the CAR.
  - Fees:
    - Registration fees are set by risk tier, plus CAR filing fees and renewal fees.
    - The speaker mentions about NGN 5,000 per data processor a controller engages. (note: check the current NDPC fee schedule; this line was unclear in the talk.)
    - Missed payments can get you suspended from the register, which means you can't lawfully process data.
  - Sanctions: higher of NGN 10m or 2% of prior-year gross revenue. (note: the speaker swaps the tiers. Under NDPA s.48 the **NGN 10m / 2%** cap applies to DCPMIs and **NGN 2m / 2%** to others.)
- **Decisions & trade-offs**
  - In-house compliance vs a DPCO: UHL/EHL filings have to go through a DPCO anyway, so pick one that can also train staff and review the privacy policy.
  - Respond to NDPC queries straight away. Delay escalates the case. Proactive compliance is cheaper than penalties.
- **Rules of thumb / checklist**
  - Put registration renewal, the 31 March CAR, the twice-yearly DPO report and the yearly staff training on a compliance calendar with owners.
  - Publish the DPO contact (dpo@ alias) in the privacy notice and the app.
  - Keep incorporation documents, privacy policy versions and DPAs (data processing agreements) in a document store ready for audit.
  - Watch the NDPC site for updates; the rules change often.
  - When choosing processors, check that they are themselves on the NDPC register.
- **Relevance to Sam**
  - Each legal entity registers separately. If Tereka, Riselist and Trameter are separate companies, that means three registrations, three CARs, possibly one shared outsourced DPO (if there's no conflict) and one DPCO relationship.
  - Being listed on the NDPC register is a selling point for B2B: brands in Riselist's case, travel partners in Trameter's. It can also count in grant applications.
  - For Trameter's EU/UK side, add GDPR Art 27 representative checks and ICO registration if serving UK users with a UK presence. (note: UK ICO data-protection fee applies to UK-established controllers.)

## Isaac Lanre (ex-fintech software engineer) — Complete Guide to CBN Licenses for Nigerian Fintech Startups (https://www.youtube.com/watch?v=CSFH73-i8nk)
**Which CBN licence you need depends on three things: what service you offer, how money moves, and above all whether you hold customer funds. Capital needs range from about NGN 50m to NGN 5bn and approval takes 12–18 months. Pick the lightest licence that fits, or partner with a licensed firm or use the sandbox first.**

- **Mental models / first principles**
  - Holding customer funds is the key threshold. Moving money as technical infrastructure is lightly regulated. Holding money (wallets, deposits) means heavy capital, KYC/AML and prudential oversight.
  - Picking the wrong licence can cost years. Map the money flow first, then the licence.
  - Licensing costs more than the fee: capital tied up for 12–18 months with no revenue, plus compliance staff and systems.
- **Mechanisms: licence menu as the speaker gives it** (note: figures follow the CBN's 2020 capital framework. Several practitioners read the escrow deposit as the *same* paid-up capital lodged with the CBN, not an extra sum on top, so "capital + escrow = 2x" may overstate the cost. PSSP/PTSP are now often grouped under "Payment Solution Services" at about NGN 250m. Check the latest CBN circulars; capital levels were under review in 2025–26.)
  | Licence | What it allows | Key limits | Capital cited |
  |---|---|---|---|
  | PSSP | Payment gateways, checkout, merchant APIs (the Paystack/Flutterwave type) | No holding funds, no wallets | NGN 100m + NGN 100m escrow + NGN 100k application fee (non-refundable) |
  | PTSP | Deploy and manage POS terminals | Needs PCI DSS / PA-DSS (note: PA-DSS was retired in 2022 and replaced by the PCI Software Security Framework), rollout plan, bank agreements | Same as PSSP |
  | Switching & Processing | Interbank switching, card processing, clearing and settlement (the Interswitch type) | PCI DSS, DR plans, risk framework | NGN 2bn + NGN 2bn escrow |
  | Mobile Money Operator | Wallets, holding funds, transfers, bill pay (the OPay/Paga type) | 5-year business plan, strong KYC/AML, data protection policy, telco and bank agreements | NGN 2bn + NGN 2bn escrow |
  | Payment Service Bank | Deposits, transfers, savings, debit cards | **No lending**. At least 25% of agents rural or underserved | NGN 5bn |
  | Super-agent | Run agent/POS networks for licensed institutions | Agent agreements, risk controls | About NGN 50m+ (cheapest entry) |
  | Regulatory sandbox | Test new products under CBN supervision | Time-boxed | No capital deposit. About 45–60 business days to approve |
  - Hidden costs:
    - NGN 2–10m for legal and compliance advisers (poor documentation is a top reason for rejection).
    - NGN 5–50m for IT security, KYC software, transaction monitoring, training, data protection policies and a compliant office, all before approval.
    - Renewal fees above NGN 1m a year.
    - Monthly or quarterly returns, audits and security upgrades.
- **Decisions & trade-offs**
  - Build vs partner:
    - Building gives you control and margin, but costs NGN 200m–4bn+ and 12–18 months.
    - Partnering (sitting on a licensed PSSP, MMO or bank's rails, i.e. Banking-as-a-Service) lets you ship in weeks. The trade-off is dependence on the partner, revenue share, and their KYC tiers and limits.
  - Sandbox vs full licence: use the sandbox when the product doesn't fit an existing category, and to validate before committing capital.
  - The speaker doesn't cover other routes: microfinance bank (unit MFB), international money transfer operator, or FCCPC digital-lending registration (needed for consumer loans).
- **Rules of thumb**
  - Draw the money-flow diagram: who holds the funds at each step, and whose ledger is the source of truth. If it's yours, you're in MMO/bank territory.
  - The licence brings security duties: PCI DSS for card data, plus KYC/AML programmes, DR and risk frameworks. Design these in, not after approval.
  - Budget the timeline. 12–18 months of capital lock-up should be in the fundraising model.
- **Failure modes**
  - Applying for the wrong licence.
  - Under-funding the escrow (it must be paid as one lump sum).
  - Thin documentation leading to rejection.
  - Running without a licence. (note: the CBN has penalised and stopped unlicensed operators, and in 2024 it told several fintechs to pause onboarding over KYC lapses.)
- **Relevance to Sam**
  - **Tereka**: keep it a *planner* with no custody, so no CBN licence is needed. If it later adds "cups" that actually hold money, partner with a licensed MMO, PSB or bank: wallets sit in the partner's name, and Tereka gets an API plus the partner's tiered KYC. Consider the sandbox for novel features such as automated sweeps. Never commingle user funds in Tereka's own accounts.
  - **Riselist payouts**: use a licensed PSSP/MMO payout API. Holding brand money before paying creators can look like holding funds. Use escrow-style flows through the licensed partner, or merchant-of-record arrangements.
  - **Trameter**: stay a merchant through a PSP. Card data never touches Trameter servers (hosted fields or tokenisation keep you at PCI DSS SAQ A).
  - Plan which licence fits before fundraising, and keep compliance artefacts (KYC policy, AML policy, NDPA policy, DR plan) ready to reuse for partner due diligence.

