# growth-c — cross-cutting principles

1. **Retention before growth.** Don't scale acquisition until the cohort retention curve flattens. A curve that slowly trends to zero is a wave passing through (BeReal, Clubhouse). Proxies when data is thin: Sean Ellis ≥40% "very disappointed", or word of mouth in self-reported attribution. [Ed/Hustle Badger]
2. **A loop is a funnel whose output is reinvested as input.** Funnels optimise conversion but can't scale. Loops make reinvestment explicit. The input may be a non-user unit (integration, article, event). [Ed/Hustle Badger]
3. **The four acquisition loop types are viral, content, paid and sales.** Find where you are strongest, then bolt on supporting sub-loops (Eventbrite's SEO pages plus paid). Never build disconnected loops before the primary one works. [Ed/Hustle Badger]
4. **The primary loop must be a repeatable channel.** A Product Hunt spike is not one. Decide it jointly with sales and marketing, not inside product alone. [Ed/Hustle Badger]
5. **Instrument every loop step and watch step-to-step conversion.** Treat it as "the dashboard that proves the loop is healthy". Avoid chasing a single K-factor: it is hard to attribute, rarely >1 for long, and still valuable when <1. [Ed/Hustle Badger]
6. **Three optimisation levers:** make each step bigger, cut friction between steps, shorten cycle time. [Ed/Hustle Badger]
7. **Map the journey from the problem trigger, not the signup page.** Run JTBD interviews with recent buyers, churned users and power users. Find what retained users did early; that is your activation metric. [Ed/Hustle Badger]
8. **Channel experiments:** pick the major mechanism, run many cheap hypothesis-driven tactics inside it, then double down hard on the clear winner. [Ed/Hustle Badger]
9. **Loops cross tools.** Off-platform steps (content impressions, partner sites) won't be in product analytics. Plan to stitch sources into one modelled dashboard. [Ed/Hustle Badger]
10. **Layer the transformation:** staging (1:1 with the source, renames and casts only) → intermediate (unions, joins, hidden) → marts (human/LLM-facing, documented, tested). Give consumers access to marts only. [Perafan/dbt]
11. **Declare the grain of every table.** Use fact tables for events/processes (one row per booking or click) and dimension tables for entity attributes (blogger, user, vendor). [Perafan/dbt]
12. **Cast every column explicitly and add contracts and tests,** so upstream type or name drift fails loudly instead of silently breaking a dashboard. Renamed columns broke a live stakeholder presentation; notify downstream consumers before schema changes. [Perafan/dbt]
13. **Encapsulate business definitions once.** Use a macro, semantic model or seed whenever logic is complex, could drift between copies, or runs past about 4 lines. Prefer reference data as warehouse tables or seeds over hard-coded CASEs. [Perafan/dbt]
14. **Use `ref`/`source` indirection:** the same code runs across dev and prod, and the tool derives the dependency graph and build order. [Perafan/dbt]
15. **Materialisation is a freshness vs speed trade-off.** Views are always fresh but slow when stacked; tables are fast but need refresh logic. Default to staging = views, intermediate = tables, marts = incremental or materialised views. [Perafan/dbt]
16. **Analytics engineering needs domain knowledge from intermediate onward.** Profile the data ("librarian work"), talk to the people who use the dashboards, and bring odd records (zero or negative durations) to stakeholders rather than silently fixing them. [Perafan/dbt]
17. **Git-native, CI-gated SQL beats stored procedures plus cron.** You get diffs, reverts, PR checks and no drift between what's in Git and what runs. [Perafan/dbt]
18. **Synthesis: design the tracking plan in the shape of the loop.** Emit one event per loop step with source/referrer properties, model it as fct/dim marts with tested metric macros, and feed a step-conversion dashboard. That is how a growth loop becomes measurable and improvable. [both]

## Juan Manuel Perafan (DataTalksClub) — Analytics Engineering with dbt Workshop (https://www.youtube.com/watch?v=9mdvSD63s4Y)
**dbt brings software-engineering guardrails (layers, refs, version control, tests, CI, environments) to the SQL that turns raw loaded data into trusted, business-shaped tables.**

- Mental models / first principles
  - The problem: every data team transforms data, but traditional SQL work (3,000-line scripts, stored procedures edited in the warehouse, hard-coded environment names) has no safeguards. dbt's value is not new transformations but *how* they are done: modular, versioned, testable, environment-agnostic.
  - dbt has hard boundaries: it starts once data is already in the warehouse (loaded by Fivetran, Airbyte, dlt, a Python script) and stops before the BI tool. It runs no compute itself; it compiles templated SQL and sends it to the warehouse (BigQuery, Snowflake, Databricks, DuckDB). Perafan compares it more to GitHub than to BigQuery.
  - Three layers, the medallion idea under different names (bronze/silver/gold):
    - **Staging** is optimised for the source system. It should be a 1:1 copy (same rows, same columns) with only cosmetic changes: renames, casts, trims.
    - **Intermediate** holds heavier, isolated logic (unions, pivots, gnarly joins) and should never be exposed to consumers.
    - **Marts** are optimised for humans (and LLMs/BI): well named, tested, documented. Ideally consumers get access to marts only. Some teams also expose staging for auditing raw data, but there is no good case for exposing intermediate.
  - Up to staging you need no business knowledge. From intermediate on, you must talk to domain experts, see how dashboards use the data, and learn what questions get asked. This is where analytics engineering differs from data engineering: a data engineer can move data A to B blind; an analytics engineer must understand what the fields mean.
- Mechanisms
  - `sources.yml` declares database/schema/table. In BigQuery: database = project ID, schema = dataset.
  - Jinja templating: `{{ source('ny_taxi','green_tripdata') }}` for raw inputs and `{{ ref('stg_...') }}` for everything downstream. At compile time these resolve to fully qualified names for the current environment (each dev gets a personal schema like `dbt_<user>`). This lets the same code run in dev/prod without editing hard-coded names, and `ref` gives dbt the dependency graph so it knows the build order. `target/compiled` shows the exact SQL sent.
  - Materializations: default is view. Override per model with a `config()` block or, better, per folder in `dbt_project.yml`. dbt's guidance: staging = views; intermediate = tables (incremental if slow); marts = materialized views or incremental tables. Trade-off: tables are fast to read but need a refresh process and can go stale; views are always fresh but slow, especially views stacked on views.
  - Macros are Jinja functions living in `macros/`, e.g. `get_vendor_names(vendor_id)` built from a Jinja dict plus a for-loop to generate a CASE, or `get_trip_duration(pickup, dropoff)` wrapping BigQuery `DATETIME_DIFF(..., MINUTE)`. They compile to plain SQL before reaching the warehouse, so no Python round-trip. Python models exist on BigQuery, Snowflake and Databricks.
  - Dimensional modelling in marts: fact tables map a process or event, one row per trip/sale/delivery, and are large with many timestamps. Dimension tables hold attributes of an entity (vendor, customer) that change over time. Every table should state its grain ("one row per trip").
  - dbt Cloud vs Core: Cloud bundles an IDE, a scheduler, CI and Git hints; Core is local and needs more setup. Their capabilities are close.
- Decisions & trade-offs
  - Cast every column explicitly in staging, even when it looks redundant. If the publisher later changes a type (e.g. a monthly file ships IDs as strings), you want the failure surfaced. Model contracts formalise this.
  - Reference/lookup data (vendor names): prefer writing it into the warehouse as a table or seed. A macro dict is a quick-and-dirty fallback when you lack write access.
  - Use Jinja to stay DRY, but don't overdo it. Too many brackets hurt readability.
  - Choose dbt over stored procedures + cron. Procs are single-purpose and multiply. They live in the warehouse, not Git, so the copy pasted into Git drifts from what runs. They are hard to CI-test. dbt is Git-native, with diffs, reverts, CI that blocks merges on failing runs, and multi-environment support.
- Rules of thumb
  - Structure models as CTEs: import CTEs (sources/refs) at the top, then one logical step per CTE, then a final select. When something fails you know which CTE broke. dbt's saying: lines are cheap, mental capacity is expensive.
  - Avoid `select *` in models; be explicit about columns. Perafan uses it in the demo only to save time.
  - Make it a macro when the logic is complex, when two copies could drift apart (green vs yellow duration), or when it runs past about 4 lines. Business rules such as "null out negative or absurd durations" then live in one place.
  - Group columns logically: IDs, timestamps, trip info, payment info.
  - Do the "librarian work": profile null rates, date ranges, odd flags, always-empty columns (ehail_fee) before modelling.
  - When reconciling two sources for a union, add a discriminator column (`service_type`) and fill structurally missing fields with a justified constant. Yellow taxis can only be street-hailed, so trip_type = 1 and ehail_fee = 0.
- Failure modes & gotchas
  - The live union failed repeatedly: 24 vs 20 columns, renamed columns (`rate_code` vs `ratecodeid`, location ID names), and string-vs-numeric type mismatches (`improvement_surcharge`). Name and type drift between "identical" sources is the everyday cost of analytics engineering.
  - Anecdote: minutes before a key presentation, a warehouse owner renamed columns and the dashboard broke in front of stakeholders. The lesson is to notify downstream consumers before schema changes (and to have contracts and tests).
  - Data-quality signals: trips with zero or implausible durations need a stakeholder decision, not a silent fix.
  - Timestamp functions differ in every warehouse (`DATE_DIFF` vs `DATETIME_DIFF`, `MINUTE` not `MINUTES`).
- Relevance to Sam
  - Treat event data from Trameter (Drive Button impressions → clicks → bookings), Tereka (payday plan created → cups funded → month-2 return) and Riselist (brief → creator match → campaign delivered) as dbt projects:
    - **Staging:** raw event and supplier tables (PostHog/Segment exports, Viator/RateHawk booking webhooks).
    - **Intermediate:** sessionisation, identity stitching, unioning suppliers, as Perafan unions green and yellow taxis.
    - **Marts:** `fct_bookings`, `fct_widget_clicks`, `dim_blogger`, `dim_user` with declared grain, plus a cohort/retention mart that feeds the North Star dashboard.
  - Put metric definitions (an "active planner", "booking attributed to a blog article", "trip duration"-style derived fields) in macros or semantic models, so Tereka and Trameter dashboards can't drift apart.
  - Cast everything and add contracts and tests in staging. Supplier APIs change types and field names often, which is exactly the rename/type drift that broke the demo.
  - Use CI (`dbt build` on PRs) so a broken metric never reaches a stakeholder or investor deck.
  - (note: as of late 2026, dbt Labs has merged with Fivetran and dbt's newer Fusion engine/VS Code extension is spreading; the layer and ref principles are unchanged, but "dbt never does ingestion" is now less certain at the company level, as Perafan himself hedged.)

## Ed (Hustle Badger co-founder) — Growth Loops vs Funnels: Real World Applications (https://www.youtube.com/watch?v=CuP0YfWnc7Q)
**A growth loop is a funnel whose output is reinvested as new input. Find your one primary loop only after retention is proven, instrument every step, then speed it up and bolt on sub-loops.**

- Mental models / first principles
  - Every loop has three core steps, even when drawn with more boxes:
    - an **input** (the "unit of growth"), which is not always a user: for Zapier it is an integration, for Hustle Badger a piece of content;
    - the input uses the product and creates **value** for users and the business;
    - that value is **reinvested** to generate new inputs.
  - Loops are rarely perpetual motion. The goal is the most growth for the least external push.
  - Funnels vs loops: don't overthink the distinction. Both ask how the company grows. Funnels are simple to measure and optimise step by step. Their flaw is that the bottom does not feed the top, so you can raise conversion but not scale the funnel. Loops force a focus on scalable, reinvesting channels.
  - Loops also break functional silos. In a funnel, "marketing owns the top, product owns conversion". A loop makes acquisition, retention and monetisation one system that needs product, marketing, sales and ops working together, and pulls ICP choice into the growth discussion.
- Mechanisms: four acquisition loop types, with examples
  - **Viral** (users bring users):
    - Miro: create a board, share it to collaborate, collaborators sign up, some create their own boards.
    - Loom: record, share, viewers sign up.
    - Typeform: survey sent, respondents see the branded UX, some build their own forms.
  - **Content** (output becomes SEO, social or LLM-discoverable material):
    - Zapier: each new integration spawns N "connect X to Y" landing pages, which bring search and LLM traffic, then signups, then workflows. Usage and search data then signal which integration to build next.
    - Reddit: a thread draws SEO and LLM traffic, readers sign up to comment or follow, some write threads of their own.
  - **Paid** (revenue funds ads, affiliates or influencers):
    - Duolingo: ad, install, upgrade, revenue buys more ads.
    - The key variables are payback time and revenue per user.
  - **Sales** (revenue funds reps, tooling and process):
    - Stripe: deals bring transaction revenue, which funds more reps.
    - Amplitude: per-seat licences fund the sales team plus product breadth, which enlarges the addressable market.
  - Categories blur (viral vs content). Use them only to see where you are strongest and what you could bolt on.
- Decisions & trade-offs: the step-by-step process
  1. **Prerequisite: product–market fit and retention.** Growing a leaky product wastes effort.
     - Look for a retention curve that drops then flattens (the "blue" curve). A curve that trends to near zero, even slowly, is not enough.
     - BeReal and Clubhouse had strong early virality but curves that never levelled off, so a wave of users passed through and the product died.
     - Proxies when you lack retention data: the Sean Ellis test (≥40% "very disappointed" without the product), or word of mouth showing up in self-reported attribution.
  2. **Map the full customer journey**, starting before product contact:
     - the problem trigger (why now?), the channel, and the message that resonated;
     - onboarding and account creation, the first actions, and where value is actually obtained (may differ from what you designed);
     - what retained users did early that others didn't, which is your leading-indicator hunt.
     - Methods: jobs-to-be-done interviews with recent buyers (journey still fresh), churned users and power users; touchpoint mapping across ads, emails, sales calls and product. For freemium, also ask what triggered the upgrade.
  3. **Name the primary loop.** It is usually your biggest *repeatable* channel.
     - A Product Hunt spike is one-off and so is not a loop.
     - SEO or a newsletter counts even if only two posts work today, because you can make more.
     - Align with sales and marketing on how the company actually grows and how that is measured. Don't decide this in the product team alone.
  4. **Sketch the loop qualitatively, then attach a metric to each step,** framed as "what dashboard would tell me the loop is healthy?"
     - Loom: creators → videos → viewers → new creators.
     - Zapier: integrations → landing pages per integration → unique visitors per page → conversion back into new integrations (effectively product-team efficiency).
     - Track step-to-step conversion to set a baseline.
  5. **Optimise with three levers:**
     - make each step bigger in absolute terms (more videos per creator);
     - cut friction between steps (higher conversion, e.g. more views per video);
     - shorten cycle time (faster time-to-first-video).
     - All else equal, each raises the growth rate. Ideas come from the journey research.
  6. **Extend with sub-loops** that feed the core loop rather than separate loops.
     - Eventbrite's core loop: creator makes an event, shares it, sells tickets, attendees become creators.
     - Bolt-on 1: SEO-optimised event pages bring buyers the creator never reached.
     - Bolt-on 2: ticket revenue funds paid acquisition of more creators.
     - Only add sub-loops once the primary loop works well and slows, or once you have spare resources.
- Rules of thumb
  - K-factor (new inputs generated per input) >1 means exponential growth; <1 decays. The speaker finds it of limited use:
    - it is hard to attribute with many overlapping sources;
    - real growth is rarely purely exponential or flat;
    - even TikTok and Facebook kept K>1 for only a few months;
    - a K<1 loop still adds valuable amplification;
    - "higher is better" is not actionable.
    - Watch step conversions instead.
  - Channel testing: first pick the major mechanism (paid, sales, content or viral). Then run many cheap, hypothesis-driven tactics inside it, optimising for learning. When one clearly beats the rest, double down hard. Bets take time, so choose them from interview evidence, not whim.
  - Tooling: start from the loop, then decide where data must come from. Product analytics (Amplitude etc.) may not see off-platform steps such as content impressions, so expect to stitch sources into one dashboard.
- Failure modes & gotchas
  - Scaling acquisition before the retention curve flattens (BeReal/Clubhouse).
  - Calling a one-off launch spike your growth channel.
  - Loops designed by product in isolation from sales and marketing.
  - Chasing K>1 as a vanity target.
  - Building disconnected secondary loops before the primary one is tuned.
- Relevance to Sam
  - **Trameter Drive Button is a content + viral hybrid, structurally like Eventbrite and Zapier.**
    - The loop: blogger installs the button → articles gain bookable trip buttons → readers click and book → bloggers earn commission → bloggers write more and recruit peers → more pages.
    - Instrument each step: articles enriched per blogger, button impressions per article, click-through, booking conversion, commission paid, time from signup to first booking, new bloggers referred.
    - The three levers map directly:
      - more buttons per article (bigger step);
      - better trip matching (less friction);
      - faster first-commission payout (shorter cycle).
    - A Zapier-style sub-loop: auto-generate destination landing pages from bookable inventory for SEO and LLM discovery, and feed search demand back into which suppliers or destinations to integrate.
  - **Tereka:** check retention first.
    - Plot monthly cohorts by payday cycle. Do month-2/3 planners flatten?
    - Find what retained users did early (e.g. set up all cups in the first session, linked a payday date). That becomes the activation metric.
    - The likely loop is viral or content (shareable "my cups" plans, budgeting content for Nigerian paydays), not paid, until there is revenue per user to fund ads.
  - **Riselist:** a sales loop, plus a two-sided creator/brand marketplace loop.
    - Campaign results become case studies (content).
    - Case studies attract brands, and more brands attract creators.
    - Measure brand pipeline → closed campaigns → delivered results → published case studies → inbound leads.
  - **Tracking plans should be loop-shaped:** one event per loop step, with a source/referrer property, so step conversions are queryable. Don't rely on a single K-factor. Model the loop as dbt marts (see the previous video).
  - (note: the talk treats LLM answers as a discovery surface for content loops alongside SEO, which is accurate for 2026. Optimise landing pages for AI-search citation too, not just Google.)

