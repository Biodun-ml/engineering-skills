# growth-b — cross-cutting principles

1. **Powerful idea → measure → metric.** Write what you care about in words first, then the raw event (measure), then the ratio or windowed aggregate (metric). Always ask "what is this a proxy for?" (Cutler)
2. **A North Star should not be directly pushable.** Teams own leading, actionable inputs in a driver tree; anything directly movable (DAU, revenue this quarter) can be bought or gamed. (Cutler)
3. **Five North Star archetypes:** humans with a behaviour, accounts with a behaviour, a key valuable action, a key object, a key relationship. Marketplaces use the relationship form, with one NSM across both sides. (Cutler)
4. **Challenge multiple North Stars;** they usually mirror the org chart. Use one NSM with side- or team-specific input layers. (Cutler)
5. **Minimally viable measurement beats paralysis.** Ask "what would we observe if this worked?" and instrument that now rather than debating thresholds for months. (Cutler)
6. **Make bets and assumptions explicit.** Use bet-up mapping of current work, state operating assumptions with a revisit date, and schedule the experiment readout when the experiment starts. (Cutler)
7. **Revenue is both leading and lagging.** Bridge NSM to finance through CAC, LTV and expansion instead of replacing revenue. (Cutler)
8. **Questions first, then events.** A tracking plan derives from KPIs and questions. "Track everything" and autotrack give unstructured noise; over 90% of failed analytics setups trace back to the tracking plan. (Oli, both videos)
9. **Keep the event set small:** 2–4 well-designed events can cover WAU, activation, engagement and retention. Under about 20 events for a new product, typically 10–15; around 100 means over-tracking and nothing gets QA'd. (Oli)
10. **Event hygiene:** Object-Action past-tense names in one casing; fire on confirmed success, not on click; set explicit thresholds and units; use specific property names, types and sample values; share entity properties across events. (Oli)
11. **Use the journey-point metric pyramid:** exposure → onboarding → activation → engagement → retention → focus metric. The same method works for a whole product or a single feature. (Oli, one-hour tutorial)
12. **Normalise each stage as a rate** so problems are isolated (an ad-budget drop shouldn't look like an onboarding bug). Measure engagement per *active doer*, not per user. (Oli)
13. **Don't define activation by an outcome the product doesn't control.** E-commerce/booking activation is viewing an item, with a separate view→purchase conversion, because inventory and price cause non-purchase. (Oli)
14. **Funnel conversion windows and the active-user window (DAU/WAU/MAU) must match the product's real cadence.** A short window silently undercounts conversions. (Oli)
15. **Tagging is the foundation of attribution.** Use consistent UTMs, or platform auto-tagging, on every taggable touch. Never put UTMs on internal links; use custom params for those. (Ugarte)
16. **Attribution models are opinions.** Compare 2–3 side by side, standardise one view company-wide, then optimise by testing budget shifts over weeks. Adjust for seasonality, campaigns and viral spikes. (Ugarte)
17. **Touch-based attribution under-counts in a privacy-restricted world.** Add self-reported attribution, server-side conversions, holdout tests and MMM. GA4 now offers only data-driven and last-click models. (Ugarte + added note)

## John Cutler (Amplitude; interviewed by LaunchNotes) — North star metric clinic (https://www.youtube.com/watch?v=Ua3luaVq5KE)
**A North Star is a qualitatively stated "powerful idea" about customer value, measured minimally-viably, and only useful when decomposed into actionable inputs that teams can actually move.**

- Mental models / first principles
  - Strategy = choosing the right questions for your stage, plus plausible answers to them. An early company should not be answering "how do we reach $1B"; it should be answering "which human, what do we make possible for them".
  - Look for an *opinionated* view (Rumelt's "kernel"): not industry truisms ("data will take over") but stubborn, specific bets, often about *timing or magnitude* (e.g. "warehouse-native adoption will happen in 2 years, not 4"). Being a bit stubborn while able to revisit beliefs is the superpower; companies with no opinions that also cannot revisit beliefs are in the worst spot.
  - Product is decision-making under uncertainty. If there is no uncertainty, you are a commodity business. Data mostly supports *bets*, not right/wrong verdicts (A/B tests are the exception).
  - Distinguish **evaluative** metrics (keeping score, right/wrong) from **descriptive/sensing** metrics (feeling your way across the river). Teams get stuck because they do not know which they are building.
  - Three layers: **powerful idea** (what you really care about, in words) → **measures** (raw telemetry: event X happened at time T) → **metric** (a ratio or windowed aggregation of measures). Ask "what is this a proxy for?" — "72,000 bookmarks yesterday" is either just bookmarks, or a proxy for "love of content"; the two answers lead to different decisions. Retention says people come back, not that they love you.
  - Financial metrics (NRR, GMV) are not proxies — idea, measure and metric coincide, so they are stable. Product-behaviour metrics are proxies and their *calculation* may change while the idea stays fixed (Amplitude's Weekly Learning Users: threshold for "shared with N people" can move; the idea that insights get socialised stays).

- Mechanisms
  - **Five North Star archetypes**: count of humans with a behaviour; count of accounts with a behaviour; a key valuable action; a key object; a key relationship between parties (the marketplace one).
  - **Driver tree / input graph**: the best North Stars are *not directly influenceable*; teams own leading inputs. Anything directly pushable (DAU) can be bought — give someone $10M and DAU rises — which creates metric dysfunction.
  - Example: Amplitude NSM = Weekly Learning Users; one input = activated accounts (data flowing); sub-input a team can obsess over = cut p90 time-to-first-data-ingested (around 45 days) — enough daily signups to run many experiments.
  - "Minimally viable measurement": ask "what would you observe if this were working?" A team stuck 6 months debating "3 or 5 consumptions" for a consumer→creator flywheel could simply have instrumented: creator shares → consumer consumes → consumer creates.
  - Phrase to build causal maps: "Our ability to X is a function of our ability to Y, Z…" Repeat until you reach controllables.

- Workshop techniques
  - **Bet-up**: lay current tickets on the floor and chain "we do this to raise the probability/speed of A, which raises B…" upward. Your actual strategy is the work you already chose.
  - **Imagine the future customer**: what would your best, confidently-retained customer be doing (you would bet $10k they stay 3 years)? Back into the metric. Car-dealer pricing example: 95% of dealers just priced to move stock; NSM became "optimised car dealerships" (dealers in top 10–15% of pricing outcomes), currently ~5% — a wicked but powerful target.
  - Experiments: when someone says "it's just an experiment", schedule the results review meeting *now*, or it gets shipped and forgotten.

- Decisions & trade-offs
  - Communicating strategy: avoid manufactured certainty (lose the sceptics) and dumped complexity (paralysis). Instead per pillar: state uncertainty, declare operating assumptions you will hold constant, list assumptions to actively validate, and set a revisit date (~6 months). Optimise for your best problem-solvers.
  - Single vs multiple North Stars: challenge multiple — they usually mirror the org chart. Two-sided businesses (SoundCloud creators/fans) can share one relationship NSM ("healthy fan–artist connections") with side-specific inputs.
  - Revenue vs NSM: do not fight execs; draw the graph. Revenue is oddly both leading (can be pumped this quarter) and lagging (sum of 3–5 years of decisions). Show how NSM → lower CAC, higher LTV, market expansion. Time horizon differs by level: CEO revenue, head of product NSM, squad an input.
  - Internal tools get North Stars too (design system: "productive front-end developer" who writes minimal custom components; inputs = coverage, component quality for users and devs, internal advocacy). Data teams: NSM "better bets", inputs = data quality, speed to insight, collaboration.
  - Sometimes an output-like input is fine if it is a controllable lever in your model (e.g. run 15 "vibrant" engaging events next quarter, up from 7).

- Rules of thumb
  - Powerful ideas imperfectly measured beat perfect measures of weak ideas.
  - If someone told "increase the NSM this week" scratches their head, it is probably a good (non-gameable) NSM.
  - Every roadmap item should say which input it moves and how you will know.
  - Avoid generic "community/engagement metrics" copied from the web — they say nothing about your specific strategy.

- Failure modes
  - Six-month paralysis waiting for data science to "prove" a predictive NSM; meanwhile nothing instrumented.
  - NSM with no actionable inputs; teams ship ideas with no way to check them.
  - Metric battles with finance turning into internal politics; "once measures run, you are run by the measures".

- Relevance to Sam
  - **Trameter Drive Button** is a multi-sided relationship business (bloggers, readers, suppliers). One NSM such as "articles whose embedded trip buttons produced a booking in the last 28 days" or "reader→booking connections", with inputs: articles enriched, button coverage per article, button CTR, booking conversion, blogger retention. Avoid separate blogger vs traveller North Stars.
  - **Tereka**: an archetype-1 NSM like "users who allocated this month's pay into cups within 3 days of payday" — a behaviour count that reflects value, not raw MAU. Inputs: payday reminder delivery, setup completion, time-to-first-allocation (track p90 like Amplitude).
  - **Riselist**: relationship NSM, e.g. "brand–creator campaigns completed with a repeat booking". Inputs: creator supply quality, brand brief-to-match time, campaign completion.
  - Use bet-up on current tickets to make his implicit strategy explicit; write operating assumptions with a 6-month revisit date.

## Oli (Product Analytics Academy) — Build Your First Tracking Plan | Product Analytics Basics (https://www.youtube.com/watch?v=7Gqy_Kqmg70)
**Start from the metrics and questions, then design the fewest well-specified events and properties that answer them; "track everything" yields noisy, unusable data.**

- Mental models / first principles
  - A tracking plan is the contract between product/analytics and engineering: a list of user actions to instrument and send to Mixpanel/Amplitude/Heap, which then power dashboards (WAU, activation, engagement, retention).
  - Data model is **event + properties**: each event is a timestamped user action; its name is the action; properties are context attributes (video viewed → video name, category; video published → duration, channel).
  - Data only answers questions it was *structured* to answer. Tracking everything does not let you answer anything later; structure must be designed from questions.

- Mechanisms (template columns)
  1. **Event name** — one consistent convention. He uses Title Case with spaces and the **Object–Action** pattern, past tense: "Video Viewed", "Video Published", "Channel Subscribed", "Comment Made", "Sign Up Completed".
  2. **Trigger/description** — precisely when it fires. Fire on *completion*, not click: "Video Published" fires when publishing succeeds, so clicks that error do not create false events. Define thresholds explicitly ("viewed ≥5 seconds"), never leave interpretation to developers.
  3. **Property names** — specific (video_name / channel_name, not "name").
  4. **Property description**.
  5. **Data type** — string, number (if you will do arithmetic), boolean.
  6. **Sample values** — removes ambiguity for engineers.
  - Worked example (YouTube-like): metrics → WAU (active = watched a video), activation (sign-up → first view), engagement (avg videos viewed per user), 14-day retention (signed-up users still viewing 14 days later). Just **two events** (Sign Up Completed, Video Viewed) cover all four KPIs. Questions ("which channels / categories get the most views", "minutes published per day", "viewer→creator conversion", "which channel publishes most") are answered by adding Video Published plus properties channel_name, video_category, video_duration (minutes, number). Final plan: **3 events + a few properties**.
  - After drafting, sweep for properties that should be shared across events (category, duration on both viewed and published); order events by user flow.
  - Delivery: embed/link the plan in the PRD's analytics section or a Jira/Linear ticket; implement, QA, then build reports.

- Decisions & trade-offs
  - Few thoughtful events vs a 30-event "track everything" plan: fewer means less engineering work and cleaner data; add events only when a new question needs them (e.g. "which share method is used most" → Video Shared + share_method).
  - Naming convention choice matters less than *never deviating*: Mixpanel/Amplitude are case-sensitive, so "Comment Made" vs "Comment made" become two events and split your data.

- Rules of thumb / checklist
  - Questions/KPIs sheet first; every event and property traces to one.
  - Object-Action, past tense, one casing everywhere.
  - Fire on server-confirmed success; specify thresholds and units (minutes vs seconds).
  - Specific property names; typed; with examples.
  - Reuse common entity properties across events.
  - QA before building dashboards.

- Failure modes / gotchas
  - Firing on button click inflates success counts with errored attempts.
  - Unit ambiguity (one dev sends seconds, another minutes) silently corrupts aggregates.
  - Casing drift fragments events.
  - (note: he describes activation as dividing viewers by sign-ups; correctly it should be a *funnel* over the same sign-up cohort within a time window, otherwise users who viewed but signed up earlier inflate the rate. Also, late-2026 practice is to keep the plan in a versioned schema/registry — e.g. Avo, Amplitude Data, Segment Protocols, or JSON Schema in git with typed SDK codegen — rather than a loose spreadsheet, and to send key conversion events server-side, since client-side events are lost to ad-blockers and flaky networks.)

- Relevance to Sam
  - **Trameter Drive Button**: write the KPI/question sheet first (articles enriched, button impressions, button clicked, booking started, booking completed, blogger retained). Minimal events: Article Enriched, Trip Button Viewed, Trip Button Clicked, Booking Completed (server-side from supplier webhook), with shared properties article_id, blogger_id, destination_id, supplier (Viator/RateHawk), button_position. Fire Booking Completed on supplier confirmation, not on checkout click.
  - **Tereka**: Sign Up Completed, Payday Set, Cups Allocated (properties: amount_bucket, cup_count, days_since_payday), Cup Withdrawn. These few events give activation (sign-up → first allocation), monthly retention by payday cohort, and engagement.
  - **Riselist**: Brief Posted, Creator Matched, Campaign Completed, Campaign Rebooked, each with brand_id/creator_id — enough for marketplace liquidity and repeat rate.
  - Keep the plan in the repo as a schema with codegen, as befits his engineering workflow.

## Oli (Product Analytics Academy) — One-Hour Product Analytics Tutorial (https://www.youtube.com/watch?v=5O4ST-R5ZVw)
**Analytics is an attribute of every step of the build cycle (metrics → tracking → analysis → iterate); define a metric pyramid from three journey points, normalise every stage as a rate, then build Insights/Funnel/Retention reports on a minimal tracking plan.**

- Mental models / first principles
  - Analytics is not a phase; you need success metrics while designing, tracking while building, analysis after release, then repeat. Without it, iteration is a lottery.
  - **Metric pyramid**: one focus metric on top, a row of contributing metrics below, each with its own sub-tree. Start with two rows; grow granularity as the product/org grows. Any feature can get its own sub-pyramid with the same method.
  - **Rates, not raw counts**, for every stage except the top of funnel. Raw counts couple each stage to the ones above (an ad-budget cut drops everything downstream); rates isolate the performance of each stage so you can localise a problem.

- Mechanisms — the six-metric method
  - Map three journey points: **exposure** (first moment inside the product you control — homepage first visit, app welcome screen; *not* the ad or store listing), **onboarding complete** (optional; account created, in the app, no value yet), **key action** (the single most important value action — send a message, watch a video).
  1. Exposure = count of users reaching exposure point (reference only; raw volume OK).
  2. Onboarding success = completed ÷ exposed (or ÷ started onboarding if much happens before). One-time per user; a big leak point, so isolate it.
  3. Activation rate = did key action ÷ previous point (onboarded, or exposed if no onboarding).
  4. Engagement = key actions ÷ users who did the key action (videos per *video watcher*, not per user — dormant users are already captured by activation and would add noise).
  5. Retention = users still doing the key action N days after activating ÷ activated. 30 and 90 days most common.
  6. Focus metric = DAU/WAU/MAU, where "active" = did key action. Choose the window by natural usage cycle: pro SaaS → WAU (weekday pattern); YouTube/e-commerce → DAU.
  - Examples: animation SaaS ("Granimate") — exposure = homepage, activation = first animation created, engagement = animations per creator, 90-day retention (professionals), WAU. Add more key points when needed (project started → animation exported) each with its own conversion and engagement. **Feature-level** (AI image generator): exposure = saw the button/popup, activation = added an AI image, engagement = images per user, retention at 90 days, focus = weekly users of the feature.
  - **E-commerce twist**: do not make first purchase the activation point, because non-purchase often reflects inventory/price, not product quality. Activation = viewed an item page; add item-viewed → purchase conversion; engagement = purchases per purchaser; retention = buyers who buy again after 30 days.
  - Mixpanel mechanics (same in Amplitude/PostHog/Heap): an event = timestamp + action + user id; properties give context; default properties (geo, OS) auto-attached.
    - **Insights** (~70% of use): unique users of key event at weekly granularity = WAU; switch aggregation to *frequency per user → average* for engagement; "total events" for volume; breakdown by property (category) shown as bar for many series; filters (platform = mobile).
    - **Funnels**: sign-up → watch video; demo showed ~10k sign-ups, 67% converted. **Conversion window** (default 7 days): users converting after the window count as non-converted; all steps must complete within it. "Trends" view plots conversion rate over time instead of a snapshot.
    - **Retention**: cohorting event (sign-up) + return event (watch video); per-day/per-cohort tables.
    - Dashboards = collections of reports with text headers, global filters (date, platform, country), share link, pin for team.
  - Tracking plan (same template as the companion video): Object-Action event names, fire on success, specific property names, types, samples. Worked example ended with 4 events (Homepage Viewed, Sign Up Completed, Video Viewed, Video Published) covering all KPIs plus questions. Prefer tracking durations in **seconds** and converting later.

- Decisions & trade-offs
  - Number of events: for a new/simple product usually under 20, typically 10–15; ~100 means over-tracking. Each event costs engineering and QA time; too many never get QA'd properly.
  - Autotrack ("capture everything") yields noisy data without the structure your questions need.
  - Picking DAU vs WAU vs MAU is about matching natural cadence, not vanity.

- Rules of thumb / checklist
  - Real order: metrics → tracking plan → dashboards → (A/B test at launch) → insights → new metrics → updated plan. Repeat per feature.
  - The consultant's finding: over 90% of "we can't build the dashboards we want" complaints trace to a badly designed tracking plan.
  - Without a property you can count actions but never rank or segment them (Video Viewed without video_name cannot answer "which video").
  - Keep property values consistently cased too, or values split.

- Failure modes / gotchas
  - Funnel window too short silently undercounts slow converters (choose window from the real time-to-convert distribution).
  - Counting engagement over all users conflates activation and engagement.
  - (note: DAU/WAU as a *focus* metric is a generic default; Cutler's video argues for a strategy-specific North Star that captures value delivered, not raw activity. Also, single-event activation is a simplification; mature teams find activation by correlating early behaviours with long-term retention. And product-analytics tools in 2026 increasingly run warehouse-native on Snowflake/BigQuery/ClickHouse, which matters for joining product events with bookings or payments data.)

- Relevance to Sam
  - **Trameter (readers)**: exposure = article with trip buttons viewed; activation = trip button clicked; second key point = booking completed; engagement = bookings per booker; retention = bookers who book again within 90–180 days (travel is low-frequency, so long windows and MAU/quarterly actives, not DAU). Apply the e-commerce twist: don't define activation as booking, since availability/price often explains non-booking.
  - **Trameter (bloggers)**: separate sub-pyramid — exposure = Creator Studio visited, activation = first article enriched, engagement = articles per active blogger, retention = still publishing enriched articles after 30/90 days.
  - **Tereka**: focus = monthly actives (payday cadence), retention measured per *pay cycle*, not calendar day; activation = first cups allocation after onboarding; funnel window should cover time to next payday, not 7 days.
  - **Riselist**: rates per stage of brief → match → campaign → rebook to see whether supply or demand side leaks.

## Ruben Ugarte — Marketing Attribution Tutorial: Everything You Need to Get Started (https://www.youtube.com/watch?v=Cl7M4w0LKhU)
**Attribution = (1) consistent tagging of every inbound link, (2) choosing 1–3 attribution models as explicit opinions, (3) iteratively shifting budget and re-checking over weeks — there is no objectively true model.**

- Mental models / first principles
  - You cannot credit channels you never recorded. Tagging is the heavy lifting; once tags are clean, any tool can compute any model.
  - Attribution models are *opinions* about how to share credit, not truths. The aim is shared, consistent guidance for budget decisions, not a perfect answer.
  - The right model changes over time as demographics and behaviour change.

- Mechanisms
  - **UTMs** (Urchin Tracking Module; Urchin became Google Analytics, which made UTMs the web standard). Core five: `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content` (later extras like campaign id). Medium = channel type (email, social, paid, chat); source = specific platform within it (facebook, instagram, tiktok, newsletter); campaign = initiative ("weekly_broadcast"); content = ad/creative or specific email ("weekly_2024_11_24"); term = paid keyword. Use only those you need; add custom ones only with a reason *and* a way to report on them.
  - Build links with a URL builder or a spreadsheet; optionally shorten (own short domain or Bitly).
  - Other signals attribution systems combine: **document.referrer** (coarse, one URL), **dedicated landing pages** per channel, **click IDs** (gclid, fbclid) appended by ad platforms. A typical site has 5–10 such signals per visit.
  - Real example (Monday.com Google ad): custom params (`cq_src=google_ads`, cluster/subcluster, keyword) alongside UTMs plus non-standard `utm_match_type`, `utm_ad_group`, `utm_banner`. Ad platforms and email tools (Google Ads, Meta, Mailchimp, Braze) can append UTMs **dynamically** — better consistency than hand-tagging.
  - **Don't put UTMs on internal links**: in Google Analytics new UTM values start a new session and overwrite the original source. Use a custom param (e.g. `from=blog`) for internal navigation analysis.
  - **Mobile**: links from attribution providers (AppsFlyer, Adjust, Branch, Kochava, Tune) do routing logic (iOS→App Store, Android→Play, installed→open app / deep link) and match click→install using device ID (IDFA/GAID), Play install referrer, IP, user agent, click and install timestamps, falling back to probabilistic/fingerprint matching. Much harder than web.
  - **Models**, example path: Facebook ad (no buy) → Google search 3 days later (abandoned cart) → Instagram ad (purchase). First touch: 100% Facebook. Last touch: 100% Instagram. Linear: 33% each. Others: time-decay, position-based, multi-touch, data-driven. GA4's data-driven model uses ML over converting *and* non-converting paths with time, device, number of interactions, ad exposure, creative; tends to favour Google-ecosystem channels and is a black box.

- Decisions & trade-offs
  - First touch rewards awareness channels; last touch rewards closing/retargeting channels; linear and custom weightings (his example: 50% to first two touches, 30% middle, 20% last) encode your beliefs. Data-driven = possible insights, but opaque and biased toward its vendor.
  - Pick 2–3 models (e.g. first-touch, linear, data-driven), run side by side on 30–60 days of data, and **standardise company-wide** — marketing, sales and brand must not each use a different model.
  - "Optimise" = test budget shifts (e.g. +10% Facebook, −10% Google; invest in SEO for 6 months), wait weeks to months depending on volume, compare to what you predicted. Learn each channel's *role* (Instagram may only work as retargeting; Google Ads may be mid-funnel).

- Rules of thumb / checklist
  - Tag every taggable touch: all paid ads, organic social posts, email, SMS, push. Organic search can't be tagged — rely on referrer.
  - One naming convention (case, separators) forever; drift (underscore → hyphen → camelCase) fragments reports.
  - Prefer platform auto-tagging templates.
  - Compare like-for-like periods (spring vs previous spring).
  - Present stakeholders with 1–3 models plus explicit knowns and unknowns.

- Failure modes / gotchas
  - Seasonality (Christmas retail, January fitness) makes summer data unrepresentative.
  - Big campaigns and viral spikes (an influencer mention on Instagram) distort channel weights — isolate those weeks.
  - Seeking an "objective truth" model; stressed teams chasing the perfect tool.
  - UTMs on internal links breaking sessions.
  - (note: in GA4, Google retired first-click, linear, time-decay and position-based models in late 2023; only data-driven and last-click variants remain, so side-by-side model comparison now needs your own warehouse/SQL or another tool.)
  - (note: link shorteners do not reliably protect parameters; privacy features such as Safari's Link Tracking Protection mainly strip click IDs like gclid/fbclid, and cookie loss, iOS ATT and consent rules mean touch-based attribution under-counts. In 2026 practice, pair it with server-side conversion APIs, post-purchase "how did you hear about us?" surveys, incrementality/holdout tests and media-mix modelling — none of which this video covers.)

- Relevance to Sam
  - **Trameter Drive Button** is itself an attribution system: every trip button needs a per-article, per-blogger, per-position tag so bookings can be credited to the blogger who drove them. Use custom params (or signed tokens) rather than overwriting UTMs on the blogger's own site, persist first-touch blogger_id server-side, and pass it to the supplier as an affiliate/sub-id so the booking webhook carries it back. Decide the commission model explicitly (first-touch blogger vs last-touch) and document it as a business rule — it is an opinion that affects payouts.
  - **Tereka**: growth in Nigeria is likely WhatsApp/TikTok/word-of-mouth heavy, which referrers barely capture. Use tagged invite links, a "how did you hear about us" onboarding question, and per-campaign landing pages; if a mobile app ships, use an attribution SDK with deep links.
  - **Riselist**: attribution is the product for brands — give each creator a unique tagged link/code per campaign and report first- and last-touch side by side, with the stated caveats (viral spikes, seasonality) so brand clients' expectations are managed.
