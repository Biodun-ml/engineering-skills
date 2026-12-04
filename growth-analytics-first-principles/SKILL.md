---
name: growth-analytics-first-principles
description: Growth and product analytics playbook from 13 talks (Balfour, Andrew Chen, Casey Winters, David Lieb, John Cutler, Oli, Ugarte, Perafan). Use for retention, cohorts, activation, North Star, growth loops, cold start, tracking plans, funnels, attribution or dbt metrics.
---

# Growth and product analytics from first principles

Thirteen talks turned into working judgment: retention first, loops over funnels, dense
networks before broad launches, measurement designed from questions, not "track everything".
Use it whenever a decision depends on whether people come back, how new users arrive, or what
to measure: onboarding, metrics and dashboards, analytics PRD sections, event naming,
marketplace launches, crediting bookings to a source, cohort and metric models in SQL/dbt.

**How to use it**
1. For a new product or feature, run the "tracking plan + metric tree" procedure (section 1)
   before any code ships. For an existing product, run the growth diagnosis (section 2).
2. Run the relevant checklists (section 4) against the design, PRD, dashboard or SQL.
3. For depth use `references/` (`INDEX.md` lists every video with its line number, or
   `grep -n -i "keyword" references/*.md`); if missing, clone the private repo
   `Biodun-ml/engineering-skills` (folder `growth-analytics-first-principles/references/`).
   Each video ends with a "Relevance to Sam" note: Trameter (travel discovery and booking,
   plus the Drive Button that injects bookable trips into travel blogs), Tereka (a free,
   mobile-first money planner for Nigerians organised around payday) and Riselist (a TikTok
   creator-marketing agency). Lines marked "(note: …)" and Sam notes are helper additions,
   not the speaker's words.
4. Explain the *why*, and credit the teacher when you use a specific pattern.
5. Tool features date quickly (GA4 models, privacy rules, dbt ownership, Google SEO
   policy). Check current behaviour before recommending a specific tool setting. Section 8
   is reviewer knowledge, not any teacher's; never credit it to them.

---

## 1. Procedure: design the tracking plan and metric tree for a new product

1. **Write the powerful idea in words first.** Which human, and what do we make possible for
   them? Then ask "what is this metric a proxy for?" before choosing any number. Powerful
   ideas imperfectly measured beat perfect measures of weak ideas. Label each metric
   *evaluative* (keeping score) or *descriptive* (sensing); behaviour metrics are proxies whose
   formula may change while the idea stays, financial ones (NRR, GMV) are not. *(Cutler)*
2. **Pick one North Star from the five archetypes:** humans with a behaviour, accounts with a
   behaviour, a key valuable action, a key object, or a key relationship (marketplaces). Use
   one NSM across both sides of a marketplace with side-specific inputs; multiple North Stars
   usually mirror the org chart. Test: if someone told "raise it this week" is stumped, it is
   hard to game, which is good. Never use something directly buyable (DAU, raw signups). *(Cutler)*
