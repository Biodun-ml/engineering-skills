# gtme-a — cross-cutting principles

1. **GTM engineering = removing growth constraints with technology instead of headcount or spend** — not just "cold outbound done better"; it covers inbound, CRM data, content, CX, support. (Osman, GTME Framework; Saruggia, What Is a GTM Engineer)
2. **Run GTM like a product team on an engineering release cadence** — sellers act as PMs feeding field signal; GTMEs ship data, automations and campaigns every ~2 weeks. (Yash, Clay's First GTME; Everett, Technical Bits)
3. **The list beats the message; define customers by the job/initiative they're in now, not a static ICP.** Use the "magic wand" question: at what exact moment would you want to appear in front of them? (Osman)
4. **Stack signals into a story** — one signal (funding, a hire) is weak; combinations (new leader + job posts + new tool) reveal priorities. Then profile (team size, seniority, uptime) to change what the signal means. (Osman)
5. **Two workflow types: scheduled discovery (RSS + date-limited searches → cheap keyword filter → LLM entity extraction) and per-account profiling.** (Osman)
6. **Proprietary, creative signals win** — satellite truck counts for warehouse headcount, hospital capacity from floor plans, trust-portal brand scoring, subprocessor-list scraping, "one US hire in 6 months". Do it manually once before automating. (Yash; Osman)
7. **Four technical layers: data → orchestration → agents → execution.** The goal is a continuously updated virtual copy of the market. (Everett)
8. **Data layer musts: waterfall multiple providers with accuracy evals, entity-resolve across sources, refresh selectively by field volatility and cost.** (Everett)
9. **Orchestration is distributed data engineering** — mixed real-time/bulk needs, fan-out, failures, sync races (wait/poll until the CRM→sequencer sync lands), and cross-channel suppression. (Everett)
10. **GTM agents: one long-running, mostly dormant agent per account, woken by triggers/heartbeat, with human feedback; write agent outputs to separate CRM fields.** The human–agent handoff is the hardest unsolved problem. (Everett)
11. **Cold email is thin and decaying** — ~0.5–1% replies over ~20M emails; LinkedIn ~3–4x email. Protect the main domain with secondary sending domains and route replies back. (Everett)
12. **Human skeleton + 2–3 LLM-filled slots beats fully AI-written copy; plug-in "AI SDRs" largely haven't delivered.** As volume commoditises, taste and specificity matter more. "Did I earn the right to message them?" (Osman)
13. **Every campaign angle decays within a few quarters; run a written monthly thesis with predicted reply/meeting rates, double down on winners, revive old tactics when the zeitgeist turns.** (Yash)
14. **Automate the manual, never the important** — early on, pipe every signup/conversion into a channel and read it personally. (Yash)
15. **Continuously re-score**: if disqualified leads close repeatably, the score is wrong; turn qualitative sales observations into discrete features (e.g. org complexity) and retrain a simple value model (kNN ACV with top-feature output). (Yash; Osman)
16. **Choose channels before tools; buy commodities (CRM, sequencer, scheduler), build only where it adds customer value or scale forces it.** Keep pipelines observable (a visual table) and expose custom Claude Code tools as HTTP endpoints called by the orchestrator. (Yash; Saruggia, Claude Code + Clay)
17. **Stage-dependent: be thrifty pre-traction (Sheets, Slack, paused tool subscriptions, startup CRM deals), get a CRM early, hire/assign a GTME when balls drop from lack of time; start with a central GTME team before embedding.** (Yash)
18. **Hire "figure-outers"** — tinkerers, no-code power users, data/SQL people, CRM admins, BDRs who automated their own work; test with an unfamiliar problem and ask what they messed up. Results shipped beat certifications. (Yash; Saruggia)
19. **Focus reveals bottlenecks** — an overloaded operator should protect one priority and let the other visibly lag rather than alternate which ball drops. (Yash)
20. **Revenue per employee is the GTME north-star KPI; SDR headcount has diminishing returns.** (Saruggia)

---

## Yash Tekriwal (Clay, first GTM engineer; host Pascal, focal) — GTM Engineering with Clay's First GTM Engineer (https://www.youtube.com/watch?v=CdeMa9mZTLI)
**GTM engineering = RevOps turned from a maintenance function into a growth experimentation lab, run like a product team; automate the manual, never automate away the learning.**

- **Mental models / first principles**
  - Origin: in Aug 2023 Clay had PLG revenue but no sales/RevOps staff. One person (Yash) had to do CRM hygiene for PLG data (a full RevOps job), inbound scoring and deal-stage tracking, plus be the AE. AI/low-code tools collapsed the manual work at the intersection of those roles, so one technical person could cover them. The title was coined partly to dogfood Clay.
  - RevOps vs GTME: RevOps "keeps the ship running" (clean data, territories, forecasting, account mapping) and is hired once revenue exists. GTME adds a growth thesis: same data skills, plus "what if we test this campaign / change lead scoring / route different info to reps?"
  - Definition drifts by stage: early = sales engineer + RevOps + seller; later = RevOps + data engineering/analytics + growth hacker, architecting Clay + CRM + warehouse + Slack to enable sellers.
  - GTM as a product: sales has always been an individual sport (reps hoard tactics, results confounded by charisma). Treat sellers as PMs who feed field signal (complaints, patterns) to GTM engineers, who build workflows. Experiments become possible because automation builds in 1–2 days what took teams weeks, freeing time to measure.
- **Mechanisms**
  - "Inbound" is broad: form fills, product signups, website visitors, social mentions — any demonstrated interest.
  - Re-score inbound continuously: if leads you DQ'd and handed to support/sales-assist close at repeatable values, your score is wrong.
  - Small team: contact every website visitor and multi-thread after a call. At scale: message only decision-makers/influencers that meet the bar, with "companies like you use us" context.
  - Outbound: each month, a written thesis per campaign for a slice of ICP with predicted reply/meeting rates. Variants: hyper-personal flattery copy; trigger-based (fundraise, new dev hires, job change); social-mention based. Use Claude/ChatGPT as an experiment brainstormer.
  - Copy/campaign half-life: a given angle lasts "a few quarters at best", then tires; dead tactics can revive later (in-person events after COVID). Example: emailing SMBs citing Reddit threads that ask for their services → pitch Reddit ads.
  - Tech stack in three tiers, chosen only after picking channels: (1) every GTM org: CRM + a way to fill it (enrichment, e.g. Clay waterfall + AI web scraping); (2) multi-channel: email sequencer (commoditised: Instantly, Smartlead, Outreach, Clay native), omni-channel DMs (lemlist, La Growth Machine), dialers (Aircall, Dialpad, Nooks); (3) channel-specific: inbound routing (Chili Piper, LeanData-style routers), copy tools (Twain, Octave), Salesforce dedupe/hierarchy packages. Core: CRM, sequencer, warehouse, enrichment.
  - Slack as early GTM brain: social-listening feed (Syften/Trigify) into a channel; every product signup posted to Slack and Yash personally emailed interesting domains within seconds (manually, on purpose); "ring the gong" channel for conversions with plan, price, days-from-trial, reactivation flag.
  - Clay internal build: every rep gets a morning Slack digest of the day's meetings with a linked research doc (person, company, signals, recommended demo).
  - Creative enrichment examples: counting trucks in Google Maps satellite images of warehouses to estimate frontline headcount → "you could hire 20% more"; estimating hospital beds from floor plans + NIH data; parsing county budget plans for edtech; Yash's demo — LinkedIn URL in, one-page "stalker doc" + custom career meme out, sent by email and LinkedIn.
- **Decisions & trade-offs**
  - Stage 0→$1M: be thrifty — Sheets, Slack, a low Clay plan you pause between campaigns; but get a CRM early (startup programmes ~80% off from HubSpot/Salesforce/Attio). Traction is about pace, not the $1M mark.
  - Founder choice: become the GTM engineer yourself or hire a "full-stack figure-outer"; if you can't find one, pick one growth thesis (Clay chose PLG first) and pursue it doggedly, accepting you may re-scope the hire in 6–12 months.
  - Org design: central "hit team" (intake from sales/marketing/CS into a prioritised table, quarterly priorities by impact, reach, deal size, velocity) vs embedded GTMEs per team (Intercom). Central gets dragged toward enterprise sales; embedded gains depth, loses visibility. Start central — easier to embed later than to re-centralise.
  - Past $10M at hyperscale: specialise fast; generalists can't keep up.
  - Trade cash for expertise early: an agency can validate/invalidate a channel faster and hand systems over later; time saved is burn saved.
- **Rules of thumb**
  - Automate the manual, not the important; the founding team should still read the raw stream.
  - Hiring signals (outbound): more meetings booked than the team can take; deal velocity rising; balls dropped from lack of time (Yash took 20–25 calls/week — not sustainable). Inbound: mis-DQ'd leads → fix the system; qualified leads that stall → fix sales process (get consultants).
  - Hire tinkerers with "shiny tool syndrome", Zapier/Make/Bubble experts, data/SQL people, CRM admins, "sales hackers" (BDRs who automated their own work). A CS degree is not proof of transferable computational thinking (~20–30% of engineers struggle with Clay).
  - Interview with an unfamiliar problem; have them walk through the build and what they messed up — AI can build the workflow, so test understanding.
  - Before automating a creative signal, do it manually once ("how would I even get this?").
- **Failure modes**
  - Yash underperformed his first three months on data infra; pivoted to sales/marketing.
  - Overloaded single GTME oscillating which ball to drop each week hides the real bottleneck from leadership. Fix: protect one priority (customer calls), visibly do the minimum elsewhere so the gap is obvious and gets resourced.
  - Sequencer feature delayed as "commoditised" until it combined with a real pain (AI copywriting across per-sentence columns was too hard).
  - Maintenance work crowds out bets; budget explicitly for both.
- **Relevance to Sam**
  - Trameter: Sam is the "figure-outer" archetype; treat the Drive Button partner pipeline as a product with experiments. Stack order: pick the channel (blogger outbound) first, then a CRM (HubSpot/Attio free tier or a Postgres table) + enrichment (Claude Code/n8n scrapers instead of paid Clay at first). Build creative proprietary signals the way the truck-counting example does: e.g. count outbound affiliate links (Viator/GetYourGuide/Booking) per article, posting cadence, destination coverage vs Trameter inventory, traffic estimates — then personalise ("your 40 Lisbon posts have no bookable tours"). Post every widget install/partner signup and first booking to a Slack/WhatsApp "gong" channel and read them personally at first. Write a monthly campaign thesis with predicted reply rates; expect angles to tire within quarters. A "stalker doc" equivalent: auto-generate a one-page preview showing the blogger's own article with Drive Buttons injected — the Clay demo pattern applied to the product itself.
  - Tereka: put every signup into a channel and personally reach interesting users early; don't automate the learning away.

## Everett Berry (Clay) — GTM Engineering: The Technical Bits (AI Engineer conf) (https://www.youtube.com/watch?v=UhCY231d0FQ)
**GTM engineering is a distributed-systems problem in four layers — data, orchestration, agents, execution — whose goal is a perfect, continuously updated virtual copy of your market.**

- **Mental models / first principles**
  - GTME exists because GTM teams can now ship at engineering cadence. Clay pushes new data, automations and campaigns on a two-week release cycle. GTME is about removing the constraints that stopped GTM teams shipping fast; the role's leverage grows with model capability.
  - Data goal: a virtual copy of the market (accounts + contacts). Accounts are in constant flux from three sources: the company itself (M&A, offices, products), your own actions on it (marketing, sequences, meetings), and its signals (hiring/firing). The CRM is a state machine you must keep accurate.
- **Mechanisms**
  - **Data layer.** On a new CRM: first fill accounts with relevant contacts, then layer third-party data — hierarchy, firmographics (size), technographics (stack) — then build signals on top. *Waterfalling*: no vendor covers everything (one provider gave ~half the phone numbers for a country set), so query providers in sequence until filled; run evals on provider accuracy. Merge first-party data. Refreshes cost money, so update fields selectively. Signals are pushed to you as well as pulled. Entity resolution across sources is mandatory because each vendor represents the account differently.
  - **Orchestration.** Typical base stack: CRM, warehouse, sequencer, dialer, call notetaker, Slack — real teams touch 10–30 tools, each with its own view. Systems differ in needs: real-time single-record vs daily bulk (100k+ rows); volatile fields (headcount) vs stable (HQ). You need per-field refresh logic, fan-out to many systems, and failure handling. Classic gotcha: CRM↔sequencer sync independently of your orchestrator, so after creating a contact you must wait/poll until it appears in the sequencer before enrolling — add waits and loops. Clay's model: a graph of general nodes (agent, tool call, conditional, code, map-reduce fan-out/fan-in), started by trigger or schedule, merged, then pushed to rep interfaces.
  - **Agents.** GTM agents are long-running (weeks/months, a whole deal cycle), need a very low error rate (they produce customer communication), and map unstructured reasoning into structured CRM fields. Architecture: one agent per account with persistent state, dormant most of the time, woken by smart triggers or a heartbeat, ingests current context from data + orchestration layers, accepts human feedback; the frontier is continual learning/next-best-action (not solved yet). Example: a "closed-lost reawaken" agent on a time trigger (wait before re-attacking), reading call recordings (Gong), email, CRM, warehouse.
  - **Execution.** Cold email response decays year on year. Rough channel ratios: LinkedIn 3–4x cold email; cold calls ≈ cold email. Smartlead data over ~20M emails: 0.5–1% reply rates, so ~1 reply per 100 contacts — margins are thin, so a wrong agent action costs a lot.
- **Decisions & trade-offs**
  - Send as the rep (rep-proxied inboxes on the sequencer) vs from secondary domains: rep/main domain is credible but risks main domain reputation; secondary domains protect it but require routing replies back to the main domain/rep. Clay does both by account segment.
  - Build vs buy orchestration: either is fine, but the graph-of-nodes pattern is the modern design.
  - Field refresh: pay for freshness only on fields whose value changes and matters.
- **Rules of thumb**
  - Keep agent-written CRM fields separate from human- and deterministic-system fields.
  - Multi-channel needs cross-suppression: a meeting booked by phone must stop the email sequence and lifecycle marketing enrolment.
  - Inbound has the same orchestration problem: routing, qualification, historical context.
- **Failure modes**
  - Teams skip the hard layers (entity resolution, sync races, suppression) and automated plays break.
  - Hardest open problem: the human–agent interface — reps not knowing what the agent did, or disagreeing; a human still takes the call.
  - Domain reputation damage from bad automated sends.
- **Relevance to Sam**
  - Trameter: this is the architecture blueprint for a Drive Button partner engine. Data layer = a Postgres "blog accounts" table (domain as key) with contacts (editor/owner), firmographics (traffic, niche, geography, languages), technographics (WordPress/Ghost/Substack, existing affiliate networks — Viator, GetYourGuide, Booking, Stay22), and signals (new destination posts, traffic spikes, affiliate-link churn). Waterfall email finding (Hunter/Apollo/site contact pages/Claude scraping) and evaluate accuracy per source. Use Sam's entity-resolution skills to dedupe blogs across lists (same blog, multiple domains/handles). Orchestrate with n8n as the node graph; handle sequencer sync lag with wait/poll steps. A per-partner long-running agent fits the partner lifecycle: dormant, woken by events (installed widget, zero clicks after 14 days, new article published) to nudge or suggest placements. Send cold outreach from secondary domains, not trameter's main domain; route replies into one inbox. Expect ~1% cold email replies — prioritise LinkedIn/Instagram DMs and warm intros (and WhatsApp for Nigerian bloggers) where ratios are better.
  - Tereka: separate agent-written from user-written fields if any AI nudges are stored per user.

## Osman Sheikhnureldin (Head of GTM Engineering, Clay; with founders of Thoras AI and Keragon; focal) — The GTM Engineering Framework (https://www.youtube.com/watch?v=yNSf3CE6RvQ)
**Who and when beats what you say: define the customer by the job/initiative they're in right now, translate that moment into combinable open-web signals, then write a message so specific it earns the right to interrupt.**

- **Mental models / first principles**
  - GTME = removing growth constraints with technology rather than headcount or spend. It is not "cold outbound done better"; it applies to marketing, CX, support — any customer-facing decision.
  - The list matters as much as or more than the message. Outreach is interruptive; at scale replies are 1–2%. A small startup can't run tens of thousands of emails, so it must be hyper-targeted at people in-market now with a pain you solve.
  - Static ICP ("marketing managers at early startups using HubSpot") says nothing about current priorities. Replace it with jobs-to-be-done / initiatives inferred from data.
  - One signal is weak; stacked signals tell a story ("new head of sales + many SDR job posts + just adopted Salesforce" > "raised a round").
  - Commoditisation: when anyone can send 1,000 emails/day, volume stops working, so human taste and creativity matter more, not less.
- **Mechanisms (the three-step framework)**
  1. **Right customer at the right time.** Ask the "magic wand" question: if you could appear in front of any prospect at the exact moment a condition became true, what would it be? Also: what pain do we solve and who has it at a specific time? Reverse-engineering from closed customers only works when they came from non-network channels; 20 friends-of-founder customers share nothing.
  2. **Translate the moment into data.** Don't constrain by tool at first; be creative. Then build two workflow types: (a) **discovery flow** on a schedule — RSS feeds of PR/news sites + date-limited Google searches (last 2 weeks, keyword-specific) → cheap keyword filter (no AI needed) → LLM extracts *which* organisation it's about → enrich; (b) **profiling flow** — given a known account, determine stack, recent changes, team size.
  3. **Tailor the message.** Be painfully specific about the pain, tools and how it feels; founders from the domain have an edge. Best-performing pattern: a human-written template skeleton with 2–3 LLM-filled slots (e.g. scrape a customer logo from their site → "you already have Salesforce as a customer; we can help you win more like HubSpot").
  - **Clay's own scoring workflow:** Claygent researches each account on what they sell (B2B/B2C/hybrid), how they sell (PLG/sales-led/both), and who they sell to (target department and title). Used for scoring (hybrid scores highest, B2C lowest), message angle (PLG → enriching free-email signups), and personalised landing pages by account.
  - **ACV model:** a simple nearest-neighbours model predicts contract value per account from historicals and outputs the top ~25 features driving value. Sales feedback becomes new discrete features (e.g. "organisational complexity" via locations, teams, acquisitions in last year), retrained and tested weekly. Data never "done".
  - **Creative signal examples:** Vanta screenshots prospects' trust portals and uses AI to score brand consistency vs main site. A EU→US food-import helper targets firms with 100+ employees but exactly one US hire in the last 6 months + rising US ad spend + a new US page on the site. Keragon (HIPAA automation): magic moment = 30–90 days after a new EHR go-live; signals = PR/news, patient-portal FHIR API subdomain patterns (e.g. fhir.<vendor>), subprocessor lists in trust centres (compliance forces disclosure — scrape them for stack changes), job posts for EHR integration, new CIO, tiny project team on a big system. Thoras (cloud cost/reliability): signal = high-growth company launching a second product (stack starts to break), plus status-page uptime, SLA language in ToS, Datadog adoption, finance hires mentioning cloud, pre-IPO/M&A — avoid companies cutting costs because they're dying.
  - Voice: skeptical of AI cold-calling; use AI on call recordings to extract competitor mentions and renewal dates into Salesforce. AI video templating (one tour video → 20 versions with different reps).
- **Decisions & trade-offs**
  - Large brands can afford generic messaging because brand + systems absorb low-quality leads; startups cannot.
  - Signal timing vs profiling: the signal says *when*; profiling (team size, seniority changes, uptime) changes *what it means* and the message.
  - Use AI for what humans aren't advantaged at (research, extraction); keep human taste on copy and live conversations.
- **Rules of thumb**
  - "Did I earn the right to message this person?"
  - Commit a few months; GTME doesn't show results in one month.
  - Regulated/compliance-heavy prospects leak lots of public data — exploit it.
  - Turn every qualitative sales observation into a discrete, computable feature.
  - 25 data points with no "therefore do X" is useless; map data to next actions.
- **Failure modes**
  - Fully AI-written emails and plug-in "AI SDRs" have largely not delivered pipeline, especially for small companies.
  - Misreading signals: cost-cutting can mean distress, not growth; lead lists built from investor-irrelevant data (e.g. pitching Series B startups to a seed fund) prove no research was done.
  - Keragon/Thoras learned late that other personas (finance, product) shared the pain.
- **Relevance to Sam**
  - Trameter: magic-wand moments for a travel blogger: (1) just published a cluster of new destination guides; (2) just joined/left an affiliate programme or added affiliate disclosure page; (3) traffic surge (seasonal: pre-summer, Detty December for Nigeria-focused blogs); (4) launched a newsletter or media kit/"work with me" page (monetisation intent); (5) Viator/GetYourGuide links in old posts that are broken or out of stock. Discovery flow: scheduled RSS ingest of thousands of travel blogs + keyword filter + LLM extracting destinations covered → join against Trameter's GeoNames-based location master and Viator/RateHawk inventory to compute "bookable coverage" per blog. Profiling flow: CMS, affiliate networks in outbound links, posting cadence, audience geography, solo vs team. Score with a simple model like Clay's ACV kNN once partners produce bookings. Message = human skeleton + slots: "Your [N] posts on [city] link to [competitor]; here's what the same article looks like with bookable Drive Buttons." Nigerian/African bloggers: check WhatsApp numbers on "contact" pages and Instagram bios; earn the right with a naira-relevant earnings estimate.
  - Tereka: magic moment = salary day / January budgeting / new job; target via content and partners rather than cold outreach.

## Michael Saruggia — What Is a GTM Engineer? And How Can You Become One? (2026) (https://www.youtube.com/watch?v=Q6rjTQ9OZ_U)
**A GTM engineer replaces the linear "more SDRs = more meetings" model with automation in the middle of the funnel; the target metric is revenue per employee, and the only credential that counts is results shipped for a client.**

- **Mental models / first principles**
  - Old model: each SDR books ~3 meetings/week; scale by hiring SDRs in a pyramid (5–10 SDRs per manager, managers under a director under VP Sales/CRO). It breaks because SDR headcount has diminishing returns (his example: 1 SDR = 5 meetings, 3 SDRs ≈ 10 not 15).
  - Roughly 60% of an SDR's day (who to contact, research, picking a channel the prospect actually uses, writing the message) is automatable. New model: fewer SDRs plus one GTM engineer automating that work.
  - Scope widened with Claude/LLMs beyond outbound to: CRM data ops, content marketing ops, ABM ops, inbound ops. Unifying KPI: revenue per employee.
  - Two emerging specialisations: outbound-focused GTME and RevOps/operations-focused GTME (the best do both).
- **Mechanisms (examples)**
  - CRM data ops: connect Clay or Claude to HubSpot/Salesforce, find top accounts lacking mobile numbers and enrich them; detect job changers and recreate them under their new company (job-change tracking).
  - Content ops: build Claude skills that turn a YouTube video into an X thread or LinkedIn post adapted to each platform.
  - Inbound ops: scoring, enrichment, routing, cutting speed-to-lead.
  - Market: LinkedIn "GTM engineer" job listings mostly six figures; he estimates ~8,000 open roles in 2026 (vs a chart projecting ~1,800–3,000) from his own Clay scrape. (note: self-reported, unverified count.) Many job descriptions are incoherent (e.g. asking 2–5 years' experience in a role that's under two years old; he notes the term dates to ~2024 — note: Yash places it at ~2023).
- **Decisions & trade-offs (monetisation models)**
  - Agency: productise one service (e.g. cold email as a service); retainers ~$3–4k/month, 20–30 clients; pricing models: retainer, pay-per-meeting, setup + pay-per-meeting/lead. Needs people/process skills, thinner margins. Example: an Italian student's ~$100k/month cold-email agency for Italian SMBs.
  - Consulting (his model): embedded operator in mid-market companies; ~$25k pilot or $7–10k/month retainer.
  - Full-time: multiple six figures in US/Canada/London, some ~$500k.
  - Build software/products; or combine (job + side gigs).
- **Rules of thumb**
  - Be selective whom you follow: most self-styled GTM engineers have never produced revenue for a client.
  - Build, don't consume; replicate a public build from scratch, adapt it to your context, ship, and document the journey on LinkedIn to break the "no experience ↔ no clients" loop.
  - Certifications don't move the needle; a first client with measured results does.
  - He claims you don't need to code (note: from Yash and Everett's talks, data engineering — sync races, entity resolution, orchestration — is where real systems break; coding ability is a large advantage at scale).
