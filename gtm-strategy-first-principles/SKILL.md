---
name: gtm-strategy-first-principles
description: Go-to-market playbook from 14 talks (Moore, Elena Verna, Jeanne DeWitt Grosser, Jeff Jordan, Johari, Rothenberg, Skok, YC's Mañalac, Poyar). Use for any launch, ICP, beachhead, PLG vs sales, marketplace cold start, free tool, pricing or funnel plan, e.g. Trameter's Drive Button or Tereka.
---

# Go-to-market strategy from first principles

This skill turns 14 talks and podcast episodes into working judgment for choosing and running a go-to-market: who to
sell to first, which motion to use, how to launch, how to cold-start a two-sided product, how to price at launch and
how to measure every step. This file holds the procedure, the principles the teachers keep coming back to, and
checklists. `references/` (when present) holds detailed notes for every video, each credited to its teacher.

Use it whenever someone asks "how do we get customers?", even without saying "GTM": picking a first market, writing
a one-liner, planning a launch, deciding freemium vs trial vs free tool, when to hire sales, how to recruit
publishers or suppliers, why a funnel is leaking, or how to use AI agents in sales and marketing.

**How to use it**
1. Default context is Trameter: run section 7 (two-sided version) for anything about the Drive Button, publishers
   or travellers; use section 1 for any other new product, market or major feature; section 8 for Tereka.
   Section 9 holds current platform facts the videos predate; check it before recommending a channel.
2. Run the relevant checklists (section 4) against a plan, a landing page or a funnel.
3. For depth, `references/INDEX.md` lists every video with its line number, or `grep -n -i "keyword"
   references/*.md` (if missing, clone `Biodun-ml/engineering-skills`, folder `gtm-strategy-first-principles/`).
   "Relevance to Sam" notes and lines marked "(note: …)" or "(reviewer)" are helper additions, not the speaker's
   words; where a note corrects a dated claim, follow the note. Sam's context: Trameter (travel booking with Viator
   and RateHawk supply; the Drive Button injects bookable trip buttons into travel blogs) and Tereka (free money
   planner for Nigerians).
4. Explain the *why* and credit the teacher. Survey numbers and channel claims date fast; treat them as directional.
5. Pair with sibling skills: `startup-product-`, `growth-analytics-`, `partnerships-affiliate-` and
   `travel-marketing-first-principles`.

---

## 1. GTM plan for a new product or market

1. **Write the GTM thesis in three lines:** who exactly, the urgent and important problem, and a one-sentence value
   proposition that says why it is ~10x better. A ~10x gain/pain ratio is needed to beat the customer's default of
   doing nothing. *(TK Kader; Michael Skok)*
2. **Pick the beachhead.** One geography, one industry/type, one profession, one compelling reason to buy (a pain
   getting worse that forces action). Define it by a shared need: two customers should agree they have the same
   need, because that is what makes them refer each other. You should be able to name the top ~20 prospects. Big
   enough to matter, small enough to lead; aim for 30–50% share of it in ~2 years. *(Geoffrey Moore; Skok)*
3. **Layer TAM → ICP → persona and size each layer.** ICP in about three attributes (more is too fine to staff).
   Start from five 30-minute customer interviews, transcribed and synthesised with an LLM in customers' own words;
   with no customers, mine communities and treat any LLM-generated persona as a hypothesis. *(Denhoff & Frost;
   Grosser citing Lenny)*
4. **Choose the motion per question, not one label.** Verna's 3x3: acquisition, retention and monetisation can each
   be product-, marketing- or sales-led. Decide each one, and write down the acquire/activate/monetise/retain
   strategy so the whole team can state it. *(Elena Verna)*
5. **Write two lines of copy:** a jargon-free one-liner (what, for whom, which problem) and a positioning statement
   that would break if a competitor read it. *(Kat Mañalac; Skok/Lorion)*
6. **List every reason a ready buyer still wouldn't click "buy"** (trust, ROI, stakeholders, fear of looking stupid,
   peer proof, integration effort). Design one funnel step to answer each, and define the next step after every step
   so the prospect never stalls. *(David Skok)*
7. **Decide what is free.** Freemium, trial, free adjacent tool or cheap bottoms-up entry (see section 2, Pricing).
   Budget AI-heavy free usage as acquisition spend on purpose. *(Kyle Poyar; Verna)*
8. **Run build and GTM as parallel threads from the first commit.** Stage gate 1: 10 paying (or otherwise committed)
   customers from people who already trust you. Do not scale before it; if you can't hit it, reset the thesis.
   *(Kader)*
9. **Launch small and often** (silent landing page → friends and family → ~200 prospect conversations → communities
   you belong to). Treat each launch as a message and channel test. *(Mañalac)*