3. **Decompose into a driver tree down to controllables.** Repeat "our ability to X is a
   function of our ability to Y, Z" until each leaf is something a team can change this
   month (Amplitude: Weekly Learning Users → activated accounts → p90 time-to-first-data,
   ~45 days). Every roadmap item names the input it moves. *(Cutler; Oli's metric pyramid)*
4. **Map three journey points and derive six metrics.** Exposure (first screen you control,
   not the ad), onboarding complete (optional), key action. Then: exposure count;
   onboarding rate; activation rate; engagement = key actions per *active doer*; retention =
   still doing the key action N days after activating; focus = actives on the product's
   natural cadence. Express every stage below the top as a rate so an ad-budget drop never
   looks like an onboarding bug. *(Oli — one-hour tutorial)*
5. **Do not define activation by an outcome the product doesn't control.** For bookings and
   e-commerce, activation = viewed an item; add a separate view → purchase conversion,
   because inventory and price explain non-purchase. *(Oli)*
6. **Set cohort, active action and period honestly** (section 3, retention). Write all three
   next to every retention number. *(Lieb)*
7. **Write the questions sheet, then the fewest events that answer it.** Two to four events
   can cover WAU, activation, engagement and retention; a new product needs under ~20
   (typically 10–15); ~100 means nothing gets QA'd. Add an event only when a new question
   needs it. *(Oli — tracking plan)*
8. **Specify each event fully:** Object-Action past-tense name in one casing ("Booking
   Completed"); trigger fires on confirmed success, not click; explicit thresholds and units
   (prefer seconds); specific, typed property names with sample values; shared entity
   properties reused across events. *(Oli)* Keep it as a versioned schema in git with typed
   codegen; send key conversions server-side (ad-blockers, bad networks). *(note in Oli)*
9. **Shape the plan like the growth loop.** One event per loop step, each carrying source or
   referrer properties, so step-to-step conversion is queryable. Log message sends (template,
   channel, time) and network outcomes (match / no match = "zeros") from day one; these
   tables make later personalisation and liquidity analysis possible. *(Ed; Winters; Chen)*
10. **Model it before trusting dashboards:** staging → intermediate → marts with declared
    grain, definitions written once, contracts and tests in CI; build the cohort table from
    raw events and reconcile with the analytics tool. *(Perafan; Lieb)*
11. **Schedule the readout when the experiment starts,** and state operating assumptions with
    a revisit date (~6 months). Otherwise experiments ship and are forgotten. *(Cutler)*

If a team is stuck debating thresholds ("3 or 5 consumptions?"), ship minimally viable
measurement: ask "what would we observe if this worked?" and instrument that today. *(Cutler)*

---

## 2. Procedure: diagnose growth for an existing product

1. **Check retention before any top-of-funnel work.** Build cohort curves on the honest
   action and period. A curve trending to zero, even slowly, is a product/market-fit problem,
   not an optimisation problem; stop scaling acquisition. *(Balfour; Lieb; Ed)*
2. **Project the cohorts forward.** A stacked weekly-actives chart can look like growth while
   every cohort decays to zero ("the silent killer"); growth plateaus once new cohorts only
   replace lost ones. *(Balfour)*
3. **Segment every curve** by acquisition source, persona, device, country, work vs free
   email, first-session actions. A bad blend is often one bad segment (paid users; Gen Z on
   Google Photos), which is an acquisition-fit fix, not a product fix. *(Balfour; Lieb)*
4. **Pick the phase of the curve:** new-user (reach core value fast), mid-term (habit),
   long-term (repeat value), resurrection (dormant users). Never "improve retention" as one
   vague goal. *(Balfour)*
5. **Compare healthy vs churned users on early behaviour, then ask them why.** Sidekick's
   unhealthy users sent one email on day one; personal emails asking why got hundreds of
   replies, and ~14–15 failed experiments later the real issue (install an email tool, land
   in a web app) surfaced. Data says what; conversations say why. *(Balfour; Winters)* Map
   the journey from the problem trigger (why now, which channel, which message), not the
   signup page, with jobs-to-be-done interviews of recent buyers, churned users and power
   users; what retained users did early becomes the activation metric. *(Ed)*
6. **Name the primary loop** (section 3), instrument each step, baseline step conversions.
7. **Choose one neglected, fast-cycle problem with traffic** and earn credibility there
   before slow bets (SEO, onboarding, infrastructure). *(Winters)*
8. **Set absolute goals that ladder to the company goal** and own the forecast. *(Winters)*

---

## 3. Principles that recur across the teachers

### Retention
- **Flatness beats height.** 75% at week 3 trending to zero loses to 20% flat. Google Photos
  flattened at 20–40% weekly and passed 1B users. Holy grail: curves that flatten then rise,
  with newer cohorts beating older ones. *(Lieb)*
- **Active action = the behaviour you'd watch for sitting next to the user** (Uber completed
  ride, Photos full-screen view, Instagram 3+ posts viewed). Not app open, not "is paying"
  (users stop using before they stop paying; use paying AND core action). *(Lieb)*
- **Period = intended frequency:** social daily, utilities weekly, travel quarterly or
  semi-annual. Widening the period to look better (Bump: weekly → monthly → quarterly) or
  counting notification clicks (Google+ red bell) fakes retention. *(Lieb)*
- **Build the triangle yourself:** rows = cohort, columns = age, diagonals = calendar periods;
  normalise by cohort size; compare cohorts at the same age; view as one line per cohort plus
  a layer cake by origin cohort. Tools may show rolling or unbounded retention. Refresh
  weekly or biweekly, not daily. *(Lieb; Andrews)*
- **Track revenue cohorts beside user cohorts.** Net dollar retention can exceed 100% through
  expansion (best SaaS sometimes ~150%). LTV = cumulative revenue per customer × gross
  margin; payback month = when cumulative gross profit passes CAC (Andrews' example: $115
  CAC, payback near month 4, ~2.3× CAC in year one). *(Andrews; Balfour on net negative churn)*
  Treat that LTV as a floor: it is truncated and undiscounted, ad-spend-only CAC understates
  cost, and averages hide channel differences, so segment LTV before raising CAC caps. *(note)*
- **Five ways to improve curves:** better product, better-fit users (often easiest), slice to
  find flat segments, onboarding that shows how the tool fits today's workflow (often
  cheapest), network effects. First-day/week changes lift the whole curve because early
  opinions stick. *(Lieb; Balfour)*