- **Failure modes**
  - Hiring GTMEs from incoherent job specs; candidates without shipped results.
  - Scaling outbound by headcount alone hits diminishing returns.
  - (Video is partly a pitch for his paid training programme; skip the 90-day money-back claims.)
- **Relevance to Sam**
  - Trameter: frame the Drive Button partner engine around revenue (or partners activated) per employee — one Sam-built GTME system instead of a partnerships team of SDRs. Immediately applicable ops: job-change/ownership-change tracking for blogs (sites sold, editors moving between publishers — follow the editor to the new publication); a Claude skill that repurposes Trameter content across LinkedIn/X/Instagram. Career angle (from memory: Sam's 2027 job hunt targets remote AI-first roles): GTM engineer is a high-paying, fast-growing title that matches his Clay-style data + Claude Code skills; the Drive Button partner pipeline, documented publicly with results, is exactly the "shipped results" portfolio this video says matters. Riselist could be framed as a productised agency (retainer / pay-per-result) per the agency model.
  - Tereka: content-ops skill (one YouTube/blog piece → WhatsApp status, X, LinkedIn variants) is cheap distribution.

## Michael Saruggia — GTM Engineering With Claude Code + Clay.com (FULL GUIDE) (https://www.youtube.com/watch?v=8om-40BjT9M)
**Claude Code complements Clay rather than replacing it: use Clay (or any visual orchestration UI) as the observable data/orchestration layer, and Claude Code for custom scrapers/agents exposed as HTTP endpoints — and only build when it adds client value.**

- **Mental models / first principles**
  - GTME has broadened from outbound to ads, RevOps, inbound, enrichment, CRM cleaning, and (with Claude Code) SEO/content. Clay has repositioned from outbound tool to "GTM infrastructure/orchestration" with new pricing (2026).
  - Build-vs-buy is an opportunity-cost calculation: rebuilding a $10/month SaaS (his example: someone spent ~20 hours cloning Calendly) only makes sense if your time is worth ~$5/hour. Custom code adds maintenance, hosting, security/compliance approval costs, and loses SaaS economies of scale.
  - Clients don't care about tools; outside the AI/GTM bubble nobody knows what Clay or vibe coding is (anecdote: a room of high-earning doctors). They buy solved problems.
- **Mechanisms**
  - Why Clay over pure Claude Code: a visual table shows data flowing row by row, pre-built one-click enrichments, easy inspection — a terminal gives no visibility, so you debug all day. Enterprise integrations (Salesforce) are pre-approved for security.
  - **Pattern A (Clay → custom):** build list in Clay (e.g. find marketing agencies) → call a custom Claude-Code-built scraper/agent (e.g. Google Ads scraper) via Clay's HTTP API column. Deploy path: build locally in Claude Code → push to GitHub → deploy on Railway → expose an HTTP endpoint → call from Clay.
  - **Pattern B (custom → Clay):** a Claude Code scraper (e.g. pulling engagers of your LinkedIn posts via an API) pushes rows into a Clay webhook table for enrichment and routing.
  - Creative play he built: software for sales managers/AEs → an automation applying to many open AE job postings, using the application to pitch the product to hiring sales managers (note: this is ethically dubious and likely violates job-board terms; it spams recruiters — do not copy).
  - His Claude Code internal tools: Google Ads and Facebook Ads scrapers, invoicing, and content repurposing agents (LinkedIn post → X etc.), semi-automated with human edits because fully automated output is mostly poor.
- **Decisions & trade-offs**
  - Exceptions where custom beats Clay: high-volume productised lead-gen/cold-email agencies (~5M emails/month) hitting API rate limits and table-size limits; they run a custom data-ops layer before enrichment and push to Smartlead. Outbound at that scale fits <1% of companies (needs ~100k-account TAMs).
  - Valid reasons to use Claude Code: adds client value, does something Clay can't or does it more efficiently, faster delivery. Invalid: trendiness, saving ~$300/month, learning for its own sake.
  - Move up-market: fewer, larger clients with GTME across many processes pays more than mass outbound.
- **Rules of thumb**
  - Start from the business/customer problem; pick the tool last.
  - Keep a reusable library of deployable scrapers/agents for fast delivery.
  - Semi-automate content; keep a human edit pass.
  - Focus energy on better clients, solving problems, and referrals.
- **Failure modes**
  - Rebuilding commodity SaaS; custom code that breaks and needs maintenance; no observability in terminal pipelines; compliance blocks in large orgs.
  - (note: his "stupid to replace Clay" stance reflects a consultant serving US enterprise clients with budgets; for a Lagos-based builder, Clay credits priced in USD vs naira and the scale of crawling millions of blog pages changes the calculus — at Sam's data volumes, a custom pipeline is one of his listed exceptions.)
- **Relevance to Sam**
  - Trameter: Sam's situation (millions of rows, custom crawling of blog content, 16GB laptop, cost sensitivity) puts him in the "exception" bucket for the bulk crawl/classify step — build that in Python/Claude Code (chunked, concurrent) — but borrow the lesson about observability: put results in a visible table (Postgres + a simple UI, Airtable/NocoDB, Google Sheets, or n8n's execution view) so data flow can be inspected row by row. Use Pattern A/B: deploy blog-analysis endpoints (affiliate-link detector, destination extractor, "Drive Button preview generator") on Railway/Render and call them from n8n or Clay for the top-scored few thousand blogs where paid enrichment (emails, traffic) is worth it. Don't build commodity pieces (email sequencer, scheduling, CRM) — buy them. Pitch publishers in outcomes (bookings/commission per 1,000 pageviews), never in tooling.
  - Tereka: content-repurposing agent with a human edit pass is a low-cost distribution engine.