10. **Find the pattern in the first ~10 wins** (who valued it most, which message converted), lock the ICP and
    messaging, then run a scheduled weekly "Broadway show" of sales and marketing activity aimed at that ICP. Target
    consistency (e.g. one new customer a week) before scale. *(Kader)*
11. **Instrument every step (ROME).** Volume, step conversion, overall conversion and CAC, split by lead source;
    reverse-engineer targets (at 10% lead→customer, 10 customers need 100 leads). Allow a full sales cycle before
    judging a channel. *(Skok)*
12. **Scale with a dual flank:** first capture the small in-market share (~3%, a heuristic) with intent channels,
    then educate the unaware majority. Expand only to adjacent segments: same customer/new use case, or same use
    case/new customer. *(Kader; Moore)*
13. **Diagnose before you hire or spend (DATE):** Diagnose where the funnel breaks, Analyse competitors for gaps,
    Take a different path, Experiment and kill losers. Rerun the diagnosis every 3–6 months when growing fast.
    *(Krithika Shankarraman)*

---

## 2. Principles that recur across the teachers

### Who to sell to first
- **Pragmatists copy peers.** Visionaries buy alone; pragmatists need 3–6 reputable peers in their segment first. A
  famous marquee customer makes the story; peers in one segment make the business. Pragmatists never say no, they
  just never say yes: treat "interesting, come back" as no. *(Moore; Grosser — "maybe kills you")*
- **Segment by observable attributes that predict revenue and wins** (size x growth potential, then overlays like
  business model or traffic). Segmentation is a company concept that should shape what gets built. *(Grosser)*
- **Lead with symptoms, then diagnose; never demo first.** Problem-led lead gen ("do you have these five symptoms of
  X?") self-qualifies; the first call opens with the problem peers in their segment have, and you take notes.
  Validate a beachhead cheaply: a ~3-month modest campaign to land two more deals with the same pattern. *(Moore)*
- **Don't outsource first contact** to affiliates or partners before you've lived the adoption pain. *(Skok)*

### Motion choice and layering
- **Distribution beats product quality alone.** A merely okay product with great distribution wins; build loops
  (each user's action produces the next user) rather than funnels. *(Verna — Dropbox sharing loop ~60% of
  acquisition)*
- **Product-led retention comes before product-led acquisition.** No activation and habit, no viral or referral
  engine. One-to-many (collaborative) products suit product-led acquisition; single-player products should lean on
  marketing or sales for acquisition. *(Verna)*
- **Layer motions, never switch.** Add sales on top of PLG (or PLG on top of sales) while protecting what got you
  here. PLG has a ceiling: self-serve tops out around $10k/yr, so a human must bridge the escalator from individual
  → team → enterprise problem, and outbound takes long to build, so start before growth stalls. *(Verna; Grosser)*
- **PLG cannot cross a chasm.** Freemium suits low-risk Main Street adoption; crossing needs telemetry plus outreach
  to find a compelling reason to buy. Moore's model is for B2B, not consumer apps. *(Moore)*
- **Hire sales only after organic pull** (people asking to buy for their whole company), and the first seller around
  ~$1M ARR once the ICP can be written down. Hire growth only after ~6–12 months of observed retention; founders
  design the first growth model. *(Verna; Grosser)*

### Product-led sales signals
- **Qualify accounts on usage before any human reaches out.** Strongest signals: number of users in the account (~7
  is a common threshold; if you do one thing, rank by user count), a volume threshold, a velocity jump, and
  behavioural tells (new admin, terms/privacy page visits). Webinar views are weak. Never dump every signup on
  sales. *(Verna)*
- **Three lead types, three playbooks:** usage + buyer, usage without a buyer (~90% of PLS: marketing must find and
  attach one), buyer without usage. Start by hand in sheets, then simple models, tooling last. *(Verna)*
- **Monetisation awareness is the biggest conversion lever.** She estimates ~75% of freemium users don't know what
  you sell; show paid value at least three times ("rule of three") and track pricing-page views per activated
  account. *(Verna)*

### Marketplaces and two-sided products
- **Sell the removal of friction to both sides; both sides are customers.** You aren't a marketplace until both
  sides have scaled liquidity; before that, sell a single-player value proposition and avoid commitments (especially
  pricing) for a platform future you don't have. *(Ramesh Johari)*
- **Start with supply.** Sending demand into thin inventory loses those first visits forever. *(Brian Rothenberg)*
  Counterpoint: demand is the more strategic side, because suppliers go where demand is. *(Jeff Jordan)* See section
  6.
- **Come for the tool, stay for the network (Trojan horse).** Give suppliers a tool useful with zero demand,
  monetise per transaction, then layer demand (OpenTable reservation software, Eventbrite ticketing for ~8 years
  before attendee discovery). *(Jordan; Rothenberg)*
- **Fragmented, hard-to-aggregate supply is the moat.** If the supply list is easy to download, it is easy to lose;
  concentrated suppliers hold power (Fandango vs OpenTable). Suppliers pay for incremental customers, not for
  digitising their regulars. *(Jordan; Rothenberg)*
- **Seed with prestige, then work down; tipping is roughly 10% of a market's target supply.** *(Jordan — OpenTable)*
- **Do things that don't scale on supply.** Crawl plus human outreach (Thumbtack's ~300-person team) beat pure
  automation. Embed your brand in suppliers' surfaces (widgets, badges, vanity tiers). *(Rothenberg)*