- **No retention data yet?** Use the Sean Ellis test (≥40% "very disappointed") or word of
  mouth in self-reported attribution as proxies. *(Ed)* Retention moves every lever: higher
  LTV affords higher CAC; longer lives mean more viral touches and upgrades. *(Balfour)*

### Onboarding, habits and messaging
- **Value as fast as possible, but not faster:** ask only for data that enables first value
  (Pinterest's 5-topic picker yes; age, gender, password no). *(Winters)*
- **Remove concepts rather than add features.** Pinterest hid boards, descriptions and
  collaboration for the first 30 days and saw a step change in activation; features
  requested by existing users often hurt new ones. Contextual tooltips are allowed. *(Winters)*
- **Habit loops need channels:** trigger → action via channel → reward (LinkedIn "you got X
  profile views"). Ask for push/email permission in onboarding despite the friction. Order
  habits deliberately. *(Balfour)*
- **Message like a personal assistant; every send has a cost.** Reinforce value already found
  ("trending in home decor"), don't teach features (Pinterest's download-the-app email lost
  more to unsubscribes than it gained). Judge each message on usage lift net of unsubscribes
  and app deletes. *(Winters)*
- **Personalise send time and frequency** (from ~4 a day to 1 a month); one ranked system, not
  each feature firing its own notifications. Prove demand manually first (Grubhub's
  hand-picked five new restaurants per city). Test subject lines and CTAs (~4,500 Pinterest
  subject lines moved hundreds of thousands of weekly actives); design barely matters. *(Winters)*
  Gmail/Yahoo bulk-sender rules (2024) demand one-click unsubscribe and low spam rates, so
  blasting unengaged users now costs deliverability too. *(note in Winters)*

### Loops, funnels and channels
- **A loop is a funnel whose output is reinvested as input.** Funnels optimise conversion but
  can't scale; loops force reinvesting channels and join product, marketing and sales.
  The input may be a non-user (an integration, an article, an event). *(Ed)*
- **Four acquisition loops:** viral (Loom, Miro), content (Zapier "connect X to Y" pages,
  Reddit threads), paid (Duolingo; key variables payback time and revenue per user), sales
  (Stripe). The primary loop is your biggest *repeatable* channel; a launch spike is not one.
  Decide it with sales and marketing. *(Ed)*
- **Optimise with three levers:** bigger steps, less friction between steps, shorter cycle
  time. Watch step conversions, not a single K-factor: K>1 rarely lasts (even TikTok and
  Facebook held it only months) and K<1 still amplifies. *(Ed)*
- **Add sub-loops only after the primary loop works and slows** (Eventbrite: SEO event pages
  and paid creator acquisition bolted onto the creator loop). *(Ed)*
- **Programmatic pages from your own data:** Pinterest topic pages from global repin data
  (0 to ~20% of Google traffic in a year); Grubhub neighbourhood × cuisine pages with the
  address box on top. Pick pages from internal search queries × external search volume,
  human-checked. *(Winters)* Only pages with unique, useful aggregated data survive current
  scaled-content policies; optimise for LLM citation too. *(notes in Winters, Ed)*
- **Follow the traffic.** Pinterest's signup gate on high-traffic SEO board pages: +50% signup
  conversion from two days' work, no activation drop; earlier tests had all hit the low-traffic
  homepage. Check guardrails (activation quality, channel health) after any win. *(Winters)*
- **Channel testing:** pick the major mechanism, run many cheap hypothesis-driven tactics
  inside it, double down hard on the clear winner. *(Ed)* Fundamentals (analysis, forward
  models, psychology, storytelling) outlast tactics; build a forward model (cohorts ×
  acquisition) before choosing channels. *(Balfour — Become Elite)*

### Networks and marketplaces
- **State the atomic network:** the minimum people active together for value (Zoom 2–3, Slack
  ~5–10, Tinder hundreds per campus). Launch narrow and dense, then replicate network by
  network; a broad blast creates unconnected users. Measure zeros: sessions where the network
  failed (no car, no match, no listing). *(Chen)*
- **Liquidity thresholds are measurable.** Grubhub (Boston) converted ~12% with up to ~50
  restaurants shown, 20%+ beyond ~55, which became the supply-sales rule per neighbourhood.
  Plot conversion vs options shown and look for the step. *(Winters; Chen)*
- **Find and over-serve the hard side** (creators, sellers, drivers): picky and ~10× costlier
  (Uber ~$200–500 per driver vs ~$20 per rider). Build controls for them (Tinder swipe
  throttling); budget acquisition per side. *(Chen)*
- **Do unscalable seeding first:** Tinder's USC party, Reddit's fake posts ("Flintstoning"),
  LinkedIn seeding the middle of the hierarchy, Slack onboarding team by team from a waitlist.
  Grow on existing platforms (Airbnb cross-posting to Craigslist, Facebook on .edu email).
  Invites arrive pre-connected but accelerate, not create, retention (Clubhouse faded). *(Chen)*
- **Know the stage:** cold start → tipping point (new atomic networks on demand) → escape
  velocity → hitting the ceiling (spam, misuse, overcrowding; needs moderation and curation)
  → moat. "Come for the tool, stay for the network" turns a single-player product networked
  later. *(Chen)*
- **Density and quality beat size;** global networks (Airbnb beat Wimdu) defend better than
  city-local ones (Uber). Fix supply-side friction with guaranteed trials (Grubhub lowered
  restaurant minimums). *(Chen; Winters)*

### Goals and teams
- **Absolute goals, not percentages, rates or experiment counts.** A 1,000% lift on ~100 users
  is nothing; rates let teams game numerator vs denominator; experiment counts starved
  Pinterest's 9-month email rebuild, which then produced a step change. *(Winters)*
- **Never pay growth people by revenue share or one metric;** it invites Goodhart gaming.
  *(Balfour)* Make bets explicit with bet-up mapping of current tickets. *(Cutler)*
- **A growth team needs PMF first and owns product surface.** Start with 2–4 people (engineer
  and designer required) seated together, carve out real estate (Pinterest: logged-out
  experience = growth, home feed = core), later split by funnel stage only where stages are
  distinct (Grubhub's ~85% same-day orders merged conversion and activation). *(Winters)*

### Attribution
- **Tagging is the heavy lifting.** UTMs (source, medium, campaign, content, term) on every
  taggable touch, one naming convention forever, platform auto-tagging where possible. Never
  UTMs on internal links (they restart sessions); use a custom param. *(Ugarte)*
- **Models are opinions.** Run 2–3 side by side on 30–60 days, standardise one view
  company-wide, then optimise by testing budget shifts over weeks; isolate viral spikes and
  compare like-for-like seasons. *(Ugarte)* GA4 now offers only data-driven and last-click,
  so comparisons need your warehouse; touch-based attribution under-counts, so add
  server-side conversions, "how did you hear about us?", holdouts and MMM. *(notes in Ugarte)*
- **Mobile is harder.** Attribution providers (AppsFlyer, Adjust, Branch) route links to the
  right store or deep link and match click to install by device ID, install referrer or
  probabilistic signals; ad platforms add click IDs (gclid, fbclid). *(Ugarte)* On iOS,
  opted-out users are measured only through Apple's SKAdNetwork/AdAttributionKit. *(reviewer)*

### Analytics engineering (dbt)
- **Layers:** staging is 1:1 with the source (renames, casts, trims only); intermediate holds
  unions, joins, sessionisation and is never exposed; marts are documented, tested,
  human/LLM-facing. Consumers get marts only. *(Perafan)*
- **Declare the grain of every table;** facts for events/processes (one row per booking or
  click), dimensions for entity attributes. *(Perafan)*
- **Cast every column explicitly and add contracts and tests** so source drift fails loudly;
  renamed columns broke Perafan's live stakeholder demo. Notify consumers before schema
  changes. *(Perafan)*
- **Write business definitions once** (macro, semantic model or seed) when logic is complex,
  could drift between copies, or runs past ~4 lines. Reference data belongs in seeds/tables,
  not hard-coded CASEs. Bring odd records to stakeholders; don't silently fix them. *(Perafan)*
- **Use `source`/`ref`, CTE-per-step models, no `select *`, CI-gated builds** instead of stored
  procedures plus cron. Default materialisation: staging views, intermediate tables, marts
  incremental or materialised views. *(Perafan)* (Reviewer: dbt's own structure guide
  suggests ephemeral or restricted views for intermediate models; tables only when slow.)

---

## 4. Checklists

**Metric tree / North Star**
- [ ] Powerful idea written in words; metric's proxy stated.
- [ ] One NSM (relationship form for marketplaces), not directly buyable.
- [ ] Driver tree down to controllable inputs; each roadmap item names its input.
- [ ] Every stage below exposure expressed as a rate; engagement per active doer.
- [ ] Bridge to revenue drawn (CAC, LTV, expansion) rather than fighting finance.

**Tracking plan**
- [ ] Questions/KPI sheet first; every event and property traces to one.
- [ ] Under ~20 events; Object-Action past tense; one casing for names and values.
- [ ] Fires on server-confirmed success; thresholds and units explicit.
- [ ] Specific typed properties with samples; shared entity IDs on every event.
- [ ] Loop steps each emit an event with source/referrer; sends and zeros logged.
- [ ] Versioned schema in git; conversions sent server-side; QA before dashboards.
- [ ] Identity merge rules and consent state defined per event. *(reviewer, section 8)*

**Retention and cohorts**
- [ ] Cohort, active action and period stated beside every number.
- [ ] Strict per-period retention built from raw events and reconciled with the tool.
- [ ] Curves segmented by source, persona, device, geography, first-session actions.
- [ ] Revenue cohorts and NDR next to logo cohorts; LTV caveats stated; payback per channel.
- [ ] Activation chosen from early behaviours that correlate with long-term retention.

**Funnels and product analytics tools**
- [ ] Activation = funnel over the same signup cohort within a window, not viewers ÷ signups.
      *(note in Oli)*
- [ ] Conversion window from the real time-to-convert distribution (the 7-day default
      undercounts slow converters); DAU/WAU/MAU window matches natural cadence.

**Marketplace / network launch**
- [ ] Atomic network size hypothesised; first network chosen narrow and dense.
- [ ] Hard side named, served with specific features, budgeted separately.
- [ ] Zeros and conversion-vs-options-shown tracked; supply aimed at areas just below the threshold.

**dbt / metric models**
- [ ] Staging 1:1 with explicit casts; contracts and tests; grain declared per mart.
- [ ] Metric definitions in one macro/semantic model; reference data in seeds.
- [ ] Cohort mart (user_id, cohort_period, period_index, active flag, revenue) with
      parameters explicit; CI runs `dbt build` on PRs.

---

## 5. Failure modes to hunt for in reviews

- Scaling acquisition, paid or viral, before cohort curves flatten (BeReal, Clubhouse).
- "Active" = app open or notification click; period widened until the curve looks flat.
- Single-point retention claims ("80% week over week"); tool retention charts never rebuilt.
- "Track everything", autotrack, ~100 events, events fired on click, unit or casing drift.
- North Star that is directly buyable, multiple North Stars per team, percentage or rate goals.
- Educational emails, uncoordinated notifications, sends judged without unsubscribes.
- Launch spike called a channel; sub-loops before the primary works; K>1 as the target.
- Broad launch of a network product; no zeros metric; hard side under-served.
- UTMs on internal links; each team using its own attribution model.
- Truncated, ad-spend-only LTV used to raise CAC caps.
- Exposing intermediate dbt models; untyped staging; business logic copy-pasted.
- Thin programmatic pages or aggressive signup walls that breach current search policy.

---

## 6. Where teachers disagree, and how to resolve it

- **Frictionless onboarding vs permissions.** Winters strips all but first value; Balfour needs
  push/email permission for habit loops. Ask for the channel, framed by its value; cut the rest.
- **DAU/WAU vs a strategy-specific North Star.** Oli defaults to actives; Cutler wants a
  value-capturing NSM. Put Cutler's NSM on top and Oli's six metrics underneath as inputs.
- **Single-event vs discovered activation.** Start with Oli's one key action; replace it with
  the early behaviour that correlates with retention once cohorts exist (Ed).
- **Does good design need education?** Winters: contextual tooltips raised Pinterest
  activation. Test the medium per product (Balfour: video won for Sidekick, not elsewhere).
- **Viral K-factor.** Use invites to seed pre-connected networks (Chen), manage by step
  conversion, not K (Ed).
- **Analytics tool vs warehouse.** Oli teaches tool reports; Lieb distrusts tool retention;
  Perafan models in dbt. Define in the warehouse, explore in the tool, reconcile the two.
- **Programmatic SEO and signup walls.** Winters' wins predate current Google policies: keep
  unique aggregated data and "follow the traffic", show crawlers and users the same thing,
  test carefully. *(notes)*

---

## 7. Applying this to Sam's work

- **Drive Button (blogger/reader loop).** A content + viral loop like Eventbrite and Zapier:
  blogger installs → articles gain trip buttons → readers click and book → blogger earns
  commission → writes more, recruits peers. *(Ed)* Bloggers are the hard side (revenue
  share, page speed, editorial control). *(Chen)* NSM (relationship): articles whose
  buttons produced a booking in the last 28 days. *(Cutler, as applied in notes)* Events:
  Article Enriched, Trip Button Viewed, Trip Button Clicked, Booking Completed (server-side
  from the supplier webhook), with article_id, blogger_id, destination_id, supplier,
  button_position. Reader activation = button clicked, not booked (e-commerce twist). Blogger
  retention monthly on "published an enriched article", not logins. Zero = a button with no
  bookable inventory. Levers: more buttons per article, better matching, faster first
  payout. Persist first-touch blogger_id server-side and pass it as a supplier sub-id;
  document the commission model (first vs last touch) as a business rule. Win one niche or
  destination cluster densely first; plot booking conversion vs bookable options per
  destination to find the liquidity step. Goal in absolute bookings, not button CTR.
- **Tereka (payday retention).** Single-player at first. Cohort by pay cycle (monthly for most
  salary earners); action = allocated this pay into cups, not app open. NSM: users who
  allocated this month's pay within 3 days of payday; track p90 time-to-first-allocation.
  Events: Sign Up Completed, Payday Set, Cups Allocated, Cup Withdrawn. Funnel windows run to
  next payday, not 7 days. Ask for push/WhatsApp permission in onboarding; one ranked,
  frequency-capped reminder system that reinforces found value ("you kept N in savings this
  month"), timed per user, judged net of opt-outs and per-message WhatsApp cost. Beware
  reminder-inflated opens. Use the
  "how did you hear about us?" question and tagged invite links; no paid loop until there is
  revenue per user. Later: shared household or savings-circle plans as a network layer.
- **Riselist (creator/brand marketplace).** Relationship NSM: campaigns completed with a repeat
  booking. Separate cohort curves for brands (quarterly, revenue cohorts aiming for NDR >100%)
  and creators. Events: Brief Posted, Creator Matched, Campaign Completed, Campaign Rebooked.
  Atomic network = one vertical (one brand category plus a pool of matched creators); hand-
  matching is correct Flintstoning. Measure how many suitable creators a brand sees before
  booking. Give each creator a tagged link or code per campaign and report first- and
  last-touch side by side with caveats. Don't pay creators on views alone. Loop: results →
  case studies → inbound brands → more creators.
- **Shared data layer.** One dbt project per product: staging from event exports and supplier
  webhooks, intermediate for sessionisation and identity stitching, marts `fct_bookings`,
  `fct_widget_clicks`, `dim_blogger`, `dim_user` and the cohort mart behind the NSM dashboard.
  Commission revenue counts on completed, not cancelled, trips. *(reviewer)*

---

## 8. Not covered by the sources, but know this (reviewer additions, late 2026)

None of this comes from the 13 talks; do not credit it to the teachers.

- **Experiments decide; dashboards don't.** The talks say "test" but not how. Pre-register one
  primary metric plus guardrails (unsubscribes, refunds, latency), size the sample first, check
  sample-ratio mismatch, don't peek without sequential methods, use CUPED-style variance
  reduction, keep a long-running holdout for notifications. Most ideas don't move their metric
  (Kohavi: about a third succeed at Microsoft). Maths: `data-science-statistics-first-principles`.
- **Small cohorts lie.** Cohorts of 30–200 users swing many points from noise; show intervals
  or pool cohorts, and watch Simpson's paradox when segment mix shifts (more paid users).
  **Identity stitching** belongs in the tracking plan: anonymous_id → user_id merge rules,
  cross-device handling, and which ID rides into supplier, payment and WhatsApp data.
- **Consent is a data field.** Record it per event; Nigeria's NDPA 2023, GDPR and Google
  Consent Mode v2 (EEA) limit collection. See `privacy-compliance-first-principles`.
- **Server-side collection is the default for money events:** Meta Conversions API, Google
  enhanced conversions, TikTok Events API, server-side GTM, deduplicated by a shared event_id.
  Google kept third-party cookies and retired Privacy Sandbox (Oct 2025), but Safari/Firefox,
  ad-blockers and iOS ATT still lose signal.
- **Incrementality beats attribution for spend.** Geo or audience holdouts, platform lift
  studies and open-source MMM (Google Meridian, Meta Robyn) say what spend *caused*; touch
  models say what was nearby. Brand search and retargeting are the usual over-credited lines.
- **AI assistants are a channel:** ChatGPT tags links `utm_source=chatgpt.com`; report AI as a source.
- **Dark social in Nigeria.** WhatsApp shares carry no referrer, so tagged links, invite codes
  and "how did you hear?" do the work. WhatsApp Business moved to per-message template pricing
  (July 2025): every reminder costs naira, so rank and cap.
- **Travel economics.** Count revenue on completed (not cancelled) trips, net of refunds and
  chargebacks; supplier affiliate windows are theirs, so log clicks server-side yourself.
- **Tooling.** PostHog, Amplitude and Mixpanel offer warehouse sync; GA4's free BigQuery export
  is the cheapest raw web log. Statsig (to OpenAI) and Eppo (to Datadog) were bought in 2025;
  GrowthBook and PostHog are open source. dbt Labs and Fivetran merged (2025–26).
- **Event data quality.** Monitor volume, nulls and schema violations per release; a silent
  drop in "Booking Completed" looks exactly like a conversion problem. **Not covered at all:**
  pricing and paywalls, referral reward economics, app-store optimisation, B2B sales funnels.

---

## Real-world case files: how big companies did it

Reviewer additions from public engineering sources (verified late 2026), not from the videos. Copy the lesson, not the scale.

**Dropbox — referrals beat paid search (2008–2010).** Paid search cost $233–388 per customer
for a $99 product. A two-sided referral giving both people free storage "permanently increased
signups by 60%"; users sent 2.8M direct invites in the 30 days to April 2010, and referrals plus
shared folders drove ~55% of daily signups while users grew from 100k to 4M in 15 months.
**Lesson:** make the loop's reward the product itself (Tereka: unlock a shared plan; Drive
Button: payout credit for recruiting a blogger), and instrument each invite step. Source: [Drew Houston, Startup Lessons Learned 2010](https://www.slideshare.net/gueste94e4c/dropbox-startup-lessons-learned-3836587)

**Duolingo — a user-state growth model finds the lever (2018–2022).** Users are split into
new, current, reactivated, resurrected, at-risk and dormant, with transition rates between
them. Moving each rate 2% a quarter in a model showed current-user retention (CURR) had 5× the
DAU impact of the next metric. CURR rose 21% in four years, cutting best-user daily churn by
40%+; leaderboards lifted learning time 17%; DAU grew 4.5×. A referral programme added only 3%
new users; push volume rose only with CEO sign-off, to "protect the channel". **Lesson:** build the state
model before picking a team goal; Tereka's states run per pay cycle. Source: [Jorge Mazal, How Duolingo reignited user growth](https://lennysnewsletter.com/p/how-duolingo-reignited-user-growth)

**Airbnb — one definition per metric (c. 2020).** Data Science and Finance sometimes gave the
CEO different answers to "which city had the most bookings last week?" because tables and
logic differed. Minerva now defines each metric once for reporting, analytics and experiments:
12,000+ metrics, 4,000+ dimensions, 200+ producers. **Lesson:** this is section 3's "write
definitions once" at scale; put "booking" and "active planner" in one dbt semantic model. Source: [How Airbnb Achieved Metric Consistency at Scale](https://medium.com/airbnb-engineering/how-airbnb-achieved-metric-consistency-at-scale-f23cc53dea70)

**Booking.com — experiments anyone can trust (2017).** Staff run 1,000+ concurrent
experiments. Trust comes from a central record of successes *and* failures, a shared library
decoupled from business logic, and two separate pipelines computing common metrics so
aggregation bugs show up as divergence. **Lesson:** before scaling tests on Trameter, monitor
real experiment data and reconcile two computations of the key metric. Source: [Democratizing online controlled experiments at Booking.com](https://arxiv.org/abs/1710.08217)

**eBay — the brand-search ads that did nothing (paper 2014).** Field experiments found brand
keyword ads had no measurable short-term benefit (traffic came through organic results);
non-brand ads helped only new and infrequent users, while frequent users, who absorbed most of
the spend, would have bought anyway; average returns were negative. An Edmunds geo test later
recovered only ~50% of brand traffic organically, so results differ by company. **Lesson:**
touch attribution over-credits; run your own holdout before scaling any channel. Source: [Blake, Nosko, Tadelis (NBER)](https://www.nber.org/papers/w20171), [CEPR summary](https://cepr.org/voxeu/columns/experiment-estimate-effectiveness-branded-search-ads)

**Uber — a failure: paying for installs it already had (reported 2021).** Uber cut about
$100M of a ~$150M ad budget and saw no significant drop in acquisition. Some networks
reported more daily clicks than Uber had active users and claimed credit for organic installs;
Uber sued. **Lesson:** last-touch install attribution invites fraud; switch spend off in a
region and watch the counterfactual (Riselist: prove creator lift with holdouts). Source: [The Hustle, Uber was swindled out of $100m in ad spend](https://thehustle.co/01072021-uber-ad-spend)

**Safaricom M-PESA — densify the hard side before the blast (Kenya, 2007–2009).** It launched
in March 2007 with 750 agent stores covering all 69 district headquarters and a three-word
promise, "send money home". Agent head offices managed cash and e-float liquidity for stores.
By late 2009 it had 16,900 outlets and, in November 2009, 9M customers (40% of adults).
**Lesson:** Chen's atomic network in an emerging market; measure "zeros" (no cash at the agent,
no bookable trip, no matched creator) and fund the hard side first. Source: [Mas and Radcliffe, World Bank, Yes Africa Can (M-PESA chapter)](https://documents1.worldbank.org/curated/zh/304221468001788072/930107812_201408251051724/additional/634310PUB0Yes0061512B09780821387450.pdf)

---

## 9. Where to look in `references/`

| Need | File (see INDEX.md) |
|---|---|
| Retention curves and phases, Sidekick case, growth career fundamentals, cold start and atomic networks, growth team evolution and goal setting, Pinterest/Grubhub onboarding, email and programmatic SEO, cohort definitions and traps, cohort/NDR/LTV/payback arithmetic (Balfour ×2, Chen, Winters ×2, Lieb, Andrews) | `growth-a-balfour-chen-winters-lieb-andrews.md` |
| North Star archetypes and driver trees, tracking plan template, metric pyramid and Mixpanel insights/funnels/retention, UTMs and attribution models (Cutler, Oli ×2, Ugarte) | `growth-b-cutler-oli-ugarte.md` |
| dbt layers, grain, casts, contracts, macros, materialisation; growth loops vs funnels, loop types, step metrics, sub-loops (Perafan, Ed/Hustle Badger) | `growth-c-perafan-ed.md` |
