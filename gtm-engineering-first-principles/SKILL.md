---
name: gtm-engineering-first-principles
description: GTM engineering playbook from 14 videos (Clay's Tekriwal, Berry and Sheikhnureldin, Saruggia, Sell Better, Wentworth, RevOps, Leischow, Nate Herk). Use for prospect lists, signals, enrichment, CRM, outreach, AI SDRs or partner pipelines, e.g. Drive Button bloggers.
---

# GTM engineering from first principles

This skill turns 14 videos (Clay's GTM engineers, signal-based selling, RevOps, AI outbound and
n8n agent builds) into working judgment for building a go-to-market machine: who to reach, when,
with what, through which channel, and how to know it worked. This file holds the procedure, the
principles, checklists and the Trameter playbook. `references/` (when present) holds detailed
notes for every video, each credited to its teacher.

Use it whenever the work is finding, scoring, reaching or converting customers or partners with
data and automation, even if nobody says "GTM": lists, signals, enrichment, CRM stages, outreach
copy, deliverability, WhatsApp follow-up, Clay vs n8n vs code, "AI SDRs", pipeline metrics.

**How to use it**
1. For a new programme, follow the procedure in section 1 and write the play brief first.
2. Run the relevant checklists (section 3) against the plan, workflow or copy.
3. For depth use `references/` (`INDEX.md` lists every video by line; or `grep -n -i "keyword"
   references/*.md`). Sam builds Trameter's Drive Button, an AI widget that injects bookable trip
   buttons (Viator tours, RateHawk hotels) into travel blog articles: bloggers are partners,
   travellers are customers; he works from Lagos with strong data and Claude Code skills. Lines
   marked "(note: …)" and "Relevance to Sam" parts are helper additions, not the speaker's words.
   If `references/` is missing, clone `Biodun-ml/engineering-skills` (private) for the notes.
4. Explain the *why*, and credit the teacher when you use a specific pattern.
5. Tool names, prices, platform rules and vendor numbers date quickly (several talks are vendor
   pitches). Check current terms before recommending a tool or quoting a cost.

---

## 1. Procedure: build a GTM play

1. **Write strategy and process before touching tools.** One page: ICP, persona, channels,
   stage definitions with written entry/exit rules, handoffs, health and expansion signals. Then
   metrics, then systems, then enablement, then insights. Some of it can be defined in a single
   day. Ask the "dumb new person" question of every step: "always have" is a red flag.
   *(Eddie Reynolds — 5-step RevOps model)*
2. **Ask the "magic wand" question.** If you could appear in front of a prospect at the exact
   moment a condition became true, what would it be? Define the customer by the job or initiative
   they are in now, not a static ICP. Reverse-engineer from closed customers only if they came
   from non-network channels. *(Osman Sheikhnureldin — GTME Framework)*
3. **List the problems the persona owns, then translate the moment into signals.** Don't
   constrain by tool at first. Stack 2+ signals plus profile context into a "why now"
   hypothesis you are ~90% sure is true. *(Osman; Sell Better TRIGGER framework; Leslie Venetz)*
4. **Do it manually once** ("how would I even get this?") before automating a creative signal.
   *(Yash Tekriwal)*
5. **Build two workflows:** a scheduled *discovery* flow (RSS + date-limited searches → cheap
   keyword filter → LLM extracts which organisation → enrich) and a *profiling* flow for a known
   account (stack, recent changes, size). *(Osman)*
6. **Enrich with a waterfall, resolve entities, classify with binary LLM flags.** Query providers
   in sequence, eval each one's accuracy, dedupe across sources, force yes/no ICP flags, refresh
   only volatile fields that matter. *(Everett Berry; Tom Wentworth)*
7. **Write the message as a human skeleton with 2–3 LLM-filled slots**, preview the AI fields on
   real records, ask "did I earn the right to message them?". *(Osman; Alex Leischow)*
8. **Pick channels, then tools.** Buy commodities (CRM, sequencer, scheduler); build only where
   it adds customer value or scale forces it. *(Yash; Michael Saruggia)*
9. **Write the play brief** (below), run it, route engagement signals to distinct follow-ups.
10. **Close the loop.** Tie revenue to the channel, segment and asset that produced it; re-score
    when disqualified leads close; double down on winners. *(Yash; Neighbourhood Co.; Reynolds)*

**Play brief template** (one Notion/Docs page per play, updated as learning arrives — *Wentworth*):
- Segment: ~5 filters (firmographic/technographic) plus exactly one role. *(Venetz)*
- Moment and signals: the magic-wand moment, the stacked signals, the profile data that changes it.
- Hypothesis: "because [signal A + B], [persona] will [pain]" (SMART: show understanding, map the
  facts, acknowledge the cracks, reveal the impact, take action — *Heath, Mixmax*).
- Asset and copy: skeleton, slots, social proof opener, one low-effort CTA.
- Channels and sequence, with suppression rules (a meeting booked anywhere stops every sequence).
- Prediction: reply and meeting rates written before launch *(Yash)*; kill/scale rule; owner; date.

**Cadence.** Ship data, automations and campaigns on roughly a two-week release cycle
*(Everett, Yash)*. Run one or two long "company plays" (~6 months) that everyone rallies behind,
and use them to say no to random ideas *(Wentworth)*. Inside a play, write a monthly thesis per
campaign slice; angles decay within a few quarters, dead tactics can revive *(Yash)*. Commit a
few months; GTME does not show results in one *(Osman)*.

---

## 2. Principles that recur across the teachers

### The role and the machine
- **GTM engineering removes growth constraints with technology instead of headcount or spend.**
  It covers inbound, CRM data, content, CX and support, not only cold outbound. *(Osman; Saruggia)*
- **Run GTM like a product team.** Sellers act as PMs feeding field signal; GTM engineers ship
  experiments. Automation builds in 1–2 days what took weeks, which frees time to measure. *(Yash)*
- **Four layers: data → orchestration → agents → execution.** The goal is a continuously updated
  virtual copy of your market; the CRM is a state machine you must keep accurate. *(Everett Berry)*
- **It is integration engineering.** Glue a fragmented stack into one maintainable system with
  software hygiene: modularity, DRY, single responsibility, proper entity modelling. *(Joe —
  The Workflow Company)*
- **Dog house vs cathedral.** Hack one-off experiments (1,000 emails to test an offer); architect
  evergreen daily automations. Decide which you are building. *(Joe)*
- **Automate the manual, never the important.** Early on, pipe every signup and conversion into a
  channel and read it personally; Yash emailed interesting signup domains by hand within seconds.
  *(Yash)*
- **Be thrifty pre-traction, but get a CRM early** (Sheets, Slack, a tool plan you pause between
  campaigns; startup CRM deals). Trading cash for an agency that validates a channel fast can
  save burn. *(Yash)*
- **Revenue per employee is the north-star KPI.** SDR headcount has diminishing returns (1 SDR ≈ 5
  meetings, 3 SDRs ≈ 10, not 15); roughly 60% of an SDR's day is automatable. *(Saruggia)*

### Lists, signals and timing
- **The list beats the message.** At scale replies are 1–2%; a startup cannot run tens of
  thousands of emails, so target people in-market now. Large brands can afford generic messages;
  startups cannot. *(Osman)*
- **A signal is an event; a trigger is a hypothesis-driven action.** Three people drive onto the
  same car lot for three different reasons. Never send the signal back as the message
  ("congrats on the round" is the most over-used). *(Sell Better — Heath, Venetz)*
- **Stack signals into a story; profile changes the meaning.** New leader + job posts + new tool
  beats "raised a round". The signal says *when*; profiling says *what it means*. Cost-cutting can
  signal distress, not growth. *(Osman)*
- **Proprietary, creative signals win.** Truck counts from satellite images for headcount;
  hospital beds from floor plans; trust-portal brand scoring; scraping subprocessor lists; "100+
  staff but exactly one US hire in 6 months". *(Yash; Osman)*
- **Match the action to awareness stage** (Problem / Option / Vendor aware). A webinar attendee or
  guide download is not buying intent; educate before you send a booking link. Don't convince
  people they have a problem; find people who already know. *(Venetz)*
- **Engagement signals after first contact are where deals are won or lost.** Change the follow-up
  for no-shows, silent opens, pricing-page visits, calendar clicks without booking; pull a lead out
  of automation when first-party signals spike. Restate the original hypothesis instead of "just
  checking in". A real "no" is respected; a reflexive "not now" can reopen on new signals. The
  same raw signal on an existing customer (usage drop, pricing-page visit before renewal) can mean
  3–4 different plays. *(Heath; Venetz; Will)*
- **Strong-signal people outside the ICP are routes, not opportunities.** Put them in a personal,
  no-ask nurture; they become champions who lead you to the buyer. *(Venetz)*
- **Signals feed humans; they are not MQLs.** Aggregate them and give reps an angle; never quote
  surveillance back ("I saw you on our site at 3:42am"). *(Wentworth; Sell Better)*

### Data layer
- **Waterfall providers and eval them.** No vendor covers everything (one gave about half the phone
  numbers for a country set). Merge first-party data. *(Everett)*
- **Entity resolution is mandatory** because each source represents the account differently. Model
  one-to-many and many-to-many relations (people vs companies) correctly from day one. *(Everett;
  Joe)*
- **Refresh by volatility and value.** Pay for freshness only on fields that change and matter
  (headcount, not HQ). Cache and dedupe any enrichment whose answer does not change. *(Everett; Joe)*
- **Build reusable functions with typed inputs/outputs.** Clay function tables (`f.` prefix, I/O
  columns, dedupe on) and n8n sub-workflows behind an orchestrator agent (with a shared log of
  every asset by ID as memory) are the same pattern: fix once, every campaign improves. Worth it at
  3+ campaigns sharing logic; copy-paste for a one-off. *(Joe; Nate Herk)*
- **Use LLMs as binary classifiers** ("digital native?" yes/no) and preview AI fields on real
  records before launch. *(Wentworth; Leischow)*
- **Turn qualitative sales observations into discrete features** and retrain a simple value model
  (Clay's kNN predicts contract value and outputs the top ~25 features, retrained weekly). Data is
  never "done". 25 data points with no "therefore do X" is useless. *(Osman)*

### Orchestration and agents
- **Orchestration is distributed data engineering:** real-time single-record vs daily bulk (100k+
  rows), fan-out, failure handling, per-field refresh. *(Everett)*
- **Expect sync races.** The CRM syncs to the sequencer on its own schedule, so wait/poll until the
  contact appears before enrolling. Use polling loops or callbacks, not fixed sleeps; respect
  platform limits (Clay calls must finish in ~110–120s; n8n parent agents time out). *(Everett;
  Joe; Nate Herk)*
- **One long-running, mostly dormant agent per account**, woken by triggers or a heartbeat, taking
  human feedback. Write agent outputs to separate CRM fields. The human–agent handoff is the
  hardest unsolved problem. Example: a "closed-lost reawaken" agent on a time trigger. *(Everett)*
- **Track job changes.** Re-create contacts who move under their new company; follow the
  champion. *(Saruggia)*
- **Keep pipelines observable.** A visual table showing rows flowing beats a terminal you debug
  all day; expose custom Claude Code scrapers/agents as HTTP endpoints the orchestrator calls
  (Clay → custom, or custom → Clay webhook). *(Saruggia — Claude Code + Clay)*

### Copy and execution
- **Human skeleton + 2–3 LLM slots beats fully AI-written copy;** plug-in AI SDRs have largely not
  delivered, especially for small companies. As volume commoditises, taste and specificity matter
  more. *(Osman)*
- **Message anatomy:** open with social proof (lookalike names best), outcome-based timely value,
  one tight low-effort CTA. First touch asks how they solve it today; proof comes after they
  confirm the problem. *(Venetz; Heath)*
- **Prefer verifiable observations to AI icebreakers.** Generic "love what you're doing" reads as
  spam; LLM-guessed pain points can be wrong and insulting. *(Leischow, with notes)*
- **Channels:** cold email ~0.5–1% replies over ~20M emails (Smartlead data); LinkedIn ~3–4x
  email; cold calls ≈ cold email. Margins are thin, so a wrong automated action is costly.
  *(Everett)*
- **Speed-to-lead:** positive reply → webhook → near-instant follow-up on another channel, with
  consent. Referencing the previous touch makes channels reinforce each other. *(Leischow)*

### Trust and measurement
- **Trust is the moat; distribution is the bottleneck.** Recorded Future's newsroom worked because
  it sat where its domain met public interest, kept editorial independence and hired reporters who
  brought audiences; ~80% of closed-won deals in a quarter had visited it in the prior ~80 days.
  Don't aim to *be* a media company. *(Wentworth)*
- **Define "working" per channel, then measure CAC and payback per channel** so you can double
  down instead of cutting across the board. "Without insights it's not RevOps": reporting shows
  performance, analytics explains why; protect time for it. *(Reynolds; Neighbourhood Co.)*

---

## 3. Checklists

**Before building anything**
- [ ] One-page strategy: ICP, persona, channel, stages with written entry/exit rules. *(Reynolds)*
- [ ] Readiness: target market, process, marketing plan, resources *(Neighbourhood Co.)*; magic-wand
      moment named; persona's problems listed before signals. *(Osman; Sell Better)*
- [ ] Signal done manually once on ~10 accounts. *(Yash)*
- [ ] Decided: dog house (experiment) or cathedral (evergreen). *(Joe)*

**Data and enrichment**
- [ ] Entities modelled (company/domain → people → assets), keyed and deduped.
- [ ] Waterfall order set; per-provider accuracy evaluated on a labelled sample.
- [ ] Static enrichments cached; volatile fields on their own refresh schedule.
- [ ] Binary LLM flags for ICP; AI fields previewed on 20+ real rows.
- [ ] Agent-written fields separate from human and deterministic fields.

**Orchestration**
- [ ] Reusable functions/sub-workflows with typed inputs and outputs.
- [ ] Polling or callbacks for async steps and CRM→sequencer sync; no fixed sleeps.
- [ ] Cross-channel suppression and a global do-not-contact list.
- [ ] Every send and asset logged with an ID; pipeline visible row by row.

**Copy and sequence**
- [ ] ≥2 stacked signals + persona context form the "why now"; signal not parroted.
- [ ] Human skeleton, ≤3 slots, each slot a verifiable observation.
- [ ] Action matches awareness stage; one low-effort CTA.
- [ ] Follow-ups branch on engagement signals; no "just checking in".
- [ ] Predicted reply/meeting rates written down before launch.

**Deliverability, consent and ethics**
- [ ] Cold sends from secondary domains, replies routed back to the main inbox; main domain
      protected. *(Everett)*
- [ ] SPF, DKIM and DMARC aligned on every sending domain; Gmail spam rate under 0.1% and never
      0.3% (Google's own thresholds); RFC 8058 one-click unsubscribe on anything promotional;
      Google/Yahoo (2024) and Microsoft (May 2025) bulk-sender rules met. *(reviewer correction)*
- [ ] LinkedIn automation kept low-volume or manual; it violates LinkedIn's user agreement and risks
      restriction. *(note on Leischow)*
- [ ] No AI voice calls or WhatsApp messages without explicit opt-in (US TCPA/FCC 2024, UK/EU
      PECR/GDPR, Nigeria NDPA 2023 and NCC rules). A positive email reply is not consent to a
      call. *(note on Leischow)*
- [ ] No faked human errors, no surveillance quoted back, no spammy hacks such as fake job
      applications used as pitches. *(notes on Leischow, Saruggia; Sell Better)*

**Measurement**
- [ ] Closed loop: revenue tied to channel, segment, asset and partner; CAC and payback per channel.
- [ ] DQ'd leads tracked; if they close repeatably, re-score. *(Yash)*
- [ ] Monthly insight review with a hypothesis, not just reports.

---

## 4. Failure modes and anti-patterns

- Buying tools first; junk CRM data in AI scoring; stage definitions nobody can recite. *(Reynolds)*
- Leaders abdicating a tool rollout to a junior without power; about half of stacks never deliver
  value and users revert. *(Reynolds)*
- Volume blasting from 20–30 inboxes and LinkedIn accounts burns domains and brand. *(note on Leischow)*
- 80-node Make spaghetti *(Joe)*; rebuilding commodity SaaS (~20 hours to clone Calendly) *(Saruggia)*.
- An overloaded single operator rotating which ball to drop, hiding the bottleneck. Protect one
  priority and let the other lag visibly so it gets resourced. *(Yash)*
- Auto-published AI content at scale; keep a human edit pass. *(Saruggia; note on Nate Herk)*

---

## 5. Where teachers disagree, and how to resolve it

- **AI SDRs vs human craft.** Leischow (selling his own tool) claims ~$3 per meeting and 5–10x
  output vs SDRs at ~$200–600 per meeting. Osman says plug-in AI SDRs largely haven't delivered.
  *Resolve:* automate data, scoring, research and reply triage; keep human-written skeletons,
  human replies and the close. Treat vendor cost figures as marketing; real costs include domains,
  warm-up, data credits and an operator.
- **Clay vs custom code.** Saruggia calls replacing Clay "stupid" for most clients; his exceptions
  are very high volume (~5M emails/month), rate limits and table-size limits. *Resolve:* use Clay
  (or a visible table) for enrichment and orchestration on scored accounts; build custom only for
  bulk crawl/classify at millions of pages or where it adds customer value. Budget is not the
  deciding factor for Sam; scale and observability are.
- **Do you need to code?** Saruggia says no; Yash and Everett show real systems break on sync
  races, entity resolution and orchestration. *Resolve:* coding is a large advantage at scale;
  rare overlap of engineering and GTM skill is the leverage *(Joe)*.
- **Short campaigns vs long plays.** Yash runs monthly theses; Wentworth runs 6-month company
  plays. *Resolve:* the play is long and fixed; the angles inside it are monthly experiments.
- **Make vs n8n, HubSpot vs Attio.** Joe: Make is a fine starter but unmaintainable at size; n8n
  sub-workflows shrink ~80 nodes to ~10. HubSpot wins ~80% of cases on integrations; Attio suits
  engineers willing to build. A spreadsheet is fine early. *(Joe; Yash)*
- **Send as the rep or from secondary domains.** Rep domain is credible but risks reputation;
  secondary domains protect it but need reply routing. Clay does both by segment. *(Everett)*

---

## 6. Applying this to Trameter

**Two linked funnels.** Partners (travel bloggers and publishers) install the Drive Button;
travellers click and book. Close the loop: tie every booking to partner → article → button →
destination → supplier (Viator/RateHawk) so you recruit lookalikes of the segments and article
types that earn. *(Neighbourhood Co., note)* Treat the partner pipeline as an evergreen cathedral
and individual outreach angles as disposable dog houses. *(Joe, note)*

**Write the one-pager first** *(Reynolds, note)*. Persona: solo blogger vs publisher editor.
Stages, each with a written entry/exit rule: identified → enriched → contacted → replied → call →
signed → widget installed → first click → first booking → active monthly. Health signal: no
traffic through the widget for 14 days = at risk. Expansion: new site, new language. Metrics:
cost per activated partner, time to first booking, revenue per partner article, payback. Protect
time for insight work; a team of one is the classic risk case.

**Magic-wand moments for a blogger** *(Osman, note)*: just published a cluster of destination
guides; joined/left an affiliate programme or added a disclosure page; seasonal traffic surge
(pre-summer, Detty December for Nigeria-focused blogs); launched a newsletter, media kit or "work
with me" page; Viator/GetYourGuide links in old posts that are broken or out of stock; ad revenue
falling after AI search. Most bloggers are problem-aware (monetisation decline) but option-unaware
(the Drive Button is new), so lead with education and a preview, not a booking link. *(Sell Better,
note)*

### Playbook: the Drive Button publisher-prospecting machine

1. **Entities** *(Joe, Everett, notes)*: Postgres table keyed by normalised domain: publisher →
   authors → articles → destinations, many-to-many with Trameter destinations and suppliers.
   Contacts (owner/editor), firmographics (traffic, niche, geography, languages), technographics
   (WordPress/Ghost/Substack; affiliate networks such as Viator, GetYourGuide, Booking, Stay22),
   and signals. Resolve the same blog across domains and social handles.
2. **Discovery flow** *(Osman, note)*: scheduled RSS ingest of thousands of travel blogs plus
   date-limited searches → keyword filter → LLM extracts destinations covered. Build this bulk
   crawl/classify step in Python/Claude Code (chunked, concurrent); it is Saruggia's scale
   exception. Keep results in a visible table.
3. **Profiling functions** (cached, typed, one job each — *Joe; Nate Herk*): normalise domain,
   detect CMS, count outbound affiliate links per article and the affiliate mix, detect broken or
   generic Viator/booking links, posting cadence, audience geography, solo vs team, find and verify
   contact, binary flag "active monetising travel blog?" *(Wentworth, note)*. Clean names with
   care for Yoruba and other Nigerian names, honorifics (Chief, Engr, Dr) and diaspora bloggers.
4. **Coverage join:** join each blog's destinations against Trameter's GeoNames-based location
   master and Viator/RateHawk inventory to compute "bookable coverage" per blog. This is the
   proprietary signal, the truck-count equivalent. *(Yash, Osman, notes)*
5. **Enrich the top tier with a waterfall** (Hunter/Apollo/site contact pages/Claude scraping;
   paid enrichment and traffic estimates via Clay on the top-scored few thousand), eval accuracy per
   source. *(Everett; Saruggia, notes)*
6. **Score and segment.** Five filters plus one role *(Venetz, note)*: niche (Africa travel,
   luxury, budget, family), size band, CMS, monetisation stack, language/region, plus solo owner vs
   editor. Start with a hand-weighted score; once partners produce bookings, move to a simple
   kNN value model with top features, and re-score when low-scored blogs convert. *(Osman; Yash)*
7. **Build the asset:** a `render_button_preview(blog_url, article_url)` endpoint that shows the
   blogger's own article with Drive Buttons injected, plus an earnings estimate (naira for Nigerian
   bloggers): the "stalker doc" pattern applied to the product; beats any icebreaker. An HTTP
   endpoint called from n8n or Clay. *(Yash; Saruggia; Nate Herk; Leischow, notes)*
8. **Copy: skeleton + slots.** "Your [N] posts on [city] link to [generic search/competitor];
   here's what [article] looks like with bookable buttons." Slots are verifiable observations
   (`observation`, `estimated_gain`), never guessed pain. Open with lookalike partner proof once you
   have it; pitch outcomes (bookings or commission per 1,000 pageviews), never tooling.
   *(Osman; Leischow; Saruggia, notes)*
9. **Sequence by where bloggers live:** email from secondary domains (never trameter's main
   domain), replies routed to one inbox; manual Instagram/X DMs; LinkedIn only for publisher
   editors (weak for solo bloggers), kept manual. For Nigerian/African bloggers, check WhatsApp
   numbers on contact pages and Instagram bios; send WhatsApp only with consent, via WhatsApp
   Business API templates; no cold AI calls. Expect ~1% cold-email replies, so lean on DMs, warm
   intros and communities. *(Everett; Leischow, notes)*
10. **Speed-to-lead:** positive reply → webhook → instant follow-up with the personalised preview;
    an autoresponder with a knowledge base (commission rates, naira/USD payout method, install
    steps) that notifies a human on every reply. *(Leischow, note)*
11. **Partner agent:** one dormant agent per partner, woken by events (install, zero clicks after
    14 days, new article) to nudge; outputs to separate fields; a human reviews. Add a
    "not-now reawaken" trigger (90 days, or a new destination cluster) and follow editors who move
    to another publication. *(Everett; Venetz; Saruggia, notes)*
12. **Attribution plumbing** *(reviewer addition)*: log every button click server-side with a
    click ID passed in the supplier's campaign/sub-ID field; reconcile daily against Viator and
    RateHawk booking reports; credit a partner on completed travel, not on booking, because
    commissions follow cancellations. Third-party cookies are unreliable in Safari and Firefox.
13. **Gong channel:** post every widget install, partner signup and first booking to a
    Slack/WhatsApp channel and read them personally at first. *(Yash, note)*

**Depth beats volume.** The universe is finite (thousands of quality travel blogs, hundreds
Africa-focused) and bloggers talk (Travel Bloggers Africa, TBEX, Facebook groups); each is a
long-term partner, so never blast *(note on Leischow)*. Run one 6-month company play, e.g.
"Africa-focused travel blogs, 100 partners", on one page *(Wentworth, note)*.

**Trust engine** *(Wentworth, note)*: an African travel newsroom (visa changes, new routes, Detty
December) is a real public-interest intersection; bloggers cite it and it demos the Drive Button
live. **Travellers:** segment by market (Nigerian outbound, diaspora, inbound to Africa); nurture
on WhatsApp with opt-in *(Neighbourhood Co., note)*. A Telegram/WhatsApp-driven partner desk
(`write_partner_pitch`, `lookup_partner`) lets Sam run it from his phone *(Nate Herk, note)*.

### Tereka (secondary)

Don't cold-outbound consumers. Magic moment = salary day, January budgeting, a new job; reach it
via content and Nigerian finance creators (scored with the same functions). App-store visits,
template downloads and WhatsApp joins are option-aware: nurture, don't push sign-up. Read every
signup personally early; webhook → instant WhatsApp reply for waitlist joins. Close the loop from
channel to retained weekly users before buying analytics; a money-news explainer builds trust.
*(Osman, Sell Better, Yash, Leischow, Reynolds, Neighbourhood Co., Wentworth — all via notes)*

**Riselist:** a productised agency (retainer, pay-per-result) *(Saruggia)*. **YouTube:** a
content-repurposing agent with a human edit pass is cheap distribution *(Saruggia; Nate Herk)*.

---

## 7. Not covered by the sources, but know this (reviewer additions, late 2026)

None of this comes from the videos. Verify current terms before relying on it.
- **Mailbox rules now bite.** Since Nov 2025 Gmail rejects (4.7.x/5.7.x) non-compliant mail;
  Outlook.com enforces SPF/DKIM/DMARC for 5,000+/day senders since May 2025. Cold email rarely
  counts as "bulk", but the spam-rate ceiling still decides inbox placement. Run small volumes per
  inbox (tens a day), warm new domains for weeks, watch Postmaster Tools, verify addresses first.
- **Solo bloggers are often consumers in law.** UK PECR treats sole traders as individuals, so
  cold marketing email to them needs consent; Germany and some EU states demand prior consent even
  B2B; GDPR needs a documented legitimate-interest test for scraped contacts; Nigeria's NDPA 2023
  plus the NDPC's GAID 2025 apply to Nigerian bloggers; US CAN-SPAM needs opt-out and an address.
  Segment sequences by jurisdiction and log the lawful basis per contact.
- **DMs do not automate legally.** Instagram's messaging API only lets a business reply within 24
  hours of a user messaging first; cold IG/X/LinkedIn DMs stay manual. Unofficial automators
  breach terms and get accounts restricted.
- **WhatsApp costs per message since 1 July 2025.** Marketing templates are always billed;
  replies and utility templates inside the 24-hour service window are free; chats started from a
  Click-to-WhatsApp ad get a 72-hour free window. Opt-in is required by WhatsApp's own policy.
- **AI search is shrinking blog clicks.** Pew (July 2025) found users clicked a result on ~8% of
  Google visits with an AI summary vs ~15% without; AI Mode is in most English markets; Booking.com
  and Expedia have had apps in ChatGPT since Oct 2025. For bloggers this is the pain (fewer visits, so each must earn
  more); for Trameter's traveller funnel, track AI-assistant referrals and be citable.
- **Know the incumbents a blogger compares you with:** Stay22, Travelpayouts, native Viator,
  GetYourGuide and Booking.com affiliate widgets, plus ad networks (Mediavine, Raptive). Pitch
  measured lift over what is already on the page, and offer a holdout test (buttons on half the
  articles) to prove it. Disclosure rules (FTC, UK ASA/CAP, Nigeria's ARCON) mean the button
  needs a visible affiliate label.
- **Inbound beats outbound for a widget:** a WordPress.org plugin, Ghost/Substack-friendly embed,
  and a self-serve signup with instant preview turn the partner funnel product-led; outbound then
  targets only top-scored blogs. Payouts that suit Nigerian partners (naira or USD) are part of
  the offer.
- **Tooling moves fast.** Clay repriced in 2025–26; CRMs and n8n now ship AI agents and MCP
  connectors. Treat AI-SDR case studies as marketing and ask for references.

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Airbnb — Craigslist cross-posting (written up 2012).** Hosts were on Craigslist, which had no
API. Airbnb built a bot that filled Craigslist's posting form and handed the host a unique URL to
publish, with tracked links back to Airbnb. Andrew Chen called it non-trivial integration
engineering into a huge, low-competition channel. **Lesson:** go where the partner already works
and remove their effort; for Trameter, a one-click install into the CMS bloggers already use.
Source: [Growth Hacker is the new VP Marketing](https://andrewchen.com/how-to-be-a-growth-hacker-an-airbnbcraigslist-case-study/)

**Airbnb — contractor outreach to Craigslist posters (2009–11).** A rival founder posted dummy
Craigslist rentals that said no commercial contact, then received pitches from people working for
Airbnb. Airbnb blamed "aggressive" remote sales contractors, said it forbade the tactic and that
only 2.9% of listings came from sales. **Lesson:** you own what your contractors and agents send;
write the outreach rules (section 3) into every contract and automation, including Riselist's.
Source: [Fortune, 7 June 2011](https://fortune.com/2011/06/07/1-billion-1-br-amazing-startup-slight-history-of-spam-problem/)

**Booking.com — cutting small affiliates (2025).** Booking.com ended direct affiliate deals with
smaller partners (Travel Massive estimated thousands), mostly travel bloggers and creators, on 30
days' notice, citing cost, efficiency and fraud, and pointed them to networks such as CJ and Awin.
**Lesson:** bloggers have just felt single-supplier risk; pitch the Drive Button as multi-supplier
(Viator plus RateHawk) with "your links keep working" in the offer, and watch Trameter's own
supplier risk. Source: [Skift, 30 May 2025](https://skift.com/2025/05/30/why-booking-com-cut-thousands-of-affiliate-partners-and-what-comes-next/)

**Stay22 — script-based link conversion for a travel blog (2023).** Passport and Stamps added one
header script that turned existing accommodation links into Stay22 deep links; the vendor
reports conversion rising from 0.6% to 6.7% within eight months and monthly revenue up 25%.
**Lesson:** the competitor's pitch is "one line of code, measured lift on your own links", so the
Drive Button preview must show a number on the blogger's own page; treat vendor case numbers as
marketing. Source: [Stay22 case study](https://stay22.com/case-studies/passportandstamps)

**HubSpot — Website Grader as the outreach asset (2007–10).** A free tool scored any site's
marketing from 0 to 100 with advice and competitor comparison; it analysed over 2 million URLs
and fed traffic, links and leads to HubSpot's sales team. **Lesson:** a free, personalised
diagnostic of the prospect's own asset is the strongest asset; ship `render_button_preview` as a
public "how much could this article earn?" grader, not only as an outbound attachment.
Source: [HubSpot blog](https://www.hubspot.com/blog/bid/5539/website-grader-analyzes-over-2-million-sites)

**Safaricom M-Pesa — building a partner network via aggregators (2007–09).** Launched March 2007
with 300 agents drawn from airtime retailers; Safaricom signed large retailers as master agents
so one contract covered many outlets. By May 2008 it had almost 3,000 agents and 2.7 million
users; break-even took about two years. **Lesson:** recruit partners through aggregators, not one
by one; for Trameter, sign blogger networks, travel-creator collectives and publisher groups so
one deal brings many sites. Source: [GSMA M-PESA case study](https://www.gsma.com/mobilefordevelopment/wp-content/uploads/2012/06/mpesa_case_study9983.pdf)

**11x — AI SDR claims that did not hold (2025).** TechCrunch reported 11x showed ZoomInfo and
Airtable as customers after short trials; ZoomInfo threatened legal action. Ex-staff alleged
contracts with three-month break clauses were counted as full-year ARR. **Lesson:** measure AI
outbound on retained revenue, not booked meetings or trials, and never claim a partner logo
without written permission. Source: [TechCrunch, 24 Mar 2025](https://techcrunch.com/2025/03/24/a16z-and-benchmark-backed-11x-has-been-claiming-customers-it-doesnt-have)

**Proxycurl — an enrichment source shut down (2025).** LinkedIn sued the LinkedIn-data API
provider; it shut down in July 2025, and the settlement required it to delete LinkedIn data
obtained without authorisation; tools that relied on it had to find replacements. **Lesson:** waterfall your
providers (section 2) and avoid sources that depend on scraping a platform against its terms;
Trameter's own crawl of public blog pages is the safer core.
Source: [Social Media Today, 28 Jul 2025](https://www.socialmediatoday.com/news/linkedin-wins-legal-case-data-scrapers-proxycurl/756101/)

## 8. Where to look in `references/`

| Need | File (see INDEX.md) |
|---|---|
| GTME role and org design (Yash), four technical layers (Everett), magic wand, signal stacking, discovery/profiling flows, skeleton + slots, kNN scoring (Osman), GTME career and monetisation, Claude Code + Clay build-vs-buy (Saruggia ×2) | `gtme-a-tekriwal-berry-sheikhnureldin-saruggia.md` |
| Function tables, Make vs n8n, HubSpot vs Attio (Joe), signals vs triggers, awareness stages, SMART/TRIGGER, list filters (Sell Better), company plays, newsroom, binary classifiers (Wentworth), 5-step RevOps (Reynolds), RevOps basics (Neighbourhood Co.), AI outbound agent and AI vs SDR economics (Leischow ×2), n8n orchestrator marketing team (Nate Herk) | `gtme-b-joe-better-point-time-co-leischow.md` |