- **Measure satisfaction per side, never blended;** use the happy side's goodwill to fix the constrained side, and
  accept backlash if it fixes core demand pain (TaskRabbit). Most changes create winners and losers; decide which
  matter more. *(Rothenberg; Johari)* If you add ratings or badges, shrink newcomers toward a prior: plain
  averages kill new supply (one early negative on eBay cut expected revenue ~8%). *(Johari)*
- **Pick monetisation you won't regret at scale.** Flat take rates invite disintermediation once trust exists
  (oDesk, Thumbtack); fee creep breaks the social contract (eBay). Keep adding ongoing value that justifies the cut.
  *(Johari; Jordan)*

### Launch
- **Launch early and repeatedly.** Most launches are ignored; the danger is launching late (Airbnb launched three
  times). Big-bang launches give a spike then a flat line, and lifetime deals bring low-intent complainers ((note) in AI
  products, a permanent cost line); save any big launch for when you have case studies. *(Mañalac; Kader)*
- **Launch in communities you genuinely belong to, in their tone;** skip press early; onboard waitlists fast
  *(Mañalac)*. A launch isn't done until customers know and use it *(Shankarraman)*. (note: by 2026 communities are
  more hostile to promo; founder short video and AI answer engines matter more.)

### Integrated GTM in the AI era
- **GTM is every function that touches a customer or earns a dollar;** run it as one designed buying journey. When
  products converge, the buying experience differentiates: give value at every touchpoint (benchmarks, opinionated
  blueprints), since lost prospects return 3–5 years later. *(Grosser)*
- **People mostly buy to avoid risk or pain (~80/20).** Upside pitches work on founders. *(Grosser)*
- **Automate legible workflows with agents, human in the loop.** A GTM engineer shadows the top performer and
  encodes the workflow; the agent qualifies, researches and drafts; a human sends. Order: inbound → low-end outbound
  → install-base expansion → deep enterprise last. Vercel: 10 SDRs → 1 human plus agent, ~6 weeks to build, ~$1k/yr
  to run, conversion flat. Only a documented playbook can be automated. *(Grosser)*
- **Mine raw interactions for why deals were really lost;** reps' "price" is often wrong. Treat selling gaps as bugs
  and patch them in weekly sprints. *(Grosser; Skok — "price is the weakest excuse")*
- **AI is draining search and social traffic** (G2 lost roughly 80–90% of SEO-driven acquisition; platforms suppress
  links). Get embedded in other people's content and platforms; take any integration offered, early. *(Verna)* Owned
  assets compound *(Halligan)*, but (note) in 2026 that means email/WhatsApp lists, communities, original data and
  tools, not SEO.
- **Founder/employee social posts and creators are cheap, high-leverage channels,** for B2B as well as B2C. Brand is
  felt through the product: fix "unlovable" moments immediately. *(Verna)*

### Free tools, pricing and packaging
- **Free tools beat giving away the core product.** HubSpot Website Grader (4M+ sites, typical score ~50–55) creates
  a trigger, proves expertise and spreads; "engineering as marketing". Lead outreach with a free insight about the
  prospect's own situation (peer benchmarks, audits). *(Poyar; David Skok; Grosser)*
- **Freemium is a tactic, not a default.** It needs a massive market, value that grows with use, a clear paid
  upgrade, low cost to serve and ideally virality; free-to-paid is ~1–5% (trials ~10–15%). Limit free by usage, not
  time: free whatever drives virality, the aha moment or habit; gate what adds friction. *(Poyar; Verna)*
- **AI inference costs break freemium margins** (80–90% down to ~30%); budget free usage as CAC. *(Verna)*
- **Price as a product:** align the price metric with where value and cost occur, assign an owner, kill defaults
  that aren't strategy, and test often; in Poyar's survey only ~2% of pricing changes hurt growth. *(Grosser;
  Poyar)* (note: Poyar's numbers are pre-AI.)
- **Don't discount to cross a chasm;** it doesn't reduce a pragmatist's risk. Value-price and guarantee commitment
  to the problem. Cheaper is a race to the bottom as AI costs fall. *(Moore; Shankarraman)*

### Measuring and messaging
- **Create use-case epiphanies;** awareness is rarely the only gap (ChatGPT). Turn top support questions into pages,
  use customers' own words, and rank for the alternative the buyer is weighing, including DIY (Stripe's "reverse
  RFP"). *(Shankarraman)*
- **Buyers buy on emotion and justify with fact.** Customer first, you last, customer brands as proof. *(Jamus
  Driscoll in Skok's panel)*
- **Vanity vs real metrics:** clicks and impressions vs signups, pipeline, revenue. *(Shankarraman)* Read revenue
  cohorts and whether newer cohorts beat older ones. *(Jordan — Instacart survivors spent 3–4x more)*
- **Avoid paid-acquisition dependence; assume CAC only rises.** LTV:CAC 20:1 is comfortable, 4:1 worrying, 2:1 a
  problem. Ring-fence an experimental channel budget. *(Jordan)*
- **Judge promotions and ranking by causal uplift in experiments,** not prediction accuracy or LTV; reward learning,
  not just wins. *(Johari)*

---

## 3. Briefs, tests and metrics to produce

- **Briefs:** GTM thesis; beachhead card (geo, type, profession, compelling reason, top 20 names, size); one **play
  card** per segment (actor, what keeps them up at night, core message, edge vs next-best alternative, then demand,
  partner and product tactics) *(Kader; Moore; Skok — Spotfire)*; a persona LLM project that QAs every email and
  page, re-grounded with fresh interviews *(Denhoff & Frost)*. Review at 20% (goal, audience, approach) and 80%
  (near-final), never 99% *(Shankarraman)*.
- **Tests:** each launch is a message and channel test; run bigger, riskier, shorter tests; holdouts for promotions
  *(Mañalac; Johari)*.
- **Metrics:** per-step volume and conversion by source, CAC, LTV:CAC, activation rate, PQA rate (PQA teams / active
  ICP teams), pricing-page views per activated account, revenue cohorts, per-side NPS.

---

## 4. Checklists

**Beachhead and ICP**
- [ ] One geography, type, profession and compelling reason to buy; shared need; top ~20 nameable; sized.
- [ ] ICP in ~3 attributes from real interviews; path to 30–50% share; next two adjacent segments named.

**Motion and pricing**
- [ ] Acquire / activate / monetise / retain each assigned a motion; retention proven before viral acquisition.
- [ ] Free line drawn by Verna's checklist (usage limits, not time); freemium passes Poyar's five tests, or a free
      tool / bottoms-up entry is used instead.
- [ ] Free AI usage budgeted as CAC; pricing owner and test plan; take rate checked for disintermediation.

**Launch**
- [ ] Landing page with name, one-liner, contact and call to action exists now; one-liner passes the stranger test.
- [ ] 10 committed customers from the trusted network before scaling.
- [ ] Community-by-community launch list in each community's tone; relaunch plan per feature; own list growing.

**Funnel**
- [ ] "Why wouldn't a ready buyer click?" list written; one step answers each; next step defined after every touch.
- [ ] Step conversion and CAC tracked by source; targets reverse-engineered.
- [ ] Usage-based qualification before human outreach; lost deals reviewed from raw interactions.

**Marketplace / two-sided**
- [ ] Single-player value works with zero demand; constrained side identified; density before demand campaigns.
- [ ] Prestige seeding list; ~10% tipping target; brand on every supplier surface; per-side NPS and cohorts.

---

## 5. Failure modes and anti-patterns

- "Our beachhead is everyone" or "the Fortune 500" (inside-out, not a segment). *(Moore)*
- Ten selling points instead of one promise; positioning that fits any competitor. *(Skok)*
- Big-bang launch after months of polish; chasing press; sitting on a waitlist. *(Kader; Mañalac)*
- Lingering on friends-and-family praise; "one more feature" loops without asking for money. *(Kader)*
- The PLG-to-enterprise death spiral: first big deal → swap growth headcount for enterprise reps → enterprise-only
  roadmap → user growth stalls → pipeline dries up. Verna says ~80% of companies do some version. *(Verna)*
- Treating a 10-minute-old signup as an MQL and asking about budget. *(Verna)*
- Hiring demand gen to fix a leaky bottom funnel; judging channels on clicks. *(Shankarraman)*
- Sending demand into thin supply; automating supply outreach that humans would win. *(Rothenberg)*
- An agent modelled on a junior rep's judgement; buying 20 point tools instead of building on your own workflow.
  *(Grosser)*
- Building on borrowed data or platforms that can cut you off (Salesforce cut Glean's Slack access). *(Verna)*
- Launching a net-new tool without checking users want it vs an integration into their existing stack (Stripe
  Relay). *(Shankarraman)*

---

## 6. Where teachers disagree and how to resolve it

- **Supply first (Rothenberg) vs demand is more strategic (Jordan).** Start with whichever side is harder to
  assemble and can be won with a standalone tool; demand decides who keeps supply later. If supply arrives liquid
  via APIs, the hard side is elsewhere (see section 7).
- **Inbound first (Halligan) vs hybrid (Skok) vs outreach-led insight (Grosser).** For an unknown brand, lead with
  something useful (free tool, audit, benchmark) delivered by outreach; cold generic outbound from an unknown brand
  is wasted, and AI-written outbound has made it worse (note in Verna's PLS section).
- **PLG first (Grosser, Verna) vs PLG can't cross a chasm (Moore).** Use self-serve to land and learn; use human,
  problem-led selling to win the beachhead's pragmatists and bigger deals. Both agree: every PLG company eventually
  builds sales.
- **Freemium (Verna: free is strategic) vs caution (Poyar: freemium is a tactic; Verna: AI costs).** Free what
  drives loops and the aha moment; meter what costs compute.
- **Press and big launches.** Mañalac and Kader say skip early; Rothenberg's TaskRabbit shows a timely narrative can
  pull supply. Use narrative timing, but don't plan on press.

---

## 7. Applying this to Trameter (two-sided GTM)

**Map the sides.** Tour and hotel inventory arrives liquid from Viator and RateHawk, so the hard side is the
fragmented publisher network and, behind it, traveller demand. Publishers are customers, not a channel. The Drive
Button is the Trojan horse: it removes a friction publishers feel today (monetising content without hand-built
affiliate links) with zero Trameter traffic, and earns per booking, like Eventbrite's and OpenTable's widgets. Sell
that, not "the marketplace"; layer a traveller-facing destination once enough pages carry buttons. *(Johari;
Rothenberg; Jordan)*

**Two-sided GTM plan (run as three threads: build, publisher GTM, traveller GTM)** *(Kader)*
1. **Publisher beachhead.** One geography + one publisher type + one pain, e.g. independent Nigeria/West Africa
   travel bloggers whose display-ad and generic affiliate income is weak, where Viator/RateHawk inventory covers
   their destinations well. Size it; name the top 20; target 30–50% of its active blogs. Land one recognisable
   travel media brand separately as the marquee story. *(Moore)* (reviewer) Check the "compelling reason to buy"
   against 2024–26 reality: many independent travel blogs lost most Google traffic to core updates and AI
   Overviews, and Booking.com dropped thousands of small creator affiliates in mid-2025. So include creators whose
   audience lives in newsletters, YouTube, TikTok and Instagram, not only blogs with search traffic, and pitch
   displaced affiliates first: their pain is getting worse right now.
2. **Two ICP stacks.** Publisher ICP in ~3 attributes (traffic band, content type such as guides vs itineraries vs
   reviews, region); personas = solo blogger-owner (income), travel-site editor (reader experience), network manager
   (ops simplicity). Travellers by trip type and origin (diaspora visiting Lagos, Nigerian outbound leisure, global
   guide reader). Load five blogger interviews into a persona project that QAs all outreach. *(Denhoff & Frost)*
3. **Two one-liners.** Publisher: "Trameter adds bookable tour and hotel buttons to your travel blog posts
   automatically, and you earn commission on every booking." Traveller: "Book the tours and hotels you read about,
   right inside the article." Never "AI-powered travel discovery platform". *(Mañalac)* Customer-first framing:
   "Your stories already inspire trips. We make them bookable." *(Driscoll formula)*
4. **Motion per question (3x3).** Publisher acquisition: product-led (self-serve install) plus human outreach;
   publisher monetisation: sales-led for multi-writer sites and media groups; traveller acquisition: product-led
   through partner content. *(Verna)*
5. **Free tool as the top of the funnel.** A "Travel Blog Monetisation Grader": paste a URL, get a score for posts
   with bookable intent, dead affiliate links and estimated missed commission versus peers. The score is the
   trigger; the scan proves expertise; it builds the lead list. *(Poyar; David Skok; Grosser)*
6. **Crawl plus human outreach.** Crawl travel blogs into a "publisher universe" table (traffic, destinations,
   language, CMS, affiliate programmes used), pre-generate their own article with buttons injected, and have a human
   invite them to claim it by WhatsApp or email. Lead with the loss ("these 40 posts are leaking bookings"), not
   upside. *(Rothenberg; Grosser — Project Rosalind; 80/20 risk)*
7. **Seed with prestige.** Start with the most respected blogs in the niche; expect tipping near ~10% of its active
   publishers. *(Jordan)*
8. **Gate 1:** 10 bloggers live on real articles, recording clicks, ideally one booking each, starting with people
   who already trust Sam/Trameter. Commitment (install, rev-share agreement) is the "payment". Then mine those 10
   for the ICP and the winning message and run a weekly Broadway show (blog scans and DMs, one case study, one
   founder post, a partner WhatsApp community). *(Kader)*
9. **Activation and retention before viral acquisition.** Wow moment = first button on their own article, then first
   attributed click, then first commission. Habit = buttons auto-appearing on new posts and earnings visible. Don't
   chase viral publisher growth until bloggers keep it installed for months. *(Verna; Skok — Fetchnotes)*
10. **Build the loop.** Blogger installs → readers book → blogger earns → "Powered by Trameter" on every button
    recruits travellers and other bloggers; add a partner-referral incentive and a vanity tier ("Top Trameter
    Creator"). Keep attribution in the free tier, since branding is the viral channel (Calendly logic). *(Verna;
    Poyar; Rothenberg)*
11. **Product-led sales up the escalator:** solo blogger → multi-writer site → media group or tourism board.
    Self-serve the first; a human partnerships lead for the top. Publisher PQA: authors/sites per account (test the
    ~7 heuristic), articles with buttons, clicks, velocity jumps, payout-page visits, a second admin, API questions;
    score by hand in a sheet first. Offer a second writer from one publication to join the existing account. Big
    deals may take ~12+ months of usage proof; don't let the first one turn the roadmap enterprise-only (death
    spiral). *(Verna)*
12. **Pricing and payouts.** "Free, we earn when you earn" must pass Poyar's freemium tests (huge market, value
    grows with articles enabled, self-serve cost to serve, built-in virality). Pitch incremental bookings, not
    existing links digitised. Upgrade = higher rev-share tiers for volume; test flat vs tiered vs minimum guarantees
    for marquee publishers; never discount the split to buy partners. Fight disintermediation (publishers swapping
    in direct Viator links) with ongoing value: matching, analytics, multi-supplier coverage, naira and USD payouts
    via local rails (payout friction is the CRO pillar in Nigeria). Name a pricing owner. *(Poyar; Jordan; Johari;
    Moore; Verna)*
13. **Traveller side.** Moore says his model is weak for consumers; use loops and content instead. Capture "things
    to do in X" intent through partner content; make bookability obvious inside the article (the traveller's
    monetisation awareness); invite bookers to share itineraries. Because AI answer engines eat travel search, being
    inside other people's content beats Trameter's own SEO. Triggers for Nigerian travellers include visa approvals,
    holiday season and naira swings; nurture on WhatsApp where email is weak. *(Verna; triggers are a helper note)*
14. **Integrations, channels and agents.** WordPress, Substack and Ghost integrations as borrowed distribution, but
    check bloggers want a new tool vs a CMS-native plugin first (Stripe Relay). Founder posts and Nigerian travel
    creators as cheap channels; ring-fence an experimental budget (TikTok, Instagram, WhatsApp channels). A small
    Claude-based outreach agent drafts, a human approves; KPI = lead → activated publisher. *(Verna; Shankarraman;
    Jordan; Grosser)* (reviewer) Before paying publishers a share, confirm Viator/RateHawk contract terms allow
    sub-affiliate rev-share and branded placement, and show an affiliate disclosure on every button.
15. **Measure what matters.** Per side: publisher funnel (scanned → contacted → claimed → installed → first click →
    first booking → retained at 90 days) and traveller funnel (impression → click → booking). Bookings and partner
    revenue, not widget impressions. Separate NPS for publishers and travellers; revenue cohorts for both. Judge the
    button-matching algorithm by forward bookings in A/B tests, not offline relevance; a wrong tour on a page
    damages both brands. *(Skok; Rothenberg; Jordan; Johari; Shankarraman)*
16. **Diagnose with DATE before adding channels.** Awareness, install-not-activate, or clicks-without-bookings each
    need a different fix (outreach, onboarding, matching quality). Analyse affiliate programmes, Travelpayouts,
    Stay22-style widgets and link monetisers, then zig: AI-placed contextual buttons, zero manual linking,
    Africa-first coverage and payouts. *(Shankarraman)*
17. **Moat.** Fragmented independent publishers (especially African creators no affiliate network serves well) plus
    a proprietary dataset of which content drives which bookings. Expand to adjacent pins: same bloggers/new use
    case (hotels via RateHawk after tours), or same use case/new publisher type (city guides → food blogs → hotel
    reviews). *(Rothenberg; Skok; Moore)* If Trameter ever collects payment before suppliers settle, check supplier
    terms for float. *(Jordan)*

---

## 8. Tereka (secondary)

Consumer and self-serve: price-sensitive individuals avoid sales, so no PLS *(Verna)* and no chasm playbook
*(Moore)*. Awareness of "budgeting apps" isn't the gap; the use-case epiphany is ("what it does for salary week"),
in users' own phrasing *(Shankarraman)*. Segment by shared need (salaried earners juggling monthly obligations), not
"Nigerians" *(Skok)*, and position around avoiding money mistakes *(Grosser)*. Gate 1 = 10 people who keep using it
for a full month cycle *(Kader's gate, adapted by helper)*. Plain one-liner, WhatsApp-first friends-and-family
launch, TikTok pre-launch community, relaunch per feature *(Mañalac)*. Build sharing loops (shareable budgets, a
"money health score" grader) and keep cost to serve near zero; any future paid tier on usage or feature limits, not
time *(Poyar; Verna)*. Avoid paid-acquisition dependence; read cohorts *(Jordan)*.

Riselist and Sam's YouTube channel: use the founder-social, creator and community-launch principles; Gombella's B2B
export outreach: use the beachhead, DMU and insight-led outreach principles.

---

## 9. Not covered by the sources, but know this

*Reviewer additions (checked December 2026), not from the videos. The talks run from c. 2012 to late 2025.*

- **AI search has replaced "do SEO".** Google AI Overviews and AI Mode answer travel queries on the page; Pew
  (July 2025) found users clicked a result on ~8% of visits with an AI summary vs ~15% without. Aim to be *cited*
  (clear, factual, structured pages with original data, a brand mentioned in other sources) and to sit inside
  publishers' content; measure referrals from ChatGPT, Perplexity and Gemini separately.
- **Big OTAs occupy the agentic layer.** Booking.com and Expedia were launch partners for apps in ChatGPT (Oct 2025).
  Don't fight them for "book me a hotel" prompts; Trameter's wedge is the content moment before that prompt.
- **Affiliate market shift.** Booking.com ended direct affiliate deals with thousands of small creators in mid-2025
  and routed the rest to networks (CJ, Awin). Displaced travel creators are a ready-made Drive Button beachhead.
- **Attribution.** Chrome kept third-party cookies (Google retired Privacy Sandbox in Oct 2025), but Safari and
  Firefox block them and ad blockers strip scripts. Track clicks with first-party IDs passed through to the booking
  and reconcile with supplier reports; publishers stop trusting a dashboard that undercounts.
- **Email rules.** Gmail and Yahoo (since Feb 2024) and Outlook (since May 2025) require SPF, DKIM and DMARC on
  bulk mail, one-click unsubscribe, and spam complaints under ~0.3%. Warm up a separate sending domain; never
  blast a scraped blogger list from the main domain.
- **WhatsApp costs money per message.** Since July 2025 the Business Platform charges per template message
  (marketing, utility, authentication). Replies inside the 24-hour service window are free, and a Click-to-WhatsApp
  ad opens a 72-hour free window. Use opt-in broadcast lists and utility messages (payout alerts) over promo blasts.
- **Paid social is creative-led.** Meta Advantage+ and TikTok automate targeting, so the creative is the targeting:
  test many short native videos and judge on cost per activated publisher or per booking.
- **Positioning and brand frameworks** (April Dunford's competitive alternatives → unique attributes → value →
  best-fit customers; Binet and Field's long-term brand vs short-term activation balance) are not in the videos;
  use them when writing positioning or splitting budget.
- **Compliance.** Nigeria's NDPA (2023) needs consent and an easy opt-out for marketing messages; the EU/UK and US
  FTC require clear affiliate disclosures. Build both into the button and outreach templates.
- **Pricing since Poyar:** usage, credit and outcome pricing are now common; Trameter's "price" is the split and payouts.

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Airbnb — borrowing Craigslist's audience (described 2012).** Craigslist had tens of millions of users. Airbnb
added a "post to Craigslist" option so hosts could republish listings there, with no public Craigslist API; the
mechanics are Andrew Chen's reverse-engineering, and Airbnb never published results. **Lesson:**
ride someone else's distribution from inside your product (Verna's integrations); the Drive Button is that move on
blogs, so make "post this itinerary to WhatsApp/Instagram" the next one. Source: [How to be a growth hacker: an Airbnb/Craigslist case study](https://andrewchen.com/how-to-be-a-growth-hacker-an-airbnbcraigslist-case-study/)

**Airbnb — cutting marketing, then buying it back (2020–2026).** In 2020 Airbnb cut brand and performance
marketing by 58% and kept saying ~90% of traffic was direct or unpaid. By 2023 that spend was above 2019 levels;
in H1 2026 it grew 32% against 17% revenue growth, and sales and marketing rose from 24% to 28% of revenue.
**Lesson:** "90% direct" describes how traffic is counted, not a free lunch; ring-fence paid as an experiment
budget and read LTV:CAC by channel (Jordan) rather than declaring paid dead. Source: [Skift, Aug 2026](https://skift.com/2026/08/17/airbnb-has-quietly-rebuilt-the-marketing-engine-it-was-famous-for-cutting/)

**Tripadvisor — when search stops sending visitors (2025–26).** In February 2026 Tripadvisor's CEO blamed
"ongoing declines in flyby visitors" on the changing search landscape and AI Overviews. The CFO said SEO would
drive under 10% of its Experiences (Viator) bookings by end-2026; it leans on brand, performance marketing and a
Viator app in ChatGPT instead. **Lesson:** even a review giant cannot rely on Google; Trameter should be inside
publishers' content and AI assistants from day one, not plan on its own SEO. Source: [Skift, Feb 2026](https://skift.com/2026/02/12/tripadvisor-sees-traffic-decline-from-ai-overviews-considers-strategic-alternatives-again/)

**Hopper — embedded travel wins, then the partner takes it in-house (2020–2026).** Hopper's B2B arm (HTS) signed
Capital One in December 2020 and launched Capital One Travel in September 2021; B2B grew to ~90% of Hopper's
revenue. In March 2026 Capital One brought the platform and ~150 Hopper staff in-house, keeping Hopper only as an
API supplier. **Lesson:** white-label distribution through a giant partner scales fast but concentrates power on
their side (Jordan's supplier-power test); for the Drive Button, never let one media group or tourism board become
most of revenue, and keep the publisher relationship and attribution data yours. Source: [BetaKit, Mar 2026](https://betakit.com/hoppers-biggest-customer-is-bringing-its-travel-platform-in-house/)

**Booking.com — dropping small creator affiliates (2025).** Booking.com ended direct affiliate deals with
thousands of smaller travel creators on 30 days' notice, citing cost and fraud, and pointed them to networks such
as CJ and Awin. **Lesson:** a big platform's partner programme is rented ground for creators, and an opening for
anyone who treats publishers as customers (Johari); pitch the displaced creators with reliable payouts and terms
that cannot vanish overnight. Source: [Skift, May 2025](https://skift.com/2025/05/30/why-booking-com-cut-thousands-of-affiliate-partners-and-what-comes-next/)

**Paystack — owning one market before expanding (2016–2020).** Paystack started as a simple way to add card
payments to a web page, became the first Nigerian startup in YC (2016), and by Stripe's 2020 acquisition served
60,000+ businesses in Nigeria and Ghana and processed more than half of Nigeria's online transactions. **Lesson:**
Moore's beachhead in practice: one country, one job done far better, until you are the standard; Trameter's
African-creator beachhead should aim for that kind of share before going global. Sources: [Stripe newsroom](https://stripe.com/newsroom/news/paystack-joining-stripe), [TechCrunch](https://techcrunch.com/2020/10/15/stripe-acquires-nigerias-paystack-for-200m-to-expand-into-the-african-continent)

**Duolingo — retention before acquisition (2018–2023).** After DAU growth stalled in 2018, Duolingo modelled
users as states and found that raising current-user retention (CURR) moved DAU more than any other lever; A/B tests
confirmed it, and DAU grew ~4x from 2019, with ~80% of users acquired organically. **Lesson:** Verna's
"product-led retention first": for Tereka, find the one retention rate that drives daily use (salary-week return)
before spending on acquisition; for publishers, retention of installed buttons. Source: [Duolingo blog, Feb 2023](https://blog.duolingo.com/growth-model-duolingo/)

## 10. Where to look in `references/`

| File | What it covers |
|---|---|
| `gtm-a-grosser-verna-denhoff-poyar.md` | Grosser: integrated GTM, GTM engineers and agents (Vercel), segmentation, lost-deal bots, pricing as product. Verna: distribution, loops, AI killing SEO/social, freemium as CAC. Denhoff & Frost: TAM → ICP → persona, LLM persona tools. Poyar: PLG pricing, freemium tests, free tools, bottoms-up |
| `gtm-b-verna-maalac.md` | Verna: 3x3 motion grid, retention before acquisition, what goes in free, death spiral; product-led sales, PQA signals, lead types, monetisation awareness. Mañalac: YC launch types, one-liners, repeated launches |
| `gtm-c-skok-kader.md` | Skok's Harvard panel: minimum viable segment, positioning, DMU, gears, funnel frictions, ROME, Website Grader, inbound vs outbound. Kader: multi-threaded launch, 10-customer gate, Broadway show, dual flank |
| `gtm-d-moore-johari-rothenberg-jordan-shankarraman.md` | Moore: beachhead, chasm, adoption stages, adjacency. Johari: marketplaces sell friction removal, liquidity, take rates, experiments. Rothenberg: supply first, Trojan horse, crawl plus humans. Jordan: fragmented supply, come for the tool, 10% tipping, LTV:CAC, cohorts. Shankarraman: DATE, use-case epiphanies, Stripe and OpenAI launches |
